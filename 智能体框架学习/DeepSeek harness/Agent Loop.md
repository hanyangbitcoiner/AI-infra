## 4. 用户发送消息之后，模型得到之前DSH做了什么？


#### 先去认领收件箱inbox再聚合完成提示词
原因：认领必须是同步原子操作，装配聚合提示词是异步的，如果先等待装配再去认领收件箱，在等待间隙，出现steer或者inject无法判断消息是否已经被认领，出现竞争

##### 插件拦截链里得到的消息是初始认领的消息（用户输入）并没有上下文
原因：上下文是装配后产生的衍生信息，否则会出现重复处理或判断错误的情况。重复处理是指压缩插件会以为上下文是新消息，可能执行再次压缩。比如给用户输入要加上时间戳、来源的插件会认为context是新消息再套壳。如果上下文里包含内部的一些规则或系统提示词等安全插件会认为违规直接拦截。$\color{red}{如果上下文被污染了呢？}$

```typescript
// 步进准入入口：返回结构化决策与装配结果
private async preStep(target: InboxTarget, position: { turn: number; step: number }): Promise<PreparedStep> {
  /* v8 ignore next -- private callers establish the running phase before proposing a step */
  // 防越界守卫：确保只在 running 相位调用
  if (this.phase.kind !== 'running') throw new Error(`agent "${this.id}": pre-step outside running phase`)
  // 提取本轮专属中断信号，用于后续异步边界取消
  const signal = this.phase.abort.signal
  // 同步原子认领本步待处理消息（防异步竞态）使用JS单线程执行机制，普通同步没有async、await
  const claimed = this.inbox.claim(target, position.turn)
  // 异步组装 System Prompt 与工具结构
  const assembly = await this.loopCtx.systemPrompt.assemble(assembleContextFor(this, signal))
  // 守卫 1：装配异步完成后，检查是否已被外部取消
  signal.throwIfAborted()
  // 将装配好的结构渲染为上下文片段数组
  const sections = renderContextSections(assembly)
  // 投影出动态运行时上下文（可能为 undefined）
  const context = this.runtimeContext.project(joinContextSections(sections), sections)
  // 派发可扩展的插件拦截瀑布流（传入原始 claimed）
  const decision = await this.dispatch.waterfall(
    'agent/pre-step', { messages: claimed, ...position, signal },
    // 若所有插件均调用 next() 放行，则执行此默认回调
    (): Promise<PreStepDecision> => Promise.resolve<PreStepDecision>({
      kind: 'enter',
      // 若有动态上下文则追加到 claimed 尾部
      messages: context === undefined ? claimed : [...claimed, context],
    }),
  )
  // 守卫 2：插件瀑布流执行完毕后，再次检查取消信号
  signal.throwIfAborted()
  // 被拦截则原样返回；放行则合并 assembly 交给 turn()
  return decision.kind === 'reject' ? decision : { ...decision, assembly }
}
```

##### 先认领消息
先检查相位（即是否在running），同步认领消息后再异步等待装配上下文
##### 共识系统提示词
```typescript
systemPrompt.assemble()
signal.throwIfAborted()
```
异步构建系统提示词，返回后再次检查取消信号，如果异步期间已经取消或中止就直接抛出异常。
##### 模版->文本，再动态补充上下文
```typescript
//系统提示词模版里的变量填充，形成sections
renderContextSections(assemble)
//根据sections形成需要的上下文
this.runtimeContext.project(joinContextSections(sections), sections)
```
assemble：
```JSON
{
  "identity": {
    "template": "你是 {{agent_name}}，当前运行在 {{env}} 环境中。",
    "vars": { "agent_name": "DSH", "env": "production" }
  },
  "rules": {
    "template": "请遵守以下规范：\n- 优先保证准确性\n- 超过 {{max_steps}} 步时及时收口",
    "vars": { "max_steps": 5 }
  },
  "workspace": {
    "template": "当前工作目录：{{cwd}}",
    "vars": { "cwd": "/workspace/project" }
  }
}
```
renderContext之后：
```json
[
  {
    "name": "identity",
    "content": "你是 DSH，当前运行在 production 环境中。"
  },
  {
    "name": "rules",
    "content": "请遵守以下规范：\n- 优先保证准确性\n- 超过 5 步时及时收口"
  },
  {
    "name": "workspace",
    "content": "当前工作目录：/workspace/project"
  }
]
```

##### 插件链全部放行再兜底
将原始claim放入瀑布流插件当全部放行后，再一次进行信号检查，防止在执行插件链时状态转变
```typescript
await this.dispatch.waterfall
signal.throwIfAborted()
```

##### 5. 拿到提示词之后，DSH怎么和模型“对话”

结束4的pre_step()之后就是进入turn调用await this.step(decision.assembly)$\color{red}{真正推理引擎}$

###### 错误处理不硬编码重试，走瀑布中间件
重试策略写死有个工程问题：
1.$\color{red}{扩展性不足}$，不同模型供应商的错误语义不同，限流避退策略不一样，每连接一个新provider要改step本体

###### 结束值需要max_tokens\null\completed三个值
$\color{red}{max-tokens}$用于输出长模型截断了，输出max_tokens让上层决定时开新step续写还是结束当前turn
$\color{red}{null}$用于step结束，但工具调用结果还没给到大模型，整个turn未结束，需要上层开新step
$\color{red}{completed}$用于当前任务已经全部结束，需要结束当前turn
如果使用布尔值缺失调度精度

###### 拆解step()
###### 相位校验与提示词装配
进入step后立即判断是否在running，然后从运行状态结构出turn、step和abortsignal（防止pre_step和step之间发生状态变化）。然后用renderPrompt将pre_step里的promptAssembly装配为最终的系统提示词

###### 构建请求与流式消费
buildRequest冻结本次请求的provider、model、工具列表、历史消息$\color{red}{是防止在一次turn或者step选择其余模型？}$
buildRequest返回preparedRequest（可选实例调用对象）
**preparedRequest可以绑定**：
> $\color{red}特定节点$，根据负载、延迟、合规区域或会读规则，选定某个专属节点（deepseek.com/v1）或私有部署节点，把这次请求钉死在这个节点上，**防止出现路由漂移**
> $\color{red}具体provider实例或SDK客户端对象$，提前选好某已初始化的客户端实例，避免每次发流都重新创建或鉴权
> $\color{red}专属请求头/鉴权凭证/路由元信息$，绑定实例或渠道专用的Authorization/API KEY等，保证整条流或后续重试都属于同一个目标
> $\color{red}绑定的模型或参数覆盖$，路由器做过选路或降级决策后，把最终选定的model、超时参数或流式选项直接和这个进行绑定

> [!NOTE] 为什么不直接把所有东西插入request？
> request偏数据快照，描述要发什么内容、用什么模型和工具，哪些历史消息，适合序列化、日志记录或事件溯源。
> preparedCall里面包含不可序列化或偏运行时的实例绑定比如https连接池、专属鉴权等

**流式消费核心**
```typescript
for wait (const chunk of stream){
	signal.throwIfAborted()
	chunkSeqs.push(this.session.append('assistant/chunk',{turn,step,chunk}).seq)
	assembler.push(chunk)
}
```
每个块做两件事，记录写入assistant/chunk，得到递增seq。聚合推入BlockAssembler。

> [!NOTE] DSH的事件溯源
> 流式产出的各个原始chunk汇集成完整message，message通过sourceEventSeqs记下这些chunk的seq，实现可追溯于重放回溯

**瀑布式错误处理：可插拔**
```typescript
const action = await this.dispatch.waterfall(
'agent/request-error',{
turn,
step,
provider:request.provider,
failure:finish.failure,
retryPolicy:preparedCall?.retryPolicy,
signal,
},
()=> Promise.resolve<RequestErrorAction>(underfined),
)
```
流消费结束后，assembler.finish返回流的终止状态，error或aborted没有硬编码重试，走agent/request-error瀑布中间件。中间件->返回失败详情、retryPolicy（本次调用携带的重试策略）、signal（取消信号）->{kind:'retry'}触发continue，重新执行buildRequest并发起调用；调用next()放行给下一个插件；不返回重试指令默认返回undefined，最终抛出llmerror。
###### 消息协同与事件关联
assembler.blocks()返回构造好的重构内容块（文本块、工具调用块），createAssistantMessage（）将其包装为标准的辅助消息，同时附带源元数据

> [!NOTE] 关键细节
> 将完整的助手消息事件写入记录时：
> 1. surfaceOp：‘apend’声明该事件需要在UI层追加展示（chunk事件仅在内部流转，不直接作为完整信息追加渲染）
> 2. sourceEventSeqs：chunkSeqs把最终生成的助手消息与当初产生它的所有chunk事件关联起来，建立完整溯源链路
###### 三态结局裁决：驱动上层状态机

| 返回值                 | 含义                     | 上层turn的处理            |
| ------------------- | ---------------------- | -------------------- |
| {kind:'max-tokens'} | 模型输出被token上限截断         | 可能开新step续写，或标记turn结束 |
| {kind:'completed'}  | 模型主动结束/tool标记concluded | 收尾当前turn             |
| null                | 工具执行完毕，但turn尚未结束       | 开启新step，带回工具结果继续推理   |
###### 工具执行与inbox松耦合
```typescript
const {concluded} = await executeToolCalls(
	this.loopCtx,turn,step,toolCalls,signal,
	context => this.inbox.splice('next-step',this.inbox.nextStep.length,0,[context])
	return concluded ? {kind:'completed'}:null
)

```
保持工具执行与agent主循环之间的松耦合：executeToolCalls的接收到新指令或触发steer，不修改agent状态，而是往inbox的next-step队列尾部加

###### 协作式取消：贯穿全流程的安全点
signal.throwIfAborted()的分布，整个step出现5次：
1. 进入step之前
2. stream对象创建后、迭代前
3. 每个chunk边界：for await循环内部
4. stream消费完毕后进入错误处理或消息组装💰
5. 瀑布插件链执行后

##### 6.DSH怎么拼回结构化消息
```typescript
const assembler = new BlockAssembler()
for await (const chunk of stream){
assembler.push(chunk)}
//每个chunk推入assembler,从assembler.blocks拿出结构化消息
```
**用索引寻址代替数组push追加，又需要‘first close wins’的防重关闭机制**
1.交错流的归属错乱：大模型同时生成多个block（例如一段文本和两个tool_call）可能出现第一条是文本的delta，后续是一个tool_call的delta，push的线性追加会把内容频道错的block。$\color{red}索引寻址$让每个chunk自带归属地址，不依赖到达顺序
2.协议层的重复关闭：不同LLM provider的流协议行为不完全一致--有些在block-end之后发送迟到的delta（straggler），如果不做幂等处理，重复关闭会覆盖已经组装好的block内容
###### BlockAssembler拆解
**1.状态模型：索引寻址+插入顺序保序**
```typescript
private partials = new Map<number, PartialBlock>()//以chunk索引为key的映射表，每个entry是一个正在组装中的block的中间状态-partialBlock
private order: number[] = []//按首次出现的顺序记录索引，保证最终blocks（）输出时block的排列顺序与模型意图一致
```
**2.block-start:注册槽位、防重复**
```typescript
case 'block-start': {
  if (!this.partials.has(chunk.index)) {//如果索引尚未创建
    this.order.push(chunk.index)
    this.partials.set(chunk.index, {
      blockType: chunk.blockType,
      text: '',
      toolCallArguments: '',//“宽初始化”策略，text和toolcall全部为空。避免delta到达时再判断字段是否存在
    })//初始化一个PartialBlock
  }
  return
}
```
**3.文本与推理链增量：累计+straggler防护**
```typescript
case 'text-delta':
case 'reasoning-delta': {
  const partial = this.ensure(chunk.index, chunk.type === 'text-delta' ? 'text' : 'reasoning')//如果对应索引的paritalBlock不存在，自动补建
  if (partial.block) return//已经被block-end关闭过，后续delta会被丢弃
  partial.text += chunk.text
  return
}
```
$\color{red}straggler防护：$流协议不保证block-end之后不会再有同索引的delta，选择信任close时刻的快照，丢弃一切迟到delta
**4.Tool Call增量：三字段分别累积**
```typescript
case 'tool-call-delta': {
  const partial = this.ensure(chunk.index, 'tool-call')
  if (partial.block) return
  partial.toolCallId = chunk.id
  if (chunk.name) partial.toolCallName = chunk.name
  partial.toolCallArguments += chunk.argumentsDelta
  return
}
```
Tool Call从stream中还原三个字段：
*id*：工具调用标识符，每个delta chunk都可能携带，直接覆盖赋值（幂等处理）
*name*：工具名称，可能只在部分delta出现，使用if （chunk.name）保护，只在有值时更新
*argumentsDelta*：工具参数的json片段，增量拼接

**5.block-end：First Close Wins**
```typescript
case 'block-end': {
  const partial = this.ensure(chunk.index, chunk.block.type)
  if (partial.block) return //实现 first close wins语义，第一次收到block-end生效，后续重复的block-end忽略
  partial.block = chunk.block
  return
}
```
block-end chunk携带一个完整的block对象--provider SDK在流结束时对该block的最终定稿。

**6.元信息收集与穷尽匹配**
```typescript
case 'usage': {
  this._usage = chunk.usage
  return
}
case 'finish': {
  this._finish = chunk.reason
  this._replayState = chunk.replayState
  return
}
default: return assertNever(chunk, 'BlockAssembler.push')
```
使用和完成是流级别的metadata，不属于任何具体块
1. 使用记录令牌计量，供上层step写入事件流用于成本追踪
2. finish记录流终止原因，是[[#三态结局裁决：驱动上层状态机]]的输入源
3. replayState是可选的端点续传状态



##### 7 agent-loop结束后，dsh在做什么

**turn结束需要‘粘性最大令牌’语义，某个步骤撞到令牌上限，后续正常完成的步骤不能覆盖这个结局，为什么agent/turn停止派发之后要在检查一次收件箱，而不是直接中断**
  首先，粘性是指max_tokens阶段事件具有粘性语义，一旦某个step达到token上限被截断，事实会被记住并保留在turn级状态，不会因为后续step正常完成就被覆盖。
如果没有上述的约束，就会有两个问题：
1. 结局降级导致信息丢失：一个回合中包含多个步骤，第2步出现max-tokens，但是第3步正常完成，直接用第3步的结果覆盖了第2步被截断的，上层调度器不知道结果是不完整的，导致总结或后续操作出错
2. 插件扩展点被架空：turn-stopping是dsh暴露给插件的最后一次干预机会。插件可能在这个时刻往收件箱塞入新消息，如果派发完后直接中断不重新检查收件箱，塞入的新消息会被忽略

###### 拆解turn收尾调度

**1.Sticky Max-tokens:末端只升不降**
```typescript
const stepEnd = await this.step(decision.assembly)
if (turnEnds === null || turnEnds.kind !== 'max-tokens') turnEnds = stepEnd
```
turnEnds是整个回合的最终结果，在步骤循环中逐步被替代，更新规则不是后者更新前者，而是max-tokens之后结局就锁定为max-tokens不会改变了
```markdown
step 1: 模型输出文本 + 调用 tool A      → stepEnd = null（继续）
step 2: 模型根据 tool A 结果继续输出     → stepEnd = { kind: 'max-tokens' }（被截断）
step 3: 模型尝试收尾                    → stepEnd = { kind: 'completed' }
```
比如第二部是max-tokens，那么turnEnds就是max-tokens，后续的step不会改变这个状态

**2.step/end的finally守卫**
```typescript
try {
  // ... step 执行 ...
} finally {
  this.session.append('step/end', { turn, step })
}
```
对于结构体的兜底，无论step返回的状态，必须保证step/start和step/end是成对出现
**3.两次检查模式：给插件留一扇门**
```typescript
// 第一次检查
if (turnEnds && this.inbox.nextStep.length === 0) {
  await this.dispatch.serial('agent/turn-stopping', { turn, signal })
  signal.throwIfAborted()
}
// 第二次检查
if (turnEnds && this.inbox.nextStep.length === 0) break
target = 'next-step'
```
第一次检查：turn有结果了，inbox里没有消息了，看起来可以结束了，但是dsh没有中断，先排除了agent/turn-stopping事件。所有注册了agent/turn-stopping的插件按照注册顺序依次传入{turn,signal}上下文。插件在这个流程中可以往inbox塞入新消息，审计日志以及触发外部通知
第二次检查：再看一次inbox是否为空，防止第一次检查的时候塞入了新消息，这里不会中断，而是继续循环。
**4.结构化错误分类：三条分支，三种语义**
```typescript
catch (error: unknown) {
  if (signal.aborted) {
    turnEnds = { kind: 'aborted', reason: signal.reason as AgentCancelCause }
    throw error
  }
  turnEnds = {
    kind: 'error',
    error: error instanceof LlmError
      ? error.failure
      : { message: errorChain(error), code: 'UNKNOWN' },
  }
  this.throwError(error)
}
```
三分类：

| 分支   | 条件             | turn结束                                                         | 后续结束                 |
| ---- | -------------- | -------------------------------------------------------------- | -------------------- |
| 中止   | signal.aborted | {kind:"已终止",reason}                                            | 抛出错误-向上传播，上层知道是主动取消  |
| 模型错误 | llmerror 实例错误  | {kind:"error",error:error.failure}                             | 保留结构化失败（包含代码消息）抛出错误  |
| 未知错误 | 其他             | {kind:"error",error:{message:errorChain(error),code:'UNKNOW'}} | 使用errorChain展平错误链为文本 |
**5.最后中的turn/end：不可跳过的闭环**
```typescript
finally {
  try {
    this.session.append('turn/end', { turn, reason: turnEnds! })
  } catch (error: unknown) {
    this.throwError(error)
  }
}
```
无论是completed、abort还是error，turn/end事件必须写入，无论发生什么都要保证turn/start和turn/end的结构完整
**6.跨回合调度：刷新控制器，准备下一轮**
```typescript
if (!this.inbox.hasPending) return false
phase.abort = new AbortController()
phase.wakeRequested = false
phase.step = 0
return true
```
如果inbox中没有新消息，就等待inbox进入新的消息
如果inbox有消息，刷新abortController创建一个新的控制器，开始重新循环



##### 7.全流程
![[agent loop循环流程图.png]]![[agent loop循环流程图.png]]
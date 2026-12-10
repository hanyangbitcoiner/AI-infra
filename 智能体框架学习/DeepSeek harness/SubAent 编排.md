
# DSH的Subagent底座

$\color{red}核心思想：$延续cordis万物皆插件的架构，使用三层结构

**第一层：把派活和控制做成标准Tool**
把subagent的能力直接注册进模型可用的工具列表
派活：支持同步等待和后台挂起，丢到后台时工具会立刻返回一个持久化的任务ID句柄，主agent可以继续干别的事
控制：把发消息、查存活、打断独立出来

**第二层：ctx.subagents统一管住"血缘树"**
通过ctx.subagents服务收口所有子Agent的生命周期。manager.ts和control.ts的治理：
1. 记录父子血缘关系与嵌套深度，防止无限套娃。
2. 统一管理并发准入和级联取消边界，确保父任务中止后子任务不会变成幽灵进程
**第三层：把怎么跑子agent完全插件化**

主循环和治理中枢不关心子agent怎么动：
1. 需要干净agent，挂subagent-spawn-in-process（inheritsparentcontext=false）
2. 需要继承上下文，挂subagent-fork-in-process
3. 需要唤醒外部claude、codex挂subagent-acp。

# DSH subagent编排架构与Linux进程管理对比

**独立上下文 VS 独立虚拟内存**
Linux：每启动一个新进程，系统分配一块独立的虚拟内存空间，彼此的内存完全隔离、不重叠

DSH：通过subagent-spawn-in-process派生子agent，子agent的上下文不影响主agent，主agent只拿到最后的总结

**继承历史分支 VS fork()**
Linux：在文件夹里把一个文件复制粘贴出一份新副本，子进程拥有父进程当时状态的所有快照，但fork之后就是各自隔离管理

DSH：subagent-fork-in-process，直接将父agent的会话历史复制一份给子agent

**非阻塞派单与后台运行**

Linux：终端输入命令时命令末尾加&丢到后台，前台会返回给用户使用权

DSH：DSH给派活工具tool-subagent加了run_in_background:true，主agent可以去干别的事 ^6cb72d


**子Agent ID与内核进程表、PID**

Linux：内存完全隔离之后，真正管理所有进程的是Linux内核，内核维护进程表，每新建一个后台进程就会分配一个pid号

DSH： 主agent通过ctx.subagents服务统一把子agent登记在案，并在派活瞬间给主agent一个子 agent id

**查状态、中途插话与ps、进程间通信**

Linux：找内核搭桥，ps是随时列出当前系统哪些进程或者、处于什么状态；通过内核提供的通信pipe，给运行中的进程喂新输入，或唤醒挂起的进程

DSH：主agent通过tool-subagent-control工具进行系统，list_agents是列出有哪些子agent，send_message是发送消息，如果是在working，就插进steer。

**强杀止损与kill、防孤儿进程**

Linux：发现后台进程失控死循环，用kill报上PID发信号强杀；父进程退出时连带清理名下的子进程

DSH：子agent陷入死循环一直烧token时主agent拿子agent id调interrupt_agent，把取消信号打进子agent的循环。

# 单进程如何像操作系统一样管住多任务

多agent框架demo可以使用$\textcolor{red}{主agent发起调用->阻塞等待子agent跑完->拿回结果字符串}$

三个边界问题：
1. 主循环被长耗时任务锁死：子agent工具调用阻塞await，主agent的step会卡死在工具执行期，用户发暂停当前操作，主agent也看不到
2. 异步派出之后失联：把子agent在后台跑、工具立刻返回。问题是主agent怎么中间过程补充新线索，怎么知道跑没跑完，怎么知道方向是否又错
3. 控制逻辑和底层运行时耦合：子agent可能跑在本地同进程也可能是外部claude的acp，如果把发消息和打断绑死在一种启动工具上，换个运行时控制接口就全废

**将"派活"和"控制"拆成两个独立的插件**

  1. @deepseek-ai/dsh-tool-subagent：只负责"派活"。ctx.tools注册委派工具，把任务路由给配置的Provider（spawn、fork、acp等）
  2. @deepseek-ai/dsh-subagent-control：只负责"遥控"。注册一套与provider无关的通用控制工具

**run_in_background双模式与"进程句柄"**
[[#^6cb72d]]这里的run_in_background分为：
1. 前台同步模式：即run_in_background=false，适合几十秒出结果，主agent必须拿到结论才能往下走的任务
2. 后台异步模式：多任务的核心，类似操作系统的fork/exec，工具不会等待子任务结束，在子agent创建后返回一个子agent ID，主agent拿到ID后，当前step立即释放。

**send_message的智能双态路由+强杀打断**

1. send_message：运行中插入话纠偏，空闲时自动唤醒
		如果子agent在working，中间消息直接steer进入到inbox中的next-step槽位中进行等待
		如果子agent处于idle，唤醒驱动器，开启新的turn
2. list_agents与interrupt_agent：盘点与止损
		list_agents：主agent盘点自己名下有哪些子agent
		interrupt_agent：发现子agent进入死循环，或者用户提前叫停，主agent根据id发起中断。


# 多agent底座的安全与隔离

三个安全与隔离问题：
    1. 派子agent时，给一张白纸spawn还是继承快照fork
    2. 如果允许子agent拆任务，怎么防止无限套娃喝并发爆炸
    3. 主agent下挂了一颗多叉树，点停止时，怎么保证整棵树彻底停下



**上下文隔离的双策略：spawn VS Fork**
$\color{red}什么时候值得开一个子agent？$
    DSH中时吧两种上下文隔离原语注册成provider、写进tool schema交给主Agent在运行时通过tool calling决策
1. spawn:  当inheritsParentContext=false，子agent冷启动，完全不继承，直接一份prompt；适用场景是边界清晰、两句话能交代清楚的独立任务
2. Fork：当inheritsParentContext=ture。主agent的对话历史拍一份快照给子agent；使用场景是前几十轮已经对齐业务约束、报错日志等。

**血缘树治理：防止无限套娃和并发爆发**

1. 血缘深度硬限：调度中心在内存中维护每个节点的父子血缘链与深度。一旦达到maxDepth新派生请求直接拦截或者把subagent派活工具摘除
2. 并发门控：超出的请求排队等待或被门控拦截

**多叉树级联取消**

三道防线：
1. 内存建树+AbortSignal遍历级联取消：每个运行任务绑定独立取消控制器和取消信号，一旦触发，沿着血缘树遍历停止所有激活的子agent节点。
2. 底层流式断连+等待安全点检查：正在调用大模型吐字的节点，AbortSignal直接透传到底层流式请求，信号触发，http连接物理中断
3. 入口校验防竞争状态：若用户点击停止的同一时刻准备新建孙代理，调度入口校验父节点的取消状态，如果是外部provider如codex，取消信号映射为系统级进程skill

# 子agent怎么调用claude

使用node.js的child_process启动一个cli子进程会有边界问题：
1. 协议与形态完整的共有：同进程的子agent ReactLoopAgent内存；而外部claude各有各的cli参数、会话协议和输出格式
2. 不能"射后不理"，必须支持半路交叉
3. 跨进程生命周期与"孤儿进程"风险

**使用subagentprovider统一契约，把不协议拉平**
1. 模型委派与控制层：主agent只认tool-subagent和tool-subagent-control，不知道子agent在跑同进程还是外部进程
2. 调度与血缘治理中枢：catalog.ts：维护所有已注册的SubagentProvider插件；
manager.ts无论同进程还是外部进程，统一分配句柄ID、挂载父子血缘树、执行同一套深度与并发门控；control.ts统一负责消息双态路由和级联AbortSignal广播
 3. 可插拔运行层：所有运行时只要实现了types.ts定义的subagentProvider契约并注册进catalog.ts，上层调度和工具代码均无需改动即可接入

 **用fork+exec+导管管道进程，让外部cli听懂send_message**

四组任务时钟的跨任务队列：
1. subagent-claude-code与subagent-codex：直接封装本机的claude与codex的启动参数、工作目录等
2. subagent-acp：给予acp协议，把任何支持acp的外部agent包装成标准的subagentProvider
3. subagent-dsh-sdk：以sdk形态独立运行的dsh实例作为跨进程子节点接入

**从AbortSignal到系统级kill，整个树零残留**

1. 当主进程触发取消时，control.ts将abortSignal沿着内存里的父子血缘树逐层广播给每一个活跃子节点。
2. 对于subagent-acp、subagent-claude-code、subagent-codex此类跨进程Provider，优先尝试协议层的优雅中断，必要时进行系统级kill
3. 保证父任务一旦停止，无论是同进程还是外部os进程，整棵树一个不留


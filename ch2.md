# 第2章 Trace 与 Span：调用链的基本单元

**一句话**：`Traces` 是一次请求穿过应用的路径，`Span` 是路径上的工作单元，二者按父子关系拼成一棵`调用树`。

**为什么需要它**：如果每个服务只记录自己的日志，你得到的就是一堆散点。官方文档把 `Traces` 定义为请求在应用中的路径：无论应用是单体加一个数据库，还是复杂的服务网格，追踪都是理解请求完整路径的关键。要让这条路径可存储、可查询、可比较，必须有统一的数据单元。`Span` 就是这样的单元——它代表一段工作或操作，是 `Traces` 的构建块。没有这个抽象，不同系统记录的东西无法对齐，更谈不上跨系统拼图。

**核心结构**：官方定义里，一个 `Span` 包含操作名、父 `Span` 的 ID、开始与结束时间戳、`Span` 上下文、属性、事件、链接与状态。根 `Span` 标记整个操作的起止，它有 `trace_id` 却没有 `parent_id`；子 `Span` 与根共享 `trace_id`，并持有指向父节点的 `parent_id`。`Span` 上下文包含 `Trace ID`、`Span ID`、Trace Flags 与 Trace State。`span_id` 标识自身，`parent_id` 表达层级。`Span` 状态有 Unset、Error、Ok 三种，kind 有 Client、Server、Internal、Producer、Consumer 之分，用来提示后端如何组装链路。这些字段让 `Span` 看起来像带上下文的结构化日志，但多了层级与关联。

**关键设计**：B 站实践参考 Google Dapper 论文：为每个请求生成全局唯一的 `traceid`，端到端透传，每一层生成一个 `spanid`，用 `traceid` 串联孤立日志，用 `spanid` 与 level 表达父子关系；核心概念是 Tree、`Span`、`Annotation`。Dog 系统则用 `Transaction` 与 `Event` 两种 `Message`：`Transaction` 带 duration，可统计 max、min、avg 与 `P90`、`P95`、`P99`；`Event` 只记发生次数。`Transaction` 的 children 可以嵌套，最终形成树。两种模型名字不同，本质都是「一个带时间与层级的节点」。

**拆解**：
### 1. Trace 是路径，Span 是节点
把 `Traces` 想成一次请求的地图，`Span` 是地图上的站点。地图由站点按父子关系连成，站点自带进出时间，于是耗时分布天然可见。

### 2. 父子关系与时间戳偏差
客户端与服务端时间戳来自不同主机，存在偏差：客户端发请求之后服务端才收到，服务端先响应客户端才收到。服务端 RPC 的时间戳因此有上下限，解读耗时时要意识到这一点。

### 3. 树、有向无环图与链接
Jaeger 的数据模型把 `trace` 看成 `Spans` 组成的有向无环图；`Span` 可以嵌套，也可以用 `Span` Links 表达因果关联。既有树状层级，也允许跨链关联。

### 4. 从 Message 到 Tree
Dog 客户端不投递单个 `Message`，而是组织成 `Tree` 投递：它持有 root `Transaction` 的引用与机器信息，`treeId` 保证全局唯一。服务端再把树铺平（deflate）后处理，树与扁平结构之间可以来回转换。

**今天怎么做**：打开任意一条 trace 视图，从根 `Span` 往下数三层，记录每层的操作名与耗时占比。再找一个没有父节点的 `Span`，确认它确实是入口；如果入口不唯一，说明上下文在某一层断了。

<div class="chapend" markdown="1">

**容易误解的地方**：把 `Span` 当成一条普通日志。日志只有时间与内容，`Span` 还有 duration、父子关系与状态，能表达「哪段工作包含哪段工作」。

**记住这一句**：`Traces` 是路径，`Span` 是带时间与层级的节点；根 `Span` 没有 `parent_id`，子 `Span` 共享同一个 `trace_id`。

</div>

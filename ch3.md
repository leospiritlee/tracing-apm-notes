# 第3章 上下文传播：跨进程怎么串起来

**一句话**：`上下文传播`是把散落在不同进程的 `Spans` 拼成同一条 `Traces` 的机制，`traceparent` 头是它最常见的载体。

**为什么需要它**：每个服务都能独立创建 `Span`，但如果没有机制把「这是同一个请求」这件事告诉下游，各服务的 `Span` 就是互不相干的散点。官方文档把 `Context Propagation` 称为 `Distributed Tracing` 的核心概念：有了它，`Spans` 无论在哪里生成，都能彼此关联并组装成一条 trace。它也让 traces、metrics、logs 三类信号跨服务边界互相关联，是从「单机日志」走向「全链路证据」的关键一步。

**核心结构**：要分清 context 与 propagation 两件事。Context 是承载发送方与接收方信息、用于把信号彼此关联的对象；Propagation 是在服务与进程间搬运 context 的机制，负责序列化与反序列化，通常由埋点库自动完成。服务 A 调用服务 B 时，把 `trace_id` 与 `span_id` 放进 context；B 提取后创建一个属于同一 trace 的新 `Span`，并把 A 的 `Span` 设为父节点。发送侧把 context 注入载体（如 HTTP 头），接收侧再提取出来。默认 propagator 使用 `W3C TraceContext` 规范定义的 `traceparent` 头，版本号、trace-id、parent-id、trace-flags 四段串起父子关系。

**关键设计**：本地实践给出一种等价的三 ID 方案：跨应用调用传递 `treeId`、`parentTreeId`、`rootTreeId` 三个参数。入口 A 的 `treeId` 是所有节点的 `rootTreeId`，B 的 `parentTreeId` 是 A 的 `treeId`；A 调用 B 前会提前为 B 生成 `treeId`，B 收到后发现已有便直接使用。官方生态则走标准化路线：`OpenTelemetry` 通过 `Baggage` 携带用户自定义的键值对元数据，SDK 还能把 Trace ID 与 `Span ID` 注入日志记录，实现日志与链路的自动关联。标准化让不同语言、不同厂商的组件可以互操作，这也是从内部「特殊系统」走向开源协议的主线。

**拆解**：
### 1. context 与 propagation 是两件事
一个负责装什么信息，一个负责怎么运过去。混淆二者，排查时会分不清是字段没带上，还是头部没被正确读取。

### 2. traceparent 头怎么走
它随请求在带内传播，只告诉接收方「有一条链正在进行」，不携带操作名等细节。`Reporter` 再把完成的 `Span` 异步上报到后端，避免追踪系统拖慢业务请求。

### 3. 三 ID 方案与 Dapper 模型对照
`rootTreeId` 对应全局 trace 标识，`parentTreeId` 与 `treeId` 一起表达层级，和 Dapper 的 `traceid` 加 `spanid` 思路同源，只是落地形态不同。

### 4. 传播到日志与指标
`异常日志`若发生在采样上下文中，`traceId` 与 `spanid` 会作为元数据写入，前端可直达分布式跟踪；`用户日志`也可在请求头返回 `traceId`，按它并行搜索索引聚合排序。指标侧则可在该上下文中聚合度量值。

**今天怎么做**：在两个服务之间发一条测试请求，抓包检查 `traceparent` 是否随请求头透传，再确认下游创建的 `Span` 父 ID 是否指向上游。若中间经过消息队列，重点检查生产与消费两端有没有做注入与提取。

<div class="chapend" markdown="1">

**容易误解的地方**：以为请求有唯一 `TraceID` 就自动串起来了。标识只有在每一跳都被透传并被正确提取时才有意义，缺一跳链路就断开。

**记住这一句**：context 装信息，propagation 运信息；`traceparent` 每跳都要透传，链路才不断。

</div>

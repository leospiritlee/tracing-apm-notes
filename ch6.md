# 第6章 指标与日志：三大支柱怎么配合

**一句话**：`Metrics` 发现系统何时异常，`Traces` 定位哪一环异常，`Logs` 给出该环的上下文证据，三者闭环才是`可观测性`。

**为什么需要它**：`Prometheus` 加 `Grafana` 对机器健康、URL 访问统计、QPS、`P90`、`P99` 支持得很好，做监控大屏非常合适，但通常不能帮助排查问题——它看到的是系统压力高、系统不行了，却不能一下子看出为什么高、为什么不行。反过来，只有日志没有跨服务关联，排障时仍要人工拼接。官方文档也把 traces、metrics、logs 并列为信号，`SkyWalking` 覆盖 Tracing、Metrics、Logging、Profiling、Event，正是朝三合一演进。三大支柱各自有明确分工，缺一环就断链。

**核心结构**：`Logs` 侧，`ELK` 由 `ElasticSearch`、`Logstash`、`Kibana` 组成；采集有两条主流路径：`FileBeat` 收集落盘日志发给 `Logstash`，或应用直接写 `Kafka` 由 `Logstash` 消费。每条日志含 ip、thread、class、timestamp、`traceId`、message，排查时先按关键字搜到一条，再用 `traceId` 搜出整条链路。`Metrics` 侧，`Cat` 的 transaction 与 problem 视图、Dog 的 `type`、`name`、`status` 三级报表是典型；`Prometheus` 以内存存储计算、从各端 pull 数据见长，`Grafana` 负责可视化，可查询 `ElasticSearch`、`ClickHouse`、`MySQL`。`Traces` 侧负责单次请求的完整路径与样本。

**关键设计**：综合报告口径认为，三支柱不是并列冗余，而是「`Traces` 定位哪一环、`Logs` 给出该环证据、`Metrics` 发现何时整体异常」的闭环。`Metrics` 与 `Traces` 的数据结构都是调用树，区别在于枝叶多不多：`Traces` 一个请求的数据极全，适合排障却不适合对所有节点做报表统计；`Metrics` 面向统计而生，只统计入口与耗时大的关键节点，树不能太茂盛。工程上常用少量样本串起 trace，作为成本与现场之间的折中。官方生态更进一步：`SkyWalking` 的原生 agent 能把追踪上下文与日志自动绑定，Event 数据还能解释指标上的峰值与低谷。

**拆解**：
### 1. Logs：从关键字到 traceId
日志最贴近业务，数据量也最大，通常要支持至少一周存储。有了 `traceId` 字段，日志从「单机文本」升级为「可跨服务关联的事件」。

### 2. Metrics：从报表到黄金信号
`Transaction` 带 duration，可统计 max、min、avg 与分位数；`Event` 只统计次数。报表回答「某个 URL 被请求多少次、`P90` 多少毫秒、错误数多少」，是告警的主要数据来源。

### 3. Traces：从统计到现场
看到某个接口失败率高或 `P90` 高，只知道出了问题；点进 `sample` 进入 trace 视图，才能看到具体是哪个节点慢、哪一环抛异常。

### 4. 三合一平台与事件
`SkyWalking` 支持 `OTLP` 之外的多种格式，并可整合 `Zipkin`、`OpenTelemetry`、`Prometheus` 等来源；Event 与指标、链路、日志联动，解释峰值与辅助`根因分析`。

**今天怎么做**：选一条最近告警，按顺序写下：哪个 `Metrics` 曲线先动、对应的 `traceId` 是哪条、该节点日志写了什么。三行缺一行，就说明三大支柱之间还有一处没缝合。

<div class="chapend" markdown="1">

**容易误解的地方**：以为三支柱是三套互不相干的系统，各建各的看板。没有统一标识贯通，三套系统只会给出三个互相矛盾的说法。

**记住这一句**：指标发现、链路定位、日志举证；用 `traceId` 把三者缝成一条证据链，才叫可观测。

</div>

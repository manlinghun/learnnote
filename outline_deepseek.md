# 资深高级 Java 架构师专业技能知识体系

本体系面向 10+ 年经验、主导过大规模分布式系统 的资深架构师，涵盖从战略规划到代码落地的全栈能力。按 8 大维度 展开，每个维度内再细分层次。

## 一、架构设计核心能力

### 1.1 架构方法论

- **领域驱动设计 (DDD)**：战略建模（限界上下文、上下文映射）、战术建模（实体、值对象、聚合、领域事件、CQRS）、事件风暴工作坊
- **架构风格**：分层架构、六边形架构（端口-适配器）、整洁架构（Clean Architecture）、洋葱模型
- **架构评估**：ATAM (Architecture Tradeoff Analysis Method)、质量属性场景、风险/非风险/敏感点/权衡点分析
- **技术选型**：开源许可证合规性、社区活跃度评估、技术雷达构建、POC 设计、迁移成本估算

### 1.2 架构视图（4+1 视图）

- **逻辑视图**：包结构、模块职责、接口契约（OpenAPI/GraphQL）、事件契约（AsyncAPI）
- **开发视图**：工程结构（多模块 Maven/Gradle）、代码规范、构建流水线设计
- **进程视图**：进程/线程模型、线程池配置、Actor/响应式模型
- **物理视图**：机房/可用区部署、容器编排、网络拓扑、负载均衡策略
- **场景视图**：关键流程时序图（登录、下单、支付、通知等）

### 1.3 非功能需求（NFRS）设计

- **可用性**：SLA 定义（99.99%→年度宕机 52min）、故障转移、健康检查与自愈、优雅降级
- **可扩展性**：水平/垂直扩展策略、无状态设计、数据分片、读写分离
- **可维护性**：可观测性（Log/Metric/Trace）、配置热更新、在线迁移方案
- **安全性**：纵深防御、零信任模型、数据加密（传输/存储）、权限模型
- **合规性**：GDPR/等保/PCI-DSS 对应架构约束

## 二、分布式系统与中间件

### 2.1 分布式理论基础

- **CAP / PACELC**：根据业务场景取舍（AP vs CP），ZooKeeper (CP) vs Eureka (AP)
- **一致性模型**：强一致性、顺序一致性、因果一致性、最终一致性（弱/单调读/写）
- **分布式事务**：
  - 2PC/3PC（XA），TCC（Try-Confirm-Cancel），Saga（协调/编排），本地消息表+轮询，最大努力通知
  - 事务消息（RocketMQ）、Seata 模式（AT/TCC/Saga/XA）
- **共识算法**：Raft (选主/日志复制)、Zab、Paxos (Basic/Multi) – 理解原理，不要求实现
- **分布式 Id 生成**：雪花算法（时钟回拨处理）、Leaf（美团）、UidGenerator（百度）、基于 DB 号段
- **分布式链路追踪**：TraceId/SpanId 注入，采样策略，W3C TraceContext，OpenTelemetry 规范

### 2.2 微服务架构

- **服务拆分原则**：基于业务能力（DDD 限界上下文）、基于团队结构（康威定律）、拆分粒度（微 vs 小 vs 中）
- **服务通信**：
  - 同步：REST (HTTP/2, gRPC), Dubbo (Triple), Thrift；序列化（JSON, Protobuf, Kryo, Hessian）
  - 异步：消息队列（Kafka, RocketMQ, RabbitMQ），事件驱动架构 (EDA)，Webhook
- **服务契约**：OpenAPI 3.0, gRPC proto, GraphQL Schema, 版本管理（URI/Header/Content-Negotiation）
- **服务注册与发现**：Eureka（AP）、Nacos（CP+AP）、Consul、ZooKeeper；服务健康检查、元数据管理
- **服务调用**：Feign/OpenFeign 封装、重试/超时/熔断配置、负载均衡策略（轮询/加权/最少连接/一致性哈希）
- **配置管理**：外部化配置（Config Server/Nacos/Apollo）、配置加密、动态刷新、环境隔离
- **API 网关**：Spring Cloud Gateway（路由/过滤器/限流/断路器）、Kong、Apache APISIX；BFF 模式（Backend for Frontend）

### 2.3 消息中间件

- **Kafka**：分区/副本/ISR 机制、生产者幂等/事务、消费者位移提交（自动/手动）、Exactly-Once、死信队列、流处理（Kafka Streams）
- **RocketMQ**：延迟消息、事务消息、顺序消息、消息轨迹、NameServer 路由
- **RabbitMQ**：AMQP 模型（Exchange/Queue/Binding）、确认/回执、TTL/死信、镜像队列
- **Pulsar**：分层存储、多租户、计算存储分离（对比 Kafka 优劣）
- **选型考量**：吞吐量、延迟、可靠性、顺序、消费模式（队列 vs 发布订阅）、运维复杂度

### 2.4 缓存中间件

- **Redis**：
  - 数据结构（String/Hash/List/Set/SortedSet/Bitmap/HyperLogLog/Geo/Stream）
  - 持久化（RDB/AOF 混合）、主从复制、哨兵、集群（Hash Slot）
  - 性能优化：Pipeline、Lua 脚本、客户端缓存（Client-side caching）、连接池
  - 淘汰策略（LRU/LFU/TTL）、缓存问题（穿透/雪崩/击穿）及解决方案（布隆过滤器、互斥锁、随机过期）
  - 分布式锁（Redlock 争议、Watchdog 续期、Lua 原子释放）
- **Caffeine**：本地缓存（W-TinyLFU 算法）、异步加载、刷新策略
- **多级缓存**：本地（Caffeine）+ 分布式（Redis）+ CDN（静态资源），缓存一致性（失效/更新/监听）

### 2.5 数据存储与访问

- **关系型数据库**：
  - MySQL：InnoDB 事务隔离级别、MVCC、索引（B+Tree/全文/哈希）、执行计划分析、慢查询优化、分库分表（ShardingSphere/MyCat）
  - 读写分离（主从延迟处理）、多活双写方案（Canal 同步）
  - 数据迁移工具（pt-online-schema-change, gh-ost）
- **NoSQL**：
  - Elasticsearch：倒排索引、分词器、聚合查询、集群分片/副本、冷热数据分离
  - MongoDB：文档模型、分片集群（Range/Hash/Zoned）、聚合管道、事务（4.0+）
  - HBase：列族、Region 分裂、RowKey 设计、二级索引（Phoenix）
  - Cassandra：一致性级别（QUORUM/LOCAL_QUORUM）、数据分布（Partitioner）、轻量级事务（LWT）
  - NewSQL：TiDB（分布式 HTAP）、OceanBase、CockroachDB – 适用场景与迁移策略
- **数据访问层**：MyBatis（动态 SQL/拦截器）、JPA/Hibernate（N+1 问题）、JdbcTemplate、R2DBC（响应式）

### 2.6 搜索与推荐引擎

- **Elasticsearch 集群调优**（刷新间隔、段合并、缓存、熔断器）
- **排序与打分**（TF-IDF/BM25）、自定义评分脚本
- **近实时搜索（NRT）原理**、数据同步方案（Canal+MQ+ES）

## 三、云原生 & 容器化 & 编排

### 3.1 容器与镜像

- **Docker**：Dockerfile 优化（多阶段构建、层缓存）、镜像安全扫描（Trivy/Clair）、镜像仓库（Harbor）
- **容器运行时**：containerd、CRI-O，与 Docker 的演进关系

### 3.2 Kubernetes（K8S）

- **核心资源**：Pod、Service（ClusterIP/NodePort/LoadBalancer/Ingress）、Deployment/StatefulSet/DaemonSet/Job/CronJob
- **调度策略**：节点亲和性、Pod 亲和/反亲和、污点与容忍、资源配额（LimitRange/ResourceQuota）
- **网络**：CNI（Calico/Flannel）、网络策略（NetworkPolicy）、Service Mesh 集成（Istio）
- **存储**：PV/PVC/StorageClass、CSI 插件（Ceph/NFS/云盘）、动态供给
- **可观测性**：Metrics Server、Prometheus + Grafana、事件审计、日志采集（EFK/ Loki）
- **安全**：RBAC（Role/ClusterRole）、PodSecurityPolicy（v1.25 废弃→PSA）、OIDC 认证、镜像签名
- **Operator 模式**：CRD + Controller（Kubebuilder/Operator SDK）管理有状态应用

### 3.3 Service Mesh

- **Istio**：数据面（Envoy）、控制面（Pilot/Mixer/Citadel）、流量管理（VirtualService/DestinationRule）、mTLS、金丝雀发布、故障注入
- **对比 Linkerd / Consul Connect**，Sidecar 性能开销评估

### 3.4 Serverless

- **函数计算（FaaS）**：AWS Lambda / 阿里云 FC / 腾讯 SCF，冷启动优化，事件源集成
- **Knative**：基于 K8S 的 Serverless 平台，自动缩放（KPA/HPA）

## 四、性能优化与稳定性

### 4.1 JVM 深度调优

- **内存模型**：堆（年轻代/老年代/元空间）、非堆（CodeCache、DirectBuffer）、线程栈
- **垃圾回收器**：G1（目标停顿、Region、SATB）、ZGC（并发、染色指针）、Shenandoah；选择策略与参数调优（-XX:MaxGCPauseMillis, -XX:ConcGCThreads）
- **GC 日志分析**：GCViewer、GCEasy，或使用 JFR（Java Flight Recorder）
- **JIT 编译**：分层编译（C1/C2）、内联、逃逸分析、锁消除、标量替换；-XX:+PrintCompilation 分析
- **类加载**：双亲委派、热部署（OSGi/自定义类加载器）、Metaspace 溢出排查
- **诊断工具**：jmap（堆转储）、jstack（线程栈）、jstat（统计）、jcmd、VisualVM、Arthas、MAT（Shallow/Retained Heap、OQL）

### 4.2 应用性能调优

- **线程模型**：IO 模型（BIO/NIO/AIO）、Netty 事件循环、虚拟线程（Project Loom / Java 21+）
- **并发工具**：CompletableFuture 异步编排、ForkJoinPool 工作窃取、Reactive Streams（Reactor/RxJava）
- **连接池优化**：HikariCP 参数（maxLifetime/connectionTimeout/leakDetection）、数据库连接/HTTP 连接池
- **批量处理**：批量插入/更新、游标分页（Keyset Pagination）、大文件分片处理（多线程 + 临时文件）
- **锁优化**：细粒度锁、读写锁、StampedLock、乐观锁（CAS + 版本号）、无锁结构（ConcurrentHashMap、LongAdder）

### 4.3 数据库性能

- **SQL 优化**：覆盖索引、索引下推、索引合并、MRR；避免隐式转换、函数导致索引失效
- **执行计划解读**（type/rows/extra），使用 EXPLAIN FORMAT=JSON 深入分析
- **慢查询日志分析**（pt-query-digest）、SQL 审核平台（Yearning/Archery）
- **数据归档与分区**（RANGE/LIST/HASH/KEY）、冷热数据分离

### 4.4 容量规划与压测

- **压测工具**：JMeter（分布式压测）、Gatling、wrk、ab；全链路压测（影子库/挡板）
- **监控指标**：TPS/RT/QPS/Error%，资源（CPU/Mem/IO/Network），水位线设置
- **弹性扩缩容策略**：基于 Prometheus 自定义指标（KEDA）、HPA/VPA

### 4.5 系统稳定性模式

- **限流**：令牌桶/漏桶（Guava RateLimiter、Redis+Lua 分布式限流、Sentinel）、集群限流
- **熔断**：断路器模式（Hystrix/Resilience4j）、半开状态、滑动窗口统计
- **降级**：开关降级、默认值降级、缓存降级、功能降级（非核心功能关闭）
- **重试**：指数退避 + 抖动（Exponential Backoff + Jitter），重试风暴预防
- **超时**：连接超时/读超时/写超时分级设置，避免级联超时
- **隔离**：线程池隔离、信号量隔离、机房隔离、舱壁模式

## 五、数据工程 & 大数据

### 5.1 数据管道

- **CDC（Change Data Capture）**：Debezium / Canal / Maxwell，解析 MySQL binlog 同步至 Kafka/ES
- **ETL/ELT**：Apache Flink（流批一体）、Spark（Streaming）、DataX（离线同步）
- **数据湖**：Iceberg / Hudi / Delta Lake，ACID 与时间旅行

### 5.2 实时计算

- **Flink**：状态管理（RocksDB）、Checkpoint（Exactly-Once）、窗口（滑动/滚动/会话）、水印（Watermark）、旁路输出
- **Spark Streaming**：微批处理（DStream）、结构化流（Continuous Processing）

### 5.3 数据仓库

- **数仓分层**（ODS/DWD/DWS/ADS）、维度建模（星形/雪花）、缓慢变化维度（SCD Type1/2）
- **OLAP 引擎**：ClickHouse（向量化、MergeTree）、Doris、Presto/Trino（联邦查询）

### 5.4 数据治理

- **数据血缘、数据质量**（Great Expectations）、元数据中心（Atlas/DataHub）
- **数据隐私脱敏**（静态/动态）、数据生命周期策略

## 六、安全架构

### 6.1 认证与授权

- **认证协议**：OAuth2（授权码/隐式/密码/客户端凭证）、OIDC（ID Token）、SAML、CAS
- **授权模型**：RBAC（角色）、ABAC（属性）、ReBAC（关系）；Spring Security / Shiro
- **JWT**：签名（HS256/RS256/ES256）、有效期、刷新令牌、黑名单（Redis）
- **SSO**：统一登录（CAS/OIDC）、多因素认证（MFA）

### 6.2 网络安全

- **TLS/SSL 配置**（HTTPS）、证书管理（Let's Encrypt/内部 CA）、双向认证（mTLS）
- **防火墙（WAF）**、DDoS 防护（流量清洗）、IP 黑白名单
- **内网隔离（VPC）**、跳板机/堡垒机、零信任网络（BeyondCorp）

### 6.3 应用安全

- **OWASP Top 10**：注入（SQL/NoSQL）、XSS、CSRF、SSRF、文件上传漏洞、反序列化漏洞
- **输入校验**（白名单/正则）、输出编码、参数化查询
- **敏感数据加密存储**（AES-256-GCM）、脱敏显示（手机号/身份证掩码）
- **日志脱敏、审计日志**（操作记录不可篡改）

### 6.4 供应链安全

- **依赖漏洞扫描**（OWASP Dependency Check / Snyk / Trivy）
- **软件物料清单（SBOM）生成**；组件版本策略（禁止 SNAPSHOT 进生产）
- **容器镜像安全扫描 + 签名验证**（Cosign）

## 七、DevOps & 持续交付

### 7.1 CI/CD

- **CI 工具**：Jenkins（Pipeline as Code）、GitLab CI、GitHub Actions、Azure DevOps
- **流水线设计**：多阶段（构建→单元测试→集成测试→安全扫描→镜像构建→部署→验收）
- **质量门禁**：SonarQube（质量阈）、测试覆盖率阈值、漏洞数限制
- **制品管理**：Maven 私有库（Nexus/Artifactory）、容器镜像仓库（Harbor/ACR）

### 7.2 基础设施即代码（IaC）

- **Terraform**（多云编排）、Pulumi（用编程语言定义基础设施）
- **配置管理**：Ansible（无代理）、Chef/Puppet（但已渐少）
- **环境一致性**：容器化 + K8S YAML/Helm 模板

### 7.3 可观测性（Observability）

- **Metrics**：Prometheus（数据模型、PromQL）、Micrometer（Java 埋点）、业务指标（Counter/Gauge/Histogram/Summary）
- **Logging**：ELK（Filebeat→Logstash→ES→Kibana）、Loki（标签索引）、结构化日志（JSON）、日志轮转/保留策略
- **Tracing**：Jaeger / Zipkin，采样策略（概率/速率/尾部采样），与 W3C TraceContext 集成
- **告警**：Alertmanager（分组/抑制/静默），告警分级（P0/P1/P2），值班 on-call 流程

### 7.4 混沌工程

- **故障注入**：Chaos Mesh / Gremlin / Litmus（模拟网络延迟、Pod 删除、节点宕机）
- **稳态假设、最小爆炸半径、韧性测试**（GameDay）

## 八、团队管理 & 技术领导力

### 8.1 技术战略

- **技术路线图**（年度/季度），技术债管理（债务量化、偿还计划）
- **研发效能度量**（DORA 指标：部署频率、变更前置时间、恢复时间、变更失败率）
- **技术雷达构建**，引入新技术的决策流程（RFC 机制）

### 8.2 架构治理

- **架构委员会**（ARB），架构评审 Checklist（非功能需求、安全合规、可扩展性）
- **设计文档规范**（ADR – Architecture Decision Record），记录决策背景与权衡
- **代码与架构一致性校验工具**（ArchUnit / JDepend）

### 8.3 团队培养

- **技术梯队建设**（P5-P9 能力模型），导师制（Mentorship）
- **内部分享、技术沙龙、对外技术布道**
- **面试官能力**：技术面试题库构建、行为面试法（STAR）

### 8.4 项目管理

- **敏捷/Scrum/Kanban 落地**，需求拆解（Epic→Feature→Story）
- **风险管理**（识别→评估→缓解→监控），依赖管理
- **跨团队协作**（上下游、产品、运营、运维、安全）

## 九、软技能（横向支撑）

- **沟通能力**：与 CTO/业务方沟通（非技术语言），技术方案宣讲，冲突调解
- **文档能力**：架构方案、技术白皮书、运维手册、API 文档（Swagger/AsciiDoc）
- **商业敏感度**：理解业务痛点，技术投资回报分析（ROI），成本优化（FinOps）
- **学习能力**：阅读源码（Spring、Netty、Kafka 等），跟进 JCP 规范（Jakarta EE），参与开源社区
- **危机处理**：线上故障应急指挥（Incident Commander），Root Cause Analysis（5-Why），事故报告与改进

## 十、典型技术栈组合参考（按场景）

| 场景 | 技术选例 |
|------|----------|
| 高并发交易系统 | Spring Boot + Dubbo + Redis Cluster + MySQL (ShardingSphere) + RocketMQ + Sentinel + K8S |
| 大数据实时分析 | Flink + Kafka + ClickHouse + Doris + Hudi + Superset |
| 微服务 + 云原生 | Spring Cloud Alibaba (Nacos, Sentinel) + Istio + Prometheus + Jaeger + ArgoCD |
| 低延迟金融交易 | Netty + Disruptor + Chronicle Queue + ZGC + RDMA（若需） |
| 企业级中台架构 | DDD 多模块 + CQRS/Event Sourcing + Axon Framework + MongoDB + Elasticsearch |

---

最后强调：架构师不是"技术百科全书"，而是 **权衡大师** —— 能在业务、技术、团队、时间、成本之间找到最优解。持续保持对底层原理的好奇心，同时锤炼抽象思维和系统思考能力，才是本体系的核心要义
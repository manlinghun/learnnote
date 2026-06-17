# 资深高级 Java 架构师专业技能知识体系

## 1. Java核心技术

### 1.1. Java基础
- 语言特性
  - 面向对象编程（封装、继承、多态）
  - 数据类型
  - 接口与抽象类
  - 泛型编程
  - 异常处理机制
  - 注解（Annotation）
  - 反射机制
  - 枚举类型
  - Lambda表达式与函数式编程
  - Stream API
- 基础API
  - 集合框架（Collection、Map等）
  - IO/NIO
  - 并发包（java.util.concurrent）
  - 时间日期API（java.time）
  - 正则表达式

### 1.2. JAVA集合框架
- Collection
  - List
  - Set
  - Queue
- Map
  - HashMap
  - LinkedHashMap
  - ConcurrentHashMap
  - TreeMap
  - HashTable

### 1.3. 多线程与并发编程
- 线程基础
  - 线程创建与管理
  - 线程状态转换
  - 线程同步机制
- 并发工具类
  - 锁机制（synchronized、ReentrantLock）
  - 读写锁（ReadWriteLock）
  - 信号量（Semaphore）
  - 倒计时门闩（CountDownLatch）
  - 循环栅栏（CyclicBarrier）
  - 阻塞队列
  - 线程池（ThreadPoolExecutor）
- 并发容器
  - ConcurrentHashMap
  - CopyOnWriteArrayList
  - BlockingQueue实现类
- 并发编程实践
  - 线程安全性
  - 死锁预防与检测
  - 并发性能优化

### 1.4. JVM深入理解
- 内存模型与管理
  - JVM内存结构（堆、栈、方法区等）
  - 对象生命周期与垃圾回收机制
  - 内存泄漏检测与优化
- 性能调优
  - JVM参数调优
  - GC策略选择与调优
  - 内存分析工具使用
  - 性能监控与诊断
- 类加载机制
  - 类加载过程（加载、验证、准备、解析、初始化）
  - 类加载器（Bootstrap、Extension、Application）
  - 双亲委派模型
  - 自定义类加载器

### 1.5. 版本特性
- Java 8
- Java 11
- Java 17

## 2. 主流框架与技术栈

### 2.1. Spring生态
- Spring Framework
  - IoC容器原理与实现
  - AOP编程
  - 事务管理
  - 数据访问（JDBC、ORM集成）
- Spring Boot
  - 自动配置原理
  - 启动流程分析
  - 配置管理
  - Web开发
  - 数据访问
  - 安全配置
- Spring MVC
  - 请求处理流程
  - 拦截器
  - 参数绑定与校验
  - 视图渲染
- Spring Security
  - 认证授权机制
  - OAuth2.0
  - JWT
  - 权限控制
- Spring Data
  - JPA
  - Redis
  - MongoDB
  - Elasticsearch

### 2.2. 微服务相关
- 服务注册与发现
  - Eureka
  - Consul
  - Nacos
- 服务网关
  - Zuul
  - Spring Cloud Gateway
- 负载均衡
  - Ribbon
  - LoadBalancer
- 熔断降级
  - Hystrix
  - Sentinel
  - Resilience4j
- 配置中心
  - Apollo
  - Nacos Config
- 链路追踪
  - Zipkin
  - SkyWalking
  - Jaeger

### 2.3. ORM框架
- MyBatis
  - 映射配置
  - 动态SQL
  - 缓存机制
  - 插件开发
- Hibernate/JPA
  - 实体映射
  - 查询语言（HQL、JPQL）
  - 缓存策略
  - 性能优化


### 2.4. 高阶 Java 技术

- **字节码增强**：ASM、Javassist、Byte Buddy、Java Agent 技术、Instrumentation
- **响应式编程**：Reactor、Spring WebFlux、RxJava、响应式数据库访问
- **GraalVM**：AOT 编译、原生镜像、多语言支持、性能优势与局限
- **新兴框架**：Quarkus、Micronaut、Helidon，云原生 Java 框架对比

## 3. 架构设计与模式

### 3.1. 设计原则与模式
- SOLID原则
  - 单一职责原则
  - 开闭原则
  - 里氏替换原则
  - 接口隔离原则
  - 依赖倒置原则
- 经典设计模式
  - 创建型模式（工厂、抽象工厂、单例、建造者、原型）
  - 结构型模式（适配器、桥接、组合、装饰器、外观、享元、代理）
  - 行为型模式（策略、模板方法、观察者、迭代器、责任链、命令、备忘录、状态、访问者、中介者、解释器）

### 3.2. 架构模式
- 单体架构
  - 优势与劣势
  - 适用场景
- 微服务架构
  - 服务拆分原则
  - 服务通信方式
  - 服务治理
  - 容器化部署
- 分层架构
  - 表现层、业务逻辑层、数据访问层
  - 模块化设计
- 事件驱动架构
  - 事件发布/订阅模式
  - 事件溯源
  - CQRS模式

### 3.3. 架构设计方法论
- 领域驱动设计（DDD）
  - 领域建模
  - 聚合根设计
  - 领域事件
  - 限界上下文
- 企业级架构设计
  - 业务架构
  - 应用架构
  - 数据架构
  - 技术架构

### 3.4. 架构视图（4+1 视图）

- **逻辑视图**：包结构、模块职责、接口契约（OpenAPI/GraphQL）、事件契约（AsyncAPI）
- **开发视图**：工程结构（多模块 Maven/Gradle）、代码规范、构建流水线设计
- **进程视图**：进程/线程模型、线程池配置、Actor/响应式模型
- **物理视图**：机房/可用区部署、容器编排、网络拓扑、负载均衡策略
- **场景视图**：关键流程时序图（登录、下单、支付、通知等）

### 3.5. 非功能需求（NFRS）设计

- **可用性**：SLA 定义（99.99%→年度宕机 52min）、故障转移、健康检查与自愈、优雅降级
- **可扩展性**：水平/垂直扩展策略、无状态设计、数据分片、读写分离
- **可维护性**：可观测性（Log/Metric/Trace）、配置热更新、在线迁移方案
- **安全性**：纵深防御、零信任模型、数据加密（传输/存储）、权限模型
- **合规性**：GDPR/等保/PCI-DSS 对应架构约束

### 3.6. 架构选型与决策

- **技术选型方法论**：业务匹配度、团队能力、生态成熟度、可维护性、成本评估
- **架构决策记录（ADR）**：决策背景、备选方案、决策理由、后果影响
- **技术债务管理**：识别、评估、偿还计划
- **权衡思维**：架构没有最优解，只有最合适的解

### 3.7. 架构演进与重构

- **架构演进规律**：单体→分层→SOA→微服务→云原生
- **遗留系统重构**：绞杀者模式、修缮者模式、抽象分支模式
- **架构腐化治理**：腐化信号、治理策略、持续架构守护
- **中台架构**：业务中台、技术中台、数据中台设计理念

## 4. 数据存储与中间件技术栈

### 4.1. 关系型数据库
- MySQL
  - 存储引擎（InnoDB、MyISAM）
  - 索引优化
  - 事务隔离级别
  - 锁机制
  - 主从复制
  - 分库分表
  - 性能优化
  - 高可用与扩展性
- PostgreSQL
  - 特性对比
  - 高级功能
- Oracle
  - 企业级特性
  - 性能优化

### 4.2. NoSQL数据库

- MongoDB
  - 文档模型
  - 索引与查询优化
  - 分片集群
- Elasticsearch
  - 倒排索引
  - 搜索功能实现
  - 集群配置
- 时序数据库
- 图数据库


### 4.3. 消息中间件

#### 4.3.1. 核心通用能力

- **消息模型**：点对点、发布订阅
- **核心问题**：消息可靠性、顺序消息、重复消费、消息积压、消息幂等、死信队列
- **高可用**：集群架构、主从切换、数据持久化

#### 4.3.2. 主流 MQ 深度

- **Kafka**：架构设计、分区与副本、ISR 机制、零拷贝、高吞吐原理、消费者组、延迟队列、事务消息、Kafka Stream
- **RocketMQ**：架构、事务消息、延迟消息、消息轨迹、主从与 Broker 集群、金融级可靠性
- **RabbitMQ**：AMQP 协议、交换机类型、死信队列、延迟插件、消费确认机制
- **Pulsar**：分层存储、多租户、计算存储分离（对比 Kafka 优劣）
- **选型对比**：不同场景下的 MQ 选型方法论

### 4.4. 缓存中间件

- **Redis**：
  - 数据结构（String/Hash/List/Set/SortedSet/Bitmap/HyperLogLog/Geo/Stream）
  - 持久化（RDB/AOF 混合）、主从复制、哨兵、集群（Hash Slot）
  - 性能优化：Pipeline、Lua 脚本、客户端缓存（Client-side caching）、连接池
  - 淘汰策略（LRU/LFU/TTL）、缓存问题（穿透/雪崩/击穿）及解决方案（布隆过滤器、互斥锁、随机过期）
  - 分布式锁（Redlock 争议、Watchdog 续期、Lua 原子释放）
- **Caffeine**：本地缓存（W-TinyLFU 算法）、异步加载、刷新策略
- **多级缓存**：本地（Caffeine）+ 分布式（Redis）+ CDN（静态资源），缓存一致性（失效/更新/监听）

### 4.5. 定时任务调度
- Quartz
- XXL-JOB
- Elastic-Job

### 4.6. 文件存储
- 分布式文件系统（FastDFS、HDFS）
- 对象存储（MinIO、OSS）


## 5. 分布式系统与微服务体系

### 5.1. 分布式理论
- CAP定理
- BASE理论
- 分布式一致性协议（Paxos、Raft）
- 分布式事务
  - 2PC/3PC
  - TCC模式
  - Saga模式
  - 最终一致性
- 分布式锁：数据库实现、Redis 实现、ZooKeeper 实现，对比与选型、锁续期、锁释放 
- 分布式 ID：UUID、数据库自增、号段模式、雪花算法、Leaf，方案对比与选型
- 分布式会话：Session 共享、Token 机制、JWT 原理与优缺点

### 5.2. 分布式缓存
- 缓存策略
  - Cache Aside
  - Read/Write Through
  - Write Behind
- 缓存穿透、击穿、雪崩解决方案
- 多级缓存架构
- 缓存与数据库一致性

### 5.3. 分布式消息队列
- 消息中间件对比（RabbitMQ、RocketMQ、Kafka）
- 消息可靠性保证
- 消息顺序性
- 消息幂等性
- 死信队列

### 5.4. 分布式计算
- MapReduce
- Spark
- Flink
- Storm

### 5.5. 微服务架构设计

#### 5.5.1. 服务治理

- **服务拆分**：领域驱动拆分原则、按业务边界拆分、服务粒度把控、康威定律
- **注册中心**：Eureka、Nacos、Consul、ZooKeeper，原理对比与选型
- **配置中心**：Apollo、Nacos、Spring Cloud Config，配置热更新、环境隔离、权限管控
- **服务调用**：RPC 框架原理（Dubbo、gRPC）、HTTP 调用（OpenFeign、RestTemplate）、序列化协议对比

#### 5.5.2. API 网关

- **网关核心能力**：路由转发、负载均衡、限流熔断、鉴权认证、日志监控、灰度发布
- **主流网关**：Spring Cloud Gateway、Zuul、Kong、APISIX，原理对比与选型
- **网关高阶**：网关集群、动态路由、插件化开发、WAF 集成

#### 5.5.3. 服务容错与流量治理

- **容错模式**：熔断、降级、限流、隔离、重试、超时控制
- **主流组件**：Hystrix、Sentinel、Resilience4j，原理对比
- **流量治理**：灰度发布、金丝雀发布、蓝绿部署、流量染色、全链路灰度


### 5.6. 高可用架构设计

#### 5.6.1. 高可用基础模式

- **冗余设计**：主备、主从、多副本
- **故障转移**：心跳检测、自动切换、脑裂问题
- **隔离模式**：线程池隔离、进程隔离、机房隔离、读写隔离
- **降级熔断**：服务降级、功能降级、熔断机制

#### 5.6.2. 流量控制

- **限流算法**：计数器、滑动窗口、漏桶、令牌桶
- **限流层级**：网关层限流、服务层限流、接口层限流
- **削峰填谷**：消息队列、流量排队、预约机制

#### 5.6.3. 容灾与多活

- **灾备等级**：RTO、RPO 指标
- **同城双活、异地多活架构设计**
- **数据同步方案、流量调度、故障切换**
- **容灾演练与预案**

### 5.7. 高性能架构优化

#### 5.7.1. 性能优化方法论

- **性能指标**：QPS、TPS、响应时间、并发数、吞吐量
- **性能瓶颈定位**：自上而下排查（应用→数据库→中间件→系统→网络）
- **Amdahl 定律、性能优化二八原则**

#### 5.7.2. 全链路性能优化

- **前端层**：CDN、静态资源优化、浏览器缓存
- **接入层**：Nginx 反向代理、负载均衡、动静分离、缓存
- **应用层**：代码优化、缓存使用、异步化、池化技术、对象复用
- **数据层**：数据库优化、索引优化、分库分表、读写分离
- **系统层**：CPU、内存、磁盘 IO、网络优化
- **JVM 优化**：内存调优、GC 调优、JIT 优化

#### 5.7.3. 压测与容量规划

- **全链路压测**：压测方案设计、压测环境、数据构造、压测执行
- **压测报告**：瓶颈分析、优化建议
- **容量规划**：水位评估、扩容策略、成本预估

### 5.8. 故障治理与应急响应

- **故障分级与应急预案**
- **线上故障排查流程**：止损→定位→修复→复盘
- **根因分析 RCA、故障复盘机制**
- **技术债务治理、架构腐化防控**

## 6. 云原生 & 容器化 & 编排

### 6.1. 容器化技术
- Docker
  - 镜像构建
  - 容器编排
  - 网络配置
  - 存储管理
- Kubernetes
  - Pod、Service、Deployment
  - 滚动更新
  - 服务发现
  - 水平伸缩

### 6.2. Service Mesh

- **Istio**：数据面（Envoy）、控制面（Pilot/Mixer/Citadel）、流量管理（VirtualService/DestinationRule）、mTLS、金丝雀发布、故障注入
- **对比 Linkerd / Consul Connect**，Sidecar 性能开销评估

### 6.3. Serverless

- **函数计算（FaaS）**：AWS Lambda / 阿里云 FC / 腾讯 SCF，冷启动优化，事件源集成
- **Knative**：基于 K8S 的 Serverless 平台，自动缩放（KPA/HPA）

## 7. DevOps & 持续交付

### 7.1. CI/CD

- **CI 工具**：Jenkins（Pipeline as Code）、GitLab CI、GitHub Actions、Azure DevOps
- **流水线设计**：多阶段（构建→单元测试→集成测试→安全扫描→镜像构建→部署→验收）
- **质量门禁**：SonarQube（质量阈）、测试覆盖率阈值、漏洞数限制
- **制品管理**：Maven 私有库（Nexus/Artifactory）、容器镜像仓库（Harbor/ACR）

### 7.2. 基础设施即代码（IaC）

- **Terraform**（多云编排）、Pulumi（用编程语言定义基础设施）
- **配置管理**：Ansible（无代理）、Chef/Puppet（但已渐少）
- **环境一致性**：容器化 + K8S YAML/Helm 模板

### 7.3. 可观测性（Observability）

- **Metrics**：Prometheus（数据模型、PromQL）、Micrometer（Java 埋点）、业务指标（Counter/Gauge/Histogram/Summary）
- **Logging**：ELK（Filebeat→Logstash→ES→Kibana）、Loki（标签索引）、结构化日志（JSON）、日志轮转/保留策略
- **Tracing**：Jaeger / Zipkin，采样策略（概率/速率/尾部采样），与 W3C TraceContext 集成
- **告警**：Alertmanager（分组/抑制/静默），告警分级（P0/P1/P2），值班 on-call 流程

### 7.4. 混沌工程

- **故障注入**：Chaos Mesh / Gremlin / Litmus（模拟网络延迟、Pod 删除、节点宕机）
- **稳态假设、最小爆炸半径、韧性测试**（GameDay）


## 8. 安全架构体系 


### 8.1. 认证与授权

- **认证协议**：OAuth2（授权码/隐式/密码/客户端凭证）、OIDC（ID Token）、SAML、CAS
- **授权模型**：RBAC（角色）、ABAC（属性）、ReBAC（关系）；Spring Security / Shiro
- **JWT**：签名（HS256/RS256/ES256）、有效期、刷新令牌、黑名单（Redis）
- **SSO**：统一登录（CAS/OIDC）、多因素认证（MFA）

### 8.2. 网络安全

- **TLS/SSL 配置**（HTTPS）、证书管理（Let's Encrypt/内部 CA）、双向认证（mTLS）
- **防火墙（WAF）**、DDoS 防护（流量清洗）、IP 黑白名单
- **内网隔离（VPC）**、跳板机/堡垒机、零信任网络（BeyondCorp）

### 8.3. 应用安全

- **OWASP Top 10**：注入（SQL/NoSQL）、XSS、CSRF、SSRF、文件上传漏洞、反序列化漏洞
- **输入校验**（白名单/正则）、输出编码、参数化查询
- **敏感数据加密存储**（AES-256-GCM）、脱敏显示（手机号/身份证掩码）
- **日志脱敏、审计日志**（操作记录不可篡改）

### 8.4. 供应链安全

- **依赖漏洞扫描**（OWASP Dependency Check / Snyk / Trivy）
- **软件物料清单（SBOM）生成**；组件版本策略（禁止 SNAPSHOT 进生产）
- **容器镜像安全扫描 + 签名验证**（Cosign）


## 9. 软技能与项目管理

### 9.1. 软技能

- **沟通能力**：与 CTO/业务方沟通（非技术语言），技术方案宣讲，冲突调解
- **文档能力**：架构方案、技术白皮书、运维手册、API 文档（Swagger/AsciiDoc）
- **商业敏感度**：理解业务痛点，技术投资回报分析（ROI），成本优化（FinOps）
- **学习能力**：阅读源码（Spring、Netty、Kafka 等），跟进 JCP 规范（Jakarta EE），参与开源社区
- **危机处理**：线上故障应急指挥（Incident Commander），Root Cause Analysis（5-Why），事故报告与改进

### 9.2. 敏捷开发
- Scrum
- Kanban
- DevOps文化

### 9.3. 团队协作
- 技术分享
- 代码评审
- 知识传承

### 9.4. 技术领导力
- 技术决策
- 架构演进
- 团队建设
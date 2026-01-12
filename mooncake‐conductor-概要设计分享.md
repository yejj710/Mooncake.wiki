# 背景
* mooncake-master管理L3的kv-cache，庞大的池化空间如果在router调度时做好cache aware感知，可以有效提升prefix-cache 命中率，提升推理速度
* vllm提供了一套基于zmq的kv event发布方案，可以用于接入conductor实现L1/L2的cache管理
* mooncake 论文中提出了已kv-cache为中心的调度思想，并命名为conductor，@Asher-XunZhang 提了相关的RFC https://github.com/kvcache-ai/Mooncake/issues/977
* 经过多轮的社区交流，认为可以围绕mooncake做一些cache aware的调度感知工作

# 概览
<img width="1748" height="950" alt="image" src="https://github.com/user-attachments/assets/71fd2177-c46b-49cd-ad37-7823a187d1da" />

一句话总结： 
conductor = kv-cache indexer + zmq subscriber

AIGW/其他router、gateway 可以选择集成conductor完成kv-cache感知的请求调度。

# 组件介绍
## mooncake-conductor
https://github.com/kvcache-ai/Mooncake/pull/1248

conductor使用golang实现，专注于收集和消费kv-event + 全局cache感知，管理mooncake L3+引擎侧的L1/L2 cache信息, 支持kv cache的全生命周期管理（create、delete、move、copy etc..）,并对外提供token序列的命中率查询服务。

### indexer
* 为不同模型+LoRA适配器组合维护独立的kv cache索引
* 记录每个前缀块缓存在哪个推理引擎上 （当前仅通过IP区分）
* 构建publisher hash <--> conductor hash映射，消费kv event时会重新计算block hash; hash算法采用xxhash 64bit版本
* 支持缓存命中率评估（resetful api）：根据request的 `token 序列`和`候选节点`，计算每个节点的最长前缀匹配率
* 当前并未区分分层的kv cache, 每个create kv事件都处理成数据副本的扩展
* 使用链式hash的方式维护prefix信息，首个parent_hash通过seed初始化

### zmq subscriber
* 序列化协议采用msgpack，与vllm、mooncake publisher做好兼容，mooncake和推理引擎的block hash均处理成uint64格式
* 根据配置自动订阅所有publisher节点
* 通过解析topic信息区分不同类型的event

## zmq publiser（vllM、mooncake）
### 推理引擎
vllm提供了一套基于zmq的kv-event发布机制，可以直接使用。

### mooncake publisher
https://github.com/kvcache-ai/Mooncake/pull/1251
* 在mooncake_master上实现基于zmq的publisher, 由于mooncake上当前感知信息比较少（只有string类型的mooncake key），实现上做了额外的适配
* mooncake已有的PUT接口众多，如何进行优雅的适配较复杂

# 代码设计
```mermaid
classDiagram
    class EventManager {
        -indexer: PrefixCacheTable
        -services: ServiceConfigArray
        -subscribers: SyncMap
        -ctx: Context
        -cancel: CancelFunc
        +Start() error
        +Stop()
        +StartHTTPServer() error
        -subscribeToService(ServiceConfig) error
    }

    class KVEventHandler {
        -manager: EventManager
        -svcName: string
        -modelName: string
        -loraID: long
        +HandleEvent(KVEvent) error
        -handleBlockStored(Context, BlockStoredEvent) error
        -handleBlockRemoved(Context, BlockRemovedEvent) error
    }

    class ZMQClient {
        -config: ZMQClientConfig
        -subSocket: ZMQSocket
        -replaySocket: ZMQSocket
        -eventHandler: EventHandler
        -connected: boolean
        +Start() error
        +Stop()
        +Connect() error
        -loop()
        -consume() error
    }

    class PrefixCacheTable {
        -contextMap: SyncMap
        -seed: ulong
        -blockSize: int
        +CacheHitCompute(string, long, IntArray, StringSet) StringIntMap
        +ProcessStoreEvent(StoredEvent) error
        +ProcessRemoveEvent(RemovedEvent) error
        +ComputePrefixHash(IntArray) UInt64Array
    }

    class ServiceConfig {
        +Name: string
        +IP: string
        +Port: int
        +Type: string
        +ModelName: string
        +LoraID: long
    }

    EventManager "1" --> "1..*" ZMQClient : manages
    EventManager "1" --> "1" PrefixCacheTable : uses
    ZMQClient "1" --> "1" KVEventHandler : notifies
    KVEventHandler "1" --> "1" EventManager : updates
    KVEventHandler --> StoredEvent : processes
    KVEventHandler --> RemovedEvent : processes
    PrefixCacheTable --> ModelContext : indexes by
```

流程图
```mermaid
flowchart TD
    A[程序启动] --> B[解析配置文件]
    B --> C[创建EventManager]
    C --> D[启动HTTP服务器]
    D --> E[为每个服务创建ZMQClient]
    E --> F[连接ZMQ服务]
    F --> G[订阅事件]
    
    G --> H{事件循环}
    H --> I[接收ZMQ消息]
    I --> J[解码消息为KVEvent]
    J --> K[KVEventHandler处理事件]
    
    K --> L{事件类型}
    L -->|BlockStored| M[更新前缀索引]
    L -->|BlockRemoved| N[移除前缀索引]
    
    M --> O[更新PrefixCacheTable]
    N --> O
    O --> H
    
    P[HTTP请求] --> Q[查询缓存命中]
    Q --> R[PrefixCacheTable计算命中率]
    R --> S[返回结果]
```
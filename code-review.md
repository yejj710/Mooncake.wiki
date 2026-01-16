https://docs.google.com/document/d/1e-Jeasczu_W1ySEO0UVS_9f4Y_8BhrUJ1sfigakaoSA/edit?usp=sharing

# 背景
* vllm官方适配的kv-event发布:
https://github.com/vllm-project/vllm/pull/16750

社区内也讨论了关于kv event api标准
https://github.com/vllm-project/vllm/issues/20492

* sglang社区紧随其后:
https://github.com/sgl-project/sglang/pull/6098

* dynamo中使用zmq订阅引擎发布的kv event，并发布到NATS中用于实现cache aware的请求调度:
https://github.com/ai-dynamo/dynamo/pull/1181

* llm-d也基于kv-event实现了indexer
  - 使用/score作为命中率查询的endpoint

https://github.com/llm-d/llm-d-kv-cache/issues/36
https://github.com/llm-d/llm-d-kv-cache/pull/40
https://github.com/llm-d/llm-d-kv-cache/pull/41
https://github.com/llm-d/llm-d-kv-cache/pull/44

* LMcache 支持了 kv event发布:
https://github.com/LMCache/LMCache/pull/1959 ,
https://github.com/vllm-project/vllm/pull/28309

lmcache使用vllm的take_events api完成kv-event发布，在put之前收集store_event信息，并利用vllm的take_events api发布

# 整体架构
- kv indexer: golang实现，管理global kvcache: mooncake store + VRAM/HBM cache https://github.com/kvcache-ai/Mooncake/pull/1248
- mooncake subscriber: golang实现，协议使用msgpack+zmq  https://github.com/kvcache-ai/Mooncake/pull/1248
- mooncake publisher: c++实现，协议使用msgpack+zmq(兼容vllm/sglang)   发布mooncake store的kv-event   https://github.com/kvcache-ai/Mooncake/pull/1251 

# 为啥要重新计算indexer hash
* vllm的block hash算法选择多样，用户可能在不同场景下选择不同的hash算法，如果不重新计算indexer hash，需要在conductor上适配大量的hash算法，成本高

* 首个root_parent hash会影响后续所有hash值，如果不重算需要保证引擎和conductor使用相同的root_hash初始化

* 多实例vllm 起始root_parent可能是随机生成的（未设置PYTHONHASHSEED），无法区分相同kv cache对应不同block hash场景

# 交互示例
以vllm上为例，假设token_ids: [1,2,3,4,5], block_size 为2，root_parent_hash(假设就是4bit hash)为0001
## vllm block_hash计算
两个block，[1,2], [3,4]

block1_hash = H(root_parent_hash, [1,2]) = 1001

block2_hash = H(block1_hash, [3,4]) = 1002

## store-event
```py
block_hashes: [1001, 1002]
parent_block_hash: [0001]
token_ids: [1,2,3,4]
block_size: 2
lora_id: -1
```
 
## conductor初始化 + 消费store-event
### 初始化
hash算法: xxhash, 简写XH
root_hash: 根据seed 随机初始化（xxxx）
### 


### indexer 查询
proxy通过http 访问indexer,
输入：{候选节点：[1.1.1.1, 1.1.1.2...], token_id, model_context}
输出：{node_ip: score}
计算过程：
- 
- 

# roadmap
Mooncake Conductor简称为MC
- mooncake publisher适配推理引擎 （下周提issue交流方案）
- MC metrics 
- MC main 集成到Mooncake master, 可通过mooncake master统一拉起 （1月底）
- mooncake conductor 支持tired-storage manager （2月）
- mooncake publisher RAS （）
- indexer RAS  （）


# 背景
* mooncake-master管理L3的kv-cache，庞大的池化空间如果在router调度时做好cache aware感知，可以有效提升prefix-cache 命中率，提升推理速度
* vllm提供了一套基于zmq的kv event发布方案，

# 概览
<img width="1748" height="950" alt="image" src="https://github.com/user-attachments/assets/71fd2177-c46b-49cd-ad37-7823a187d1da" />

# 组件介绍
## mooncake-conductor
https://github.com/kvcache-ai/Mooncake/pull/1248
conductor是一个全局kv-cache感知组件，管理mooncake池子中所有kv-cache+引擎侧的L1/L2 cache信息。
* 使用golang实现，专注于收集kv-event + 全局cache感知，对外暴露resful-api 用于查询token_ids在每个节点的cache命中率
* 

## zmq publiser
### 推理引擎
vllm官方提供了一套基于zmq的kv-event发布机制，可以直接使用。

### mooncake publisher
https://github.com/kvcache-ai/Mooncake/pull/1251
在mooncake_master上实现兼容vllm kvevent的publisher

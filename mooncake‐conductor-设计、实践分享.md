# 背景
* mooncake-master管理L3的kv-cache，庞大的池化空间如果在router调度时做好cache aware感知，可以有效提升prefix-cache 命中率，提升推理速度
* vllm提供了一套基于zmq的kv event发布方案，可以用于接入conductor实现L1/L2的cache管理

# 概览
<img width="1748" height="950" alt="image" src="https://github.com/user-attachments/assets/71fd2177-c46b-49cd-ad37-7823a187d1da" />

# 组件介绍
## mooncake-conductor
https://github.com/kvcache-ai/Mooncake/pull/1248
### event manager

### event handler

### indexer

### zmq subscriber


conductor是一个全局kv-cache感知组件，管理mooncake池子中所有kv-cache+引擎侧的L1/L2 cache信息。
* 使用golang实现，专注于收集kv-event + 全局cache感知，对外暴露resful-api 用于查询token_ids在每个节点的cache命中率
* 为不同模型+LoRA适配器组合维护独立的kv cache索引
* 记录每个前缀块缓存在哪个推理引擎上 （当前仅通过IP区分）
* 支持缓存命中率评估（resetful api）：根据request的 token 序列，计算哪个节点具备最长前缀匹配
* 维护
* 
* 

## zmq publiser
### 推理引擎
vllm提供了一套基于zmq的kv-event发布机制，可以直接使用。

### mooncake publisher
https://github.com/kvcache-ai/Mooncake/pull/1251
在mooncake_master上实现基于zmq的publisher, 由于mooncake上感知的信息比较少（只有string类型的mooncake key），做了额外的适配



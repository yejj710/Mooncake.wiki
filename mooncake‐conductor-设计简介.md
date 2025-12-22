# 背景
* mooncake-master管理L3的kv-cache，庞大的池化空间如果在router调度时做好cache aware感知，可以有效提升prefix-cache 命中率
* 

# 概览

# 组件介绍
## conductor
mooncake提供的一个全局kv-cache感知组件，管理mooncake池子中所有kv-cache索引信息+引擎侧的L1/L2 cache信息
## 

## zmq publiser
### 推理引擎
vllm官方提供了一套基于zmq的kv-event发布机制，可以
# 背景
* vllm官方适配的kv-event发布:

https://github.com/vllm-project/vllm/pull/16750

* sglang社区紧随其后:

https://github.com/sgl-project/sglang/pull/6098

* dynamo中使用引擎上报的event作cache aware的请求调度:


* llm-d也基于kv-event实现了indexer
  - 使用/score作为命中率查询的endpoint

https://github.com/llm-d/llm-d-kv-cache/issues/36
https://github.com/llm-d/llm-d-kv-cache/pull/40
https://github.com/llm-d/llm-d-kv-cache/pull/41
https://github.com/llm-d/llm-d-kv-cache/pull/44

* LMcache 支持发布 store kv event:
https://github.com/LMCache/LMCache/pull/1959 ,
https://github.com/vllm-project/vllm/pull/28309

lmcache统一使用vllm的take_events api完成kv-event采集，event内的数据通过 lmcache `store` api传递。


# mooncake上如何实现KV indexer

当前vllm和sglang均已支持发布kv-event用于外部组件实现kv-cache感知调度的能力。 mooncake作为sglang hicache的storage-backend，同时通过kv-connect接入了vllm。
使用mooncake-store存储prefix-cache是业界的共识，但是有一个问题有待思考？如何让router感知到mooncake-store中存储的kv-cache用于请求调度是一个需要考虑的问题。
（例如热点迁移、数据驱逐等）

一种比较自然的想法便是在mooncake上实现kv publisher,用于发布kv的状态。
下面讨论一下如何通过

## take_event是否可行？
如果将mooncake-store做为一个backend，可以在上层实现细致的api屏蔽掉store过程，但是例如kv 驱逐、移动等行为无法被router感知到
## 独立发布kv事件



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


# mooncake 如何发布
当前vllm和sglang均已支持发布kv-event用于外部组件实现kv-cache感知调度的能力。 mooncake作为sglang hicache的backend，并在vllm上作为官方提供的kv-connector使用，
## take_event是否可行？

## 独立发布kv事件


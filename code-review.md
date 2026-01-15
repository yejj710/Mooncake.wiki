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

* LMcache 支持发布 store kv event:
https://github.com/LMCache/LMCache/pull/1959 ,
https://github.com/vllm-project/vllm/pull/28309

lmcache使用vllm的take_events api完成kv-event发布，event内的数据通过 lmcache `store` api传递

# 示例




# 背景
* vllm官方适配的kv-event发布:

https://github.com/vllm-project/vllm/pull/16750

* sglang社区紧随其后发布:

https://github.com/sgl-project/sglang/pull/6098

* dynamo中使用引擎上报的event作cache aware的请求调度:


* LMcache 支持发布 store kv event:
https://github.com/LMCache/LMCache/pull/1959 ,
https://github.com/vllm-project/vllm/pull/28309

lmcache统一使用vllm的take_events api完成kv-event采集，event内的数据通过 lmcache store api传递。

# mooncake 如何发布kv-event
## take_event是否可行？
## 独立发布kv事件


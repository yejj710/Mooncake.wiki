
**环境变量说明：**
| 变量名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| `ENABLE_CPU_EVICTION` | bool | false | 是否开启驱逐 |
| `MAX_CPU_KEY_NUM` | int | 30000 | 最大 key 数量 |
| `CPU_KEY_EVICTION_RATIO` | float | 0.2 | 驱逐比例 |


# 1、前置使用条件
正确拉起Mooncake master，开启kv-connector的事件上报;
vllm 服务化正常拉起；
拉起mooncake dev/kv-indexer分支代码，commit id：c837624931ec1012c82b874816110eb3fb3af98a

# 2、拉起conductor
根据实际情况配置环境变量
```sh
export ENABLE_CPU_EVICTION=true
export MAX_CPU_KEY_NUM=10
export CPU_KEY_EVICTION_RATIO=0.2
```

# 3、发送请求，观察是否触发驱逐
<img width="1009" height="72" alt="image" src="https://github.com/user-attachments/assets/8629aea3-c080-4744-b002-a4e692c06495" />

<img width="1162" height="522" alt="image" src="https://github.com/user-attachments/assets/9b9bae66-f81a-43e5-9a44-f3b9961383dd" />

# 关键注意点
驱逐行为只对cpu medium生效（mooncake-store）
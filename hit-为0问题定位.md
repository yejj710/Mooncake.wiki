问题复现：
原因在于老版本代码并未支持remove-event的数据解析。 vllm数据发送时将所有event统一组装成batch，并序列化为二进制数据。由于当前conductor并未支持这种数据类型，导致整个batch数据被丢弃，所以新的store-event未被正常处理，后续请求的命中率都为0。

1、修改vllm的block—pool大小，方便触发kv-cache删除
<img width="893" height="505" alt="image" src="https://github.com/user-attachments/assets/677ec47f-fed2-4fc8-9e97-67862624374b" />

2、拉起服务化，并发送请求，直到触发remove-event

3、查看conductor日志，确认数据解包问题

4、发送新请求，然后使用对应的token_id查询命中率情况




# 1. 启动mooncake_master
` mooncake_master -rpc_port 50081`
<img width="972" height="287" alt="image" src="https://github.com/user-attachments/assets/5359a90a-2439-495a-9254-25e3d8d06fb4" />

# 2. 拉起1个vllm实例节点，开启 kv-connector + kv-event
贴一个服务化脚本示例：
```sh
export ASCEND_RT_VISIBLE_DEVICES=14
export VLLM_USE_V1=1
export MOONCAKE_CONFIG_PATH="/home/yejiajun/project/conductor_test/mooncake_config.json"
export ASCEND_BUFFER_POOL=4:8  # 配置中转传输Buffer
export PYTHONHASHSEED=1234
export VLLM_LOGGING_LEVEL="debug"

vllm serve /home/weights/Qwen2.5-7B \
    --enforce-eager \
    --max-model-len 10000 \
    --port 8100 \
    --block-size 128 \
    --gpu-memory-utilization 0.8 \
    --served-model-name "qwen2.5_7B" \
    --trust-remote-code \
    --kv-transfer-config \
        '{
        "kv_connector": "MultiConnector",
        "kv_role": "kv_producer",
        "kv_connector_extra_config": {
            "use_layerwise": false,
            "connectors": [
              {
                "kv_connector": "MooncakeLayerwiseConnector",
                "kv_role": "kv_producer",
                "kv_port": "20001",
                "kv_connector_extra_config": {
                    "send_type": "PUT"
                }
              },
              {
                "kv_connector": "AscendStoreConnector",
                "kv_role": "kv_producer",
                "kv_connector_extra_config": {
                    "lookup_rpc_port": "0",
                    "backend": "mooncake"
                }
              }
            ]
        }
        }' \
    --kv-events-config \
    '{
        "publisher": "zmq",
        "enable_kv_cache_events": true,
        "endpoint": "tcp://*:5557",
        "topic": "kv-events",
        "replay_endpoint": "tcp://*:5558"
    }' > p.log
```
<img width="1210" height="146" alt="image" src="https://github.com/user-attachments/assets/2a7dba67-e1ef-49d7-926e-d3028cc2218b" />


# 3. 编译并执行mooncake_conductor
export CONDUCTOR_LOG_LEVEL=DEBUG
mooncake_conductor
<img width="1223" height="193" alt="image" src="https://github.com/user-attachments/assets/a08ef2ad-e4ef-49aa-a043-f28a88013abf" />


# 4. 注册节点
```sh
# 注册p1实例
curl -X POST http://localhost:13333/register \
    -H "Content-Type: application/json" \
    -d '{
    "endpoint":"tcp://127.0.0.1:5557","replay_endpoint":"tcp://127.0.0.1:5558","type":"VLLM","modelname":"qwen2.5_7B","lora name":"","tenant id":"","instance id":"vllm-prefill-node1","block_size": 128,"dp rank": 0,"additionalsalt":""
    }'

# 注册p2实例
curl -X POST http://localhost:13333/register \
    -H "Content-Type: application/json" \
    -d '{
    "endpoint":"tcp://127.0.0.1:5547","replay_endpoint":"tcp://127.0.0.1:5548","type":"VLLM","modelname":"qwen2.5_7B","lora name":"","tenant id":"","instance id":"vllm-prefill-node2","block_size": 128,"dp rank": 0,"additionalsalt":""
    }'
```
查看conductor日志，出现提示Successfully subscribed to service 就是正常了

# 5. 持续发送前缀不同的请求，直到触发remove—event
curl脚本示例，注意修改endpoint和prompt内容
```sh
curl -X POST http://localhost:8100/v1/completions \
    -H "Content-Type: application/json" \
    -d '{
    "prompt": "tree 8AXZZzcK2c2sHfDMIMuzxbhTpeTpaMnZbom hello pJ2sNCuKscUAaT9M6fHJTntTGL5ezP2 4wAIcqZ1awBToir0yAmY72qeqxUB9dnP0ONceGj9lIoQTtjvm1wFTsFyDoQ8isdBA69dQbWWtNq3gOmdGoEswvfUz6jMkotPWiEWKX0rMcC31KCDQdJOX7ceyLEduFfjsl5YhWkk2hZtaHt5aFyeZr6yeozPmRAqWs1jQy1Qw1WOI3vSUkqviXUIhnqLs4loasU4N2RNeqb4jmBr1DC7zoXuDjQ2yT6X5vnZvHfHRmoAdHgPEBwJ5kexVxJDevhZopaH6YM1o2XdJmi4Es7RR0 4EH2acvWDNnvcdlfCytvBHaCw3YuJpu2Up64jdiOdenSi YGckVWy",
    "max_tokens": 1,
    "temperature": 0,
    "stream": true
    }'
```

查看conductor日志：
<img width="1091" height="366" alt="image" src="https://github.com/user-attachments/assets/07424523-d33e-4192-80b7-aecbbacba5d0" />
已缓存的kv-cache已经被

# 6. 使用对应输入tokens 去查询hit情况
从conductor日志中，可以获取到缓存的token id列表，将其作为query的输入进行查询，贴一个示例查询脚本：
```sh
curl -X POST http://localhost:13333/query \
    -H "Content-Type: application/json" \
    -d '{
        "model":"qwen2.5_7B",
        "block_size": 128,
        "token_ids": [13, 220, 23, 2954, 33536, 34968, 42, 17, 66, 17, 82, 39, 69, 8395, 1791, 5197, 7929, 71, 51, 375, 51, 6595, 44, 77, 57, 65, 316, 23811, 281, 41, 17, 82, 9949, 84, 42, 2388, 17782, 64, 51, 24, 44, 21, 69, 39, 81181, 406, 51, 3825, 20, 10125, 47, 17, 220, 19, 86, 15469, 95418, 57, 16, 672, 33, 1249, 404, 15, 88, 6091, 56, 22, 17, 80, 11006, 87, 4493, 24, 17395, 47, 15, 711, 346, 38, 73, 24, 75, 42799, 43678, 83, 73, 7338, 16, 86, 3994, 82, 37, 88, 5404, 48, 23, 20640, 7064, 21, 24, 67, 48, 65, 18985, 83, 45, 80, 18, 70, 46, 2277, 10850, 36, 2280, 45241, 52, 89, 21, 73, 44, 74, 354, 47, 58028, 37779, 42, 55, 15, 81]
    }'
```

## 使用p1的输入token查询
<img width="957" height="64" alt="image" src="https://github.com/user-attachments/assets/854a163f-95e8-460a-94a3-4f067b7a42b7" />

## 使用不相关的token查询

<img width="964" height="56" alt="image" src="https://github.com/user-attachments/assets/e3ac28d7-bac7-4555-a341-4778e048922f" />


https://docs.google.com/document/d/1Ab6TMW1E2CdHJJyCrpJnLhgmE2b_6leH5MVP9k72sjw/edit?tab=t.0
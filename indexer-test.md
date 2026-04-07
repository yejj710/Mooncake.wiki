# 1. 启动mooncake_master
<img width="1433" height="264" alt="image" src="https://github.com/user-attachments/assets/cc6a5554-8f82-41c6-9afb-80d4681ee9b8" />

# 2. 拉起prefill节点，开启 kv-connector + kv-event
```sh
export ASCEND_RT_VISIBLE_DEVICES=9
export VLLM_USE_V1=1
export MOONCAKE_CONFIG_PATH="/home/yejiajun/project/conductor_test/mooncake_config.json"
export ASCEND_BUFFER_POOL=4:8  # 配置中转传输Buffer
# prefix-cache vllm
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
        "kv_connector_extra_config":{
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
          ],
            "backend": "mooncake",
            "lookup_rpc_port":"0"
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
curl -X POST http://localhost:13333/register \
    -H "Content-Type: application/json" \
    -d '{
    "endpoint":"tcp://127.0.0.1:5557","replay_endpoint":"tcp://127.0.0.1:5558","type":"VLLM","modelname":"qwen2.5_7B","lora name":"","tenant id":"","instance id":"vllm-prefill-node1","block_size": 128,"dp rank": 0,"additionalsalt":""
    }'
```

查看conductor日志，出现提示Successfully subscribed to service 就是正常了

# 5. 发送请求
<img width="810" height="241" alt="image" src="https://github.com/user-attachments/assets/950b8bed-69c6-49b7-a269-2ec97a302d14" />
查看conductor日志：
<img width="1179" height="723" alt="image" src="https://github.com/user-attachments/assets/1c2f3e19-d133-4f1c-9b21-0ceb082e6043" />
prefix-cache和kv-connector的数据均被mooncake_conductor所注册

查看vllm日志，可以看到vllm-connector已经将kv-event正常收集
<img width="1111" height="261" alt="image" src="https://github.com/user-attachments/assets/5cd62b03-d0eb-4451-95eb-4ff2b9f40c25" />

# 6. 使用这条请求的输入tokens 去查询hit情况
结果完全符合预期
<img width="1434" height="101" alt="image" src="https://github.com/user-attachments/assets/ec525d9c-4b93-4ae8-890c-4fb72ef2c078" />


https://docs.google.com/document/d/1Ab6TMW1E2CdHJJyCrpJnLhgmE2b_6leH5MVP9k72sjw/edit?tab=t.0
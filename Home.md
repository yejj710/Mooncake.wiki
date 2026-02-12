```json
// 提供给外部组件将推理引擎的kv-event publisher信息注册给mooncake kv-indexer

/register   POST
{
    "ip": "127.0.0.1",
    "port": 5557,
    "replay_port": 5558,   // optional
    "type": "vLLM/Mooncake/SGLang",
    "modelname": "qwen2.5",
    "lora_name": None,  // (optinoal)
    "tenant_id": None,  // (optional)
}

// 提供给外部组件将推理引擎的服务注销信息注册给mooncake kv-indexer

/unregister  POST
{
    "type": "vLLM/Mooncake/SGLang",
    "modelname": "qwen2.5",
    "lora_name": "sql-adapter"
    "ip": 1.1.1.1,
    "port": 5000,
}
```

# query
```sh
curl -X POST http://127.0.0.1:13333/query -H "Content-Type:application/json" -d '{"model":"qwen2.5_7b", "block_size":123, "lora_name": "", "instance_id":"vllm-prefill-2", "token_ids":[1,2,3,4,4,5,5]}'
```

# register
```sh
curl -X POST http://localhost:13333/register \
  -H "Content-Type: application/json" \
  -d '{
    "endpoint": "tcp://127.0.0.1:5557",
    "replay_endpoint": "tcp://127.0.0.1:5558",
    "type": "vLLM",
    "modelname": "qwen2.5",
    "lora_name": "xx-adapter",
    "tenant_id": "default",
    "instance_id": "vllm-prefill-node1",
    "block_size": 128,
    "dp_rank": 0,
    "additionalsalt": ""
  }'
```

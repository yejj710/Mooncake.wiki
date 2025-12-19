
main.go
```
//go:build zmq

package main

import (
	"encoding/json"
	"log/slog"
	"os"
	"errors"
	"os/signal"
	"syscall"

	"conductor/common"
	"conductor/kvevent"
)

var (
	// TODO 修改默认路径
	conductorConfigPath = common.LoadEnv("CONDUCTOR_CONFIG_PATH", "/home/w00601343/conductor_test/Mooncake/mooncake-conductor/example/conductor_config.json")
	httpServerPort = 13333
)

type configStruct struct {
	KVEventInstance map[string]serviceRaw `json:"kvevent_instance"`
	HTTPPort  int                   `json:"http_server_port"`
}

type serviceRaw struct {
	IP       string `json:"ip"`
	Port     int    `json:"port"`
	TypeStr  string `json:"type"`
	ModelName string `json:"modelname"`
	LoraID   int64    `json:"lora_id"`
}

func mapServiceType(s string) (string, bool) {
	switch s {
	case "vLLM":
		return common.ServiceTypeVLLM, true
	case "Mooncake":
		return common.ServiceTypeMooncake, true
	default:
		return "None", false
	}
}


func parseConfig() []common.ServiceConfig {
	if _, err := os.Stat(conductorConfigPath); errors.Is(err, os.ErrNotExist) {
		slog.Error("Config file does not exist at %s, exiting.", conductorConfigPath)
	} else if err != nil {
		slog.Error("Error accessing config file at %s: %v", conductorConfigPath, err)
	}

	data, err := os.ReadFile(conductorConfigPath)
	if err != nil {
		slog.Error("Failed to read config file at %s: %v", conductorConfigPath, err)
	}

	var cfg configStruct
	if err := json.Unmarshal(data, &cfg); err != nil {
		slog.Error("Failed to parse JSON config: %v", err)
	}
	httpServerPort = cfg.HTTPPort

	services := make([]common.ServiceConfig, 0, len(cfg.KVEventInstance))

	for name, raw := range cfg.KVEventInstance {
		typ, ok := mapServiceType(raw.TypeStr)
		if !ok {
			slog.Error("Unknown service type: %s", raw.TypeStr)
		}
		services = append(services, common.ServiceConfig{
			Name:      name,
			IP:        raw.IP,
			Port:      raw.Port,
			Type:      typ,
			ModelName: raw.ModelName,
			LoraID:    raw.LoraID,
		})
	}

	return services
}

func main() {
	// TODO config log level
	logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo,
	}))
	slog.SetDefault(logger)

	slog.Info("Starting Conductor KV Event Manager...")

	// services := []common.ServiceConfig{
	// 	{
	// 		Name:      "vllm-local",
	// 		IP:        "127.0.0.1", // Assuming vLLM is running locally
	// 		Port:      5557,        // Default vLLM ZMQ port
	// 		Type:      common.ServiceTypeVLLM,
	// 		ModelName: "qwen2.5-7b",
	// 		LoraID:    -1,
	// 	},
	// 	{
	// 		Name:      "mooncake",
	// 		IP:        "127.0.0.1",   // Mooncake_master IP
	// 		Port:      19997,        // Defult mooncake ZMQ port
	// 		Type:      common.ServiceTypeMooncake,
	// 		ModelName: "qwen2.5-7b",
	// 		LoraID:    -1,
	// 	},
	// }

	services := parseConfig()

	manager := kvevent.NewEventManager(services, httpServerPort)

	if err := manager.StartHTTPServer(); err != nil {
		slog.Error("Failed to start HTTP server", "err", err)
	}

	if err := manager.Start(); err != nil {
		slog.Error("Failed to start manager", "error", err)
		os.Exit(1)
	}

	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)

	slog.Info("Manager is running. Press Ctrl+C to stop.")
	<-sigChan

	slog.Info("Shutting down...")
	manager.Stop()
	slog.Info("Bye!")
}

```


go.mod
```
module conductor

go 1.23.8

require (
	github.com/cespare/xxhash/v2 v2.3.0
	github.com/pebbe/zmq4 v1.4.0
	github.com/shamaton/msgpack/v2 v2.4.0
)
```


json
```
{
    "kvevent_instance":
    {
        "vllm-1": 
        {
            "ip": "127.0.0.1",
            "port": 3337,
            "type": "vLLM",
            "modelname": "qwen2.5",
            "lora_id": -1
        },
        "mooncake":
        {
            "ip": "127.0.0.1",
            "port": 42022,
            "type": "Mooncake",
            "modelname": "qwen2.5",
            "lora_id": -1
        }
    },
    "http_server_port": 13333
}
```

md
```


# vLLM V1 Disaggregated Serving with MooncakeConductor

## Overview



This is the latest version of the MooncakeConductor integration doc with the vLLM project to support KVCache-Aware scheduling algorithm.
The conductor can be integrated as a plugin into any proxy to uniformly manage KV events from L1 to L3. We also provide a lightweight proxy for those who want to try it out ([proxy](./cacheaware_disaggregated_proxy.py)). Benchmark results will be released soon.


**_Please note that this is still an experimental version and will be modified anytime based on feedback from the vLLM community._**

- only vLLM and vLLM-Ascend are supported.




## Installation

The mooncake conductor will be compiled and installed together with the mooncake store. Refer to [Build Guide](https://github.com/kvcache-ai/Mooncake/blob/main/docs/source/getting_started/build.md).

- **USE_MOONCAKE_CONDUCTOR must be set to ON.**

### Install the latest version of vLLM and vLLM-Ascend

#### 1. Clone vLLM from official repo

```bash
git clone git@github.com:vllm-project/vllm.git
```


#### 2. Build
##### 2.1 Build from source
```bash
cd vllm
pip3 install -e .
```
 - If you encounter any problems that you cannot solve, please refer to the [vLLM official compilation guide](https://docs.vllm.ai/en/latest/getting_started/installation/index.html).


#### 3. Clone vLLM-Ascend from official repo

```bash
git clone git@github.com:vllm-project/vllm-ascend.git
```


#### 4. Build
##### 4.1 Build from source
```bash
cd vllm-ascend
pip install -e .
```
 - If you encounter any problems that you cannot solve, please refer to the [vLLM-Ascend official compilation guide](https://docs.vllm.ai/projects/ascend/en/latest/).


## Configuration
### Prepare configuration file to Run Example over RDMA

- Prepare a _**conductor_config.json**_ file for both Prefill and Decode instances

```json
{
    "kvevent_instance":
    {
        "vllm-1": 
        {
            "ip": "127.0.0.1",
            "port": 3337,
            "type": "vLLM",
            "modelname": "qwen2.5",
            "lora_id": -1
        },
        "mooncake":
        {
            "ip": "127.0.0.1",
            "port": 50001,
            "type": "Mooncake",
            "modelname": "qwen2.5",
            "lora_id": -1
        }
    },
    "http_server_port": 13333
}
```
- "kvevent_instance": Services capable of reporting KV events.
  - **_All ports for prefill instances and decode instances must be filled in._**
- "vllm-1": Configuration of a VLLM node. For example,
  - "ip": The IP address of the current node used to communicate with the conductor server.
  - "port": The port of the current node used to communicate with the conductor server.
  - "type": Source of the current node's KV event.
  - "modelname": Model name used for current service-oriented applications.
  - "lora_id": LoRA Adapter ID.

- "http_server_port": The IP port of the cconductor used to communicate with the proxy.



## Run Example

### 1. Start the mooncake_master server

```
mooncake_master --port 50001

```
### 2. Run multiple vllm instances
```
# kv_producer role
 vllm serve /qwen2.5_7B_instruct/  \
    --enforce-eager \
    --max-model-len 10000 \
    --port 5800 \
    --gpu-memory-utilization 0.8 \
    --served-model-name "qwen2.5_7B" \
    --trust-remote-code \
    --kv-events-config \
    '{
        "publisher": "zmq", 
        "enable_kv_cache_events": true, 
        "endpoint": "tcp://*:3337",
        "topic": "kv-events",
        "replay_endpoint": "tcp://*:3338"
    }' \
    --kv-transfer-config \
    '{
        "kv_connector": "MooncakeConnectorStoreV1",
        "kv_role":"kv_producer",
        "kv_connector_extra_config":{"use_layerwise": false}
    }'
```

```
# kv_consumer role
 vllm serve /qwen2.5_7B_instruct/  \
    --enforce-eager \
    --max-model-len 10000 \
    --port 5900 \
    --gpu-memory-utilization 0.8 \
    --served-model-name "qwen2.5_7B" \
    --trust-remote-code \
    --kv-events-config \
    '{
        "publisher": "zmq", 
        "enable_kv_cache_events": true, 
        "endpoint": "tcp://*:3337",
        "topic": "kv-events",
        "replay_endpoint": "tcp://*:3338"
    }' \
    --kv-transfer-config \
    '{
        "kv_connector": "MooncakeConnectorStoreV1",
        "kv_role":"kv_consumer",
        "kv_connector_extra_config":{"use_layerwise": false}
    }'

```



### 3. Start the conductor server


```
export CONDUCTOR_CONFIG_PATH="./example/conductor_config.json"
mooncake_conductor --port 55001

```

We implement this simple disagg_proxy based on round-robin as a demo. In the production stage, service providers and users can also implement corresponding global proxy strategies according to their needs.


### 4. Run the proxy in the example

```
python cacheaware_disaggregated_proxy.py --prefiller-hosts 155.55.55.55 --prefiller-ports 5555 --decoder-host 166.66.66.66 --decoder-ports 6666 --conductor-address 133.33.33.33:3333
```


## Test with openai compatible request

```
curl -s http://localhost:8000/v1/completions -H "Content-Type: application/json" -d '{
  "model": "Qwen/Qwen2.5-7B",
  "prompt": "What are the key architectural differences between vLLM and Mooncake when it comes to handling key-value (KV) cache events, and how can a centralized conductor component be designed in Go to normalize disparate event schemas from these systems, apply consistent metrics collection, and make dynamic scheduling decisions based on real-time KV cache hit rates without relying on Kubernetes-based autoscaling mechanisms?",
  "max_tokens": 1000
}'

```

```


cacheaware_disaggregated_proxy.py
```
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: Copyright contributors to the vLLM project
# This is a copy from vLLM repo at tests/v1/kv_connector/nixl_integration/toy_proxy_server.py

import argparse
import itertools
import logging
import os
import json
import uuid
from contextlib import asynccontextmanager

import httpx
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

logger = logging.getLogger(__name__)
logger.setLevel(logging.DEBUG)


class CacheAwareRouter():
    def __init__(self, address, endpoint):
        self.address = address
        self.endpoint = endpoint
        self.client = httpx.AsyncClient(timeout=None, base_url=f'http://{address}')

    async def get_best_prefiller(self, token_ids: list, ready_instances, req_data):
        # call conductor restful api to get cache hit situation
        model_name = req_data.get("model", "ds")
        lora_id = req_data.get("lora_id", -1)
        request_data = {
            "instances": ready_instances,
            "token_ids": token_ids,
            "model_name": model_name,
            "lora_id": lora_id

        }
        headers = {
            "Content-Type": "application/json",
        }
        print(f"conducto request_data: {request_data}")
        response = await self.client.post(self.endpoint, json=request_data, headers=headers)
        response.raise_for_status()
        return response.json()["HitStatus"]

    async def close(self) -> None:
        if self.client:
            await self.client.aclose()


@asynccontextmanager
async def lifespan(app: FastAPI):
    """
    Lifespan context manager to handle startup and shutdown events.
    """
    # Startup: Initialize client pools for prefiller and decoder services
    app.state.prefill_clients = []
    app.state.decode_clients = []

    # Create prefill clients
    for i, (host, port) in enumerate(global_args.prefiller_instances):
        prefiller_base_url = f'http://{host}:{port}'
        app.state.prefill_clients.append({
            'client':
            httpx.AsyncClient(timeout=None, base_url=prefiller_base_url),
            'host':
            host,
            'port':
            port,
            'id':
            i
        })

    # Create decode clients
    for i, (host, port) in enumerate(global_args.decoder_instances):
        decoder_base_url = f'http://{host}:{port}'
        app.state.decode_clients.append({
            'client':
            httpx.AsyncClient(timeout=None, base_url=decoder_base_url),
            'host':
            host,
            'port':
            port,
            'id':
            i
        })

    # Create conductor client
    app.state.conductor_client = CacheAwareRouter(global_args.conductor_address, "/cache")

    # Initialize round-robin iterators
    app.state.prefill_iterator = itertools.cycle(
        range(len(app.state.prefill_clients)))
    app.state.decode_iterator = itertools.cycle(
        range(len(app.state.decode_clients)))

    print(f"Initialized {len(app.state.prefill_clients)} prefill clients "
          f"and {len(app.state.decode_clients)} decode clients.")

    yield

    # Shutdown: Close all clients
    for client_info in app.state.prefill_clients:
        await client_info['client'].aclose()

    for client_info in app.state.decode_clients:
        await client_info['client'].aclose()

    # Close conductor client
    await app.state.conductor_client.close()


# Update FastAPI app initialization to use lifespan
app = FastAPI(lifespan=lifespan)


def parse_args():
    parser = argparse.ArgumentParser()

    parser.add_argument("--port", type=int, default=8000)
    parser.add_argument("--host", type=str, default="localhost")

    # For prefiller instances
    parser.add_argument("--prefiller-hosts",
                        "--prefiller-host",
                        type=str,
                        nargs="+",
                        default=["localhost"])
    parser.add_argument("--prefiller-ports",
                        "--prefiller-port",
                        type=int,
                        nargs="+",
                        default=[8100])

    # For decoder instances
    parser.add_argument("--decoder-hosts",
                        "--decoder-host",
                        type=str,
                        nargs="+",
                        default=["localhost"])
    parser.add_argument("--decoder-ports",
                        "--decoder-port",
                        type=int,
                        nargs="+",
                        default=[8200])
    
    parser.add_argument("--conductor-address", type=str, default="127.0.0.1:3344")

    args = parser.parse_args()

    # Validate and pair hosts with ports
    if len(args.prefiller_hosts) != len(args.prefiller_ports):
        raise ValueError(
            "Number of prefiller hosts must match number of prefiller ports")

    if len(args.decoder_hosts) != len(args.decoder_ports):
        raise ValueError(
            "Number of decoder hosts must match number of decoder ports")

    # Create tuples of (host, port) for each service type
    args.prefiller_instances = list(
        zip(args.prefiller_hosts, args.prefiller_ports))
    args.decoder_instances = list(zip(args.decoder_hosts, args.decoder_ports))

    return args


def get_next_client(app, service_type: str):
    """
    Get the next client in round-robin fashion.

    Args:
        app: The FastAPI app instance
        service_type: Either 'prefill' or 'decode'

    Returns:
        The next client to use
    """
    if service_type == 'prefill':
        client_idx = next(app.state.prefill_iterator)
        return app.state.prefill_clients[client_idx]
    elif service_type == 'decode':
        client_idx = next(app.state.decode_iterator)
        return app.state.decode_clients[client_idx]
    else:
        raise ValueError(f"Unknown service type: {service_type}")


async def get_best_prefiller(app, token_ids: list, round_robin_prefill, req_data):
    # Get all prefill instances
    ready_instances = []
    index_map = {}
    for index, client_info in enumerate(app.state.prefill_clients):
        if client_info['client'].is_closed:
            continue
        ready_instances.append(client_info['host'])
        index_map[client_info['host']] = index
    
    cache_hit_status = await app.state.conductor_client.get_best_prefiller(token_ids, ready_instances, req_data)
    print("-"*100)
    print(cache_hit_status)

    if not cache_hit_status:
        return round_robin_prefill
    best_prefiller_index = None
    max_hit_value = -1
    for k, v in cache_hit_status.items():
        if v > max_hit_value:
            best_prefiller_index = index_map[k]
            max_hit_value = v
    return app.state.prefill_clients[best_prefiller_index]


async def get_tokenid(client_info: dict, req_data: dict, request_id: str):
    req_data = req_data.copy()
    req_data["stream"] = False
    req_data["max_tokens"] = 1
    if "stream_options" in req_data:
        del req_data["stream_options"]
    headers = {
        "Authorization": f"Bearer {os.environ.get('OPENAI_API_KEY')}",
        "X-Request-Id": request_id
    }

    response = await client_info['client'].post("/tokenize",
                                                json=req_data,
                                                headers=headers)
    response.raise_for_status()
    token_id = response.json()["tokens"]
    return token_id


async def send_request_to_service(client_info: dict, endpoint: str,
                                  req_data: dict, request_id: str):
    """
    Send a request to a service using a client from the pool.
    """
    req_data = req_data.copy()
    req_data['kv_transfer_params'] = {
        "do_remote_decode": True,
        "do_remote_prefill": False,
        "remote_engine_id": None,
        "remote_block_ids": None,
        "remote_host": None,
        "remote_port": None
    }
    req_data["stream"] = False
    req_data["max_tokens"] = 1
    if "max_completion_tokens" in req_data:
        req_data["max_completion_tokens"] = 1
    if "stream_options" in req_data:
        del req_data["stream_options"]
    headers = {
        "Authorization": f"Bearer {os.environ.get('OPENAI_API_KEY')}",
        "X-Request-Id": request_id
    }
    print(f"req_data:  {req_data}")

    response = await client_info['client'].post(endpoint,
                                                json=req_data,
                                                headers=headers)
    response.raise_for_status()

    return response


async def stream_service_response(client_info: dict, endpoint: str,
                                  req_data: dict, request_id: str):
    """
    Asynchronously stream response from a service using a client from the pool.
    """
    headers = {
        "Authorization": f"Bearer {os.environ.get('OPENAI_API_KEY')}",
        "X-Request-Id": request_id
    }

    async with client_info['client'].stream("POST",
                                            endpoint,
                                            json=req_data,
                                            headers=headers) as response:
        response.raise_for_status()
        async for chunk in response.aiter_bytes():
            yield chunk


async def _handle_completions(api: str, request: Request):
    try:
        req_data = await request.json()
        request_id = str(uuid.uuid4())
        
        # round-robin 做tokenizer
        remote_tokenizer_client_info = get_next_client(request.app, 'prefill')
        token_ids = await get_tokenid(remote_tokenizer_client_info, req_data, request_id)

        # choice best cache hit prefill instance
        prefill_client_info = await get_best_prefiller(request.app, token_ids, remote_tokenizer_client_info, req_data)
        # print("-"*200)
        # print(request_id)
        # print(prefill_client_info)
        # print(req_data)
        response = await send_request_to_service(prefill_client_info, api,
                                                 req_data, request_id)

        # Extract the needed fields
        response_json = response.json()
        kv_transfer_params = response_json.get('kv_transfer_params', {})
        if kv_transfer_params:
            req_data["kv_transfer_params"] = kv_transfer_params

        # Get the next decode client in round-robin fashion
        decode_client_info = get_next_client(request.app, 'decode')

        logger.debug("Using %s %s", prefill_client_info, decode_client_info)

        # Stream response from decode service
        async def generate_stream():
            async for chunk in stream_service_response(decode_client_info,
                                                       api,
                                                       req_data,
                                                       request_id=request_id):
                yield chunk

        return StreamingResponse(generate_stream(),
                                 media_type="application/json")

    except Exception as e:
        import sys
        import traceback
        exc_info = sys.exc_info()
        print("Error occurred in disagg prefill proxy server"
              f" - {api} endpoint")
        print(e)
        print("".join(traceback.format_exception(*exc_info)))
        raise


@app.post("/v1/completions")
async def handle_completions(request: Request):
    return await _handle_completions("/v1/completions", request)


@app.post("/v1/chat/completions")
async def handle_chat_completions(request: Request):
    return await _handle_completions("/v1/chat/completions", request)


@app.get("/healthcheck")
async def healthcheck():
    """Simple endpoint to check if the server is running."""
    return {
        "status": "ok",
        "prefill_instances": len(app.state.prefill_clients),
        "decode_instances": len(app.state.decode_clients)
    }


if __name__ == '__main__':
    global global_args
    global_args = parse_args()

    import uvicorn
    uvicorn.run(app, host=global_args.host, port=global_args.port)
```

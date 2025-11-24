```json
{
    "local_hostname": "10.175.119.75",
    "metadata_server": "P2PHANDSHAKE",
    "protocol": "tcp",
    "device_name": "",
    "global_segment_size": 16777219,
    "master_server_address": "10.175.119.75:50098"
}
```
```python
import json
import time
import os
from dataclasses import dataclass
from mooncake.store import MooncakeDistributedStore, ReplicateConfig

mooncake_client = MooncakeDistributedStore()

def find_free_port():
    import socket
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.bind(('localhost', 0))
        addr, port = s.getsockname()
    return str(port)

@dataclass
class MooncakeStoreConfig:
    local_hostname: str
    metadata_server: str
    global_segment_size: int
    local_buffer_size: int
    protocol: str
    device_name: str
    master_server_address: str
    use_ascend_direct: bool

    @staticmethod
    def from_file(file_path: str) -> "MooncakeStoreConfig":
        with open(file_path) as file:
            config = json.load(file)
        return MooncakeStoreConfig(
            local_hostname=config.get("local_hostname"),
            metadata_server=config.get("metadata_server"),
            global_segment_size=config.get("global_segment_size", 3355443200),
            local_buffer_size=config.get("local_buffer_size", 1073741824),
            protocol=config.get("protocol", "tcp"),
            device_name=config.get("device_name", ""),
            master_server_address=config.get("master_server_address"),
            use_ascend_direct=config.get("use_ascend_direct", False))

    @staticmethod
    def load_from_env() -> "MooncakeStoreConfig":
        config_path = os.getenv("MOONCAKE_CONFIG_PATH")
        if not config_path:
            raise ValueError(
                "The environment variable 'MOONCAKE_CONFIG_PATH' is not set.")
        return MooncakeStoreConfig.from_file(config_path)

config = MooncakeStoreConfig.load_from_env()
print(config)
ret = mooncake_client.setup(config.local_hostname, config.metadata_server,
                                   config.global_segment_size,
                                   config.local_buffer_size,
                                   config.protocol,
                                   config.device_name,
                                   config.master_server_address)
if ret != 0:
    print("Initialize mooncake failed.")

time.sleep(5)
# 
a = "it is a test token id lists"
key = '/data1/Qwen2.5-7B-Instruct/@1@0@b7e1da1c26f4b94542be0ad229ca58e20aecb6fcf0529af538318487548460df'
# ret = mooncake_client.put(key, a.encode('utf-8'))
# if ret != 0:
#     print(f"Failed to put key {key}.")
replica = mooncake_client.get_replica(key)
print(type(replica), replica)

```
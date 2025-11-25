```python
    def get_best_prefill(self, response):
        tokens = response["tokens"]
        block_hashes = get_mooncake_key(tokens, block_size=128)
```
```python
import array
import hashlib
import pickle
from dataclasses import dataclass
import torch


@dataclass
class MooncakeEngineMetadata:
    """name of the LLM model"""

    model_name: str
    """ world size when running under a distributed setting """
    world_size: int
    """ worker id when running under a distributed setting """
    worker_id: int
    """ the format of kv tensors """
    kv_dtype: torch.dtype
    """ the shape of kv tensors """
    """ (num_layer, 2, metadata.block_size, num_kv_head, head_size) """
    kv_shape: tuple[int, int, int, int, int]
    block_size: int = 128
    """ whether use MLA"""
    use_mla: bool = False


@dataclass(order=True)
class MooncakeEngineKey:
    model_name: str
    world_size: int
    worker_id: int
    chunk_hash: str

    def __hash__(self):
        return hash((
            self.model_name,
            self.world_size,
            self.worker_id,
            self.chunk_hash,
        ))

    def to_string(self):
        return (f"{self.model_name}@{self.world_size}"
                f"@{self.worker_id}@{self.chunk_hash}")


def _make_key_by_hash(metadata: MooncakeEngineMetadata, chunk_hash: str):
    assert metadata is not None
    return (f"{metadata.model_name}@{metadata.world_size}"
            f"@{metadata.worker_id}@{chunk_hash}")


def _hash(tokens, prefix_hash):
    if isinstance(tokens, torch.Tensor):
        tokens_bytes = tokens.cpu().to(torch.uint32).numpy().tobytes()
    elif isinstance(tokens, list):
        tokens_bytes = array.array("I", tokens).tobytes()
    else:
        raise f"Unsupported tokens type: {type(tokens)}"
    return hashlib.sha256(prefix_hash.encode("ascii") +
                            tokens_bytes).hexdigest()


def get_mooncake_key(tokens, block_size=128):
    meta = MooncakeEngineMetadata(model_name="/data1/Qwen2.5-7B-Instruct/", world_size=1, worker_id=0, kv_dtype=None, kv_shape=[])
    mooncake_key_list = []
    if len(tokens) % block_size:
        tokens = tokens[:len(tokens) // block_size * block_size]
    prefix_hash = ""
    for i in range(0, len(tokens), block_size):
        prefix_hash = _hash(tokens[i:i + block_size], prefix_hash)
        mooncake_key = _make_key_by_hash(meta, prefix_hash)
        mooncake_key_list.append(mooncake_key)
    return mooncake_key_list


if __name__ == "__main__":
    token_id_list = [22043,279,68641,24905,315,9977,2297,30,300,631,4837,2940,5356,3848,98714,82,34378,2940,13446,542,6566,73,704,69,29628,17,24,16,23,20,5963,329,44754,988,69,23,24,17,4079,18,14847,307,44754,17,23,18,19,20,1723,69,4412,24739,44754,17,23,71,1466,69,73,988,69,23,17,20,5963,18080,16,17,18,329,44754,24,17,23,88,15,24,19,16,2577,88,16,17,17,18,20,4284,2267,17246,17,18,23,24,19,71,519,6996,9983,896,446,88,4830,824,24,16,17,18,20,22,18,22,19,1963,84,76615,300,69,16,17,18,19,884,20,19,23,71,824,988,69,22,69291,23,84,20,73,1489,23815,73,824,80,324,23004,71,365,80,324,16,23,24,18,4204,960,32621,23,24,17,18,96423,815,300, 123,456,789]
    block_hashes = get_mooncake_key(token_id_list)
    print(block_hashes)

```
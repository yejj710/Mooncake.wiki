# query
```sh
curl -X POST http://127.0.0.1:13333/query -H "Content-Type:application/json" -d '{"model":"qwen2.5", "block_size":128, "token_ids":[1,2,3,4,4,5,5]}'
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
    "lora_name": "",
    "tenant_id": "",
    "instance_id": "vllm-prefill-node1",
    "block_size": 128,
    "dp_rank": 0,
    "additionalsalt": ""
  }'
```


```py
#!/usr/bin/env python3
"""
HTTP请求发送脚本
支持自定义IP、端口、发送次数、prompt长度、前缀相同率和随机种子配置
"""

import argparse
import requests
import json
import random
import string
import time
import sys
from typing import List, Tuple
from dataclasses import dataclass, fields
from concurrent.futures import ThreadPoolExecutor, as_completed
import threading


@dataclass
class RequestConfig:
    """请求配置数据类"""
    ip: str
    port: int
    model_name: str
    count: int
    prompt_length: int
    prefix_similarity: int
    seed: int = None  # 新增：随机种子参数 
    max_tokens: int = 100
    top_k: int = -1
    top_p: float = 1.0
    temperature: float = 0.0
    stream: bool = False
    wait_time: float = 10.0


class RequestSender:
    """HTTP请求发送器"""
    
    def __init__(self, config: RequestConfig):
        self.config = config
        self.base_url = f"http://{config.ip}:{config.port}/v1/completions"
        self.headers = {"Content-Type": "application/json"}
        self.lock = threading.Lock()
        self.prefix_lock = threading.Lock()  # 新增：用于保护共同前缀生成的锁
        self.stats = {
            "total_requests": 0,
            "successful_requests": 0,
            "failed_requests": 0,
            "total_time": 0.0
        }
        
        # 设置全局随机种子（如果提供了种子）
        if config.seed is not None:
            random.seed(config.seed)
    
    def generate_prompt(self, request_index: int) -> str:
        """
        根据配置生成prompt字符串
        
        参数:
            request_index: 请求序号，用于区分不同请求的prompt
            
        返回:
            prompt字符串
        """
        prompt_length = self.config.prompt_length
        
        # 计算相同前缀的长度
        same_prefix_length = int(prompt_length * self.config.prefix_similarity / 100)
        
        # 生成相同前缀部分
        if same_prefix_length > 0:
            # 使用锁确保线程安全地初始化共同前缀 
            with self.prefix_lock:
                if not hasattr(self, '_common_prefix'):
                    # 创建包含字母、数字和空格的字符集
                    charset = string.ascii_letters + string.digits + " "
                    
                    # 使用确定性随机数生成共同前缀 
                    if self.config.seed is not None:
                        # 为共同前缀创建独立的随机生成器
                        prefix_rng = random.Random(self.config.seed)
                        self._common_prefix = ''.join(
                            prefix_rng.choice(charset) for _ in range(same_prefix_length)
                        )
                    else:
                        self._common_prefix = ''.join(
                            random.choice(charset) for _ in range(same_prefix_length)
                        )
            same_part = self._common_prefix
        else:
            same_part = ""
            same_prefix_length = 0
        
        # 生成随机后缀部分
        random_length = prompt_length - same_prefix_length
        if random_length > 0:
            charset = string.ascii_letters + string.digits + " "
            
            # 使用基于请求索引的确定性随机数生成 
            if self.config.seed is not None:
                # 为每个请求创建独立的随机生成器，种子基于主种子和请求索引
                request_seed = self.config.seed + request_index
                request_rng = random.Random(request_seed)
                random_part = ''.join(
                    request_rng.choice(charset) for _ in range(random_length)
                )
            else:
                random_part = ''.join(
                    random.choice(charset) for _ in range(random_length)
                )
            
            # 如果前缀为空，则整个字符串都是随机的
            if not same_part:
                return random_part
            return same_part + random_part
        
        return same_part
    
    def create_request_data(self, prompt: str) -> dict:
        """创建请求数据字典"""
        return {
            "model": self.config.model_name,
            "prompt": prompt,
            "max_tokens": self.config.max_tokens,
            "top_k": self.config.top_k,
            "top_p": self.config.top_p,
            "temperature": self.config.temperature,
            "stream": self.config.stream,
        }
    
    def send_request(self, request_idx: int) -> Tuple[bool, float, str]:
        """
        发送单个HTTP请求
        
        返回:
            (是否成功, 耗时, 响应信息)
        """
        prompt = self.generate_prompt(request_idx)
        data = self.create_request_data(prompt)
        
        start_time = time.time()
        try:
            response = requests.post(
                self.base_url,
                headers=self.headers,
                data=json.dumps(data),
                timeout=self.config.wait_time,
            )
            elapsed = time.time() - start_time
            
            if response.status_code == 200:
                return True, elapsed, f"请求 {request_idx}: 成功 ({elapsed:.2f}秒)"
            else:
                return False, elapsed, f"请求 {request_idx}: 失败 - 状态码 {response.status_code}"
                
        except requests.exceptions.RequestException as e:
            elapsed = time.time() - start_time
            return False, elapsed, f"请求 {request_idx}: 异常 - {str(e)}"
    
    def send_requests_sequential(self) -> dict:
        """顺序发送所有请求"""
        print(f"开始发送 {self.config.count} 个请求到 {self.base_url}")
        print(f"Prompt长度: {self.config.prompt_length}, 前缀相同率: {self.config.prefix_similarity}%")
        if self.config.seed is not None:
            print(f"随机种子: {self.config.seed} (结果可复现)")
        else:
            print("随机种子: 未设置 (结果不可复现)")
        print("-" * 50)
        
        start_total = time.time()
        
        for i in range(self.config.count):
            success, elapsed, msg = self.send_request(i)
            
            with self.lock:
                self.stats["total_requests"] += 1
                if success:
                    self.stats["successful_requests"] += 1
                else:
                    self.stats["failed_requests"] += 1
                self.stats["total_time"] += elapsed
            
            print(msg)
        
        self.stats["total_time"] = time.time() - start_total
        return self.stats
    
    def send_requests_parallel(self, max_workers: int = 5) -> dict:
        """并行发送所有请求"""
        print(f"开始并行发送 {self.config.count} 个请求到 {self.base_url}")
        print(f"并发数: {max_workers}")
        print(f"Prompt长度: {self.config.prompt_length}, 前缀相同率: {self.config.prefix_similarity}%")
        if self.config.seed is not None:
            print(f"随机种子: {self.config.seed} (结果可复现)")
        else:
            print("随机种子: 未设置 (结果不可复现)")
        print("-" * 50)
        
        start_total = time.time()
        
        with ThreadPoolExecutor(max_workers=max_workers) as executor:
            # 提交所有任务
            future_to_idx = {
                executor.submit(self.send_request, i): i 
                for i in range(self.config.count)
            }
            
            # 处理完成的任务
            for future in as_completed(future_to_idx):
                idx = future_to_idx[future]
                try:
                    success, elapsed, msg = future.result()
                    
                    with self.lock:
                        self.stats["total_requests"] += 1
                        if success:
                            self.stats["successful_requests"] += 1
                        else:
                            self.stats["failed_requests"] += 1
                        self.stats["total_time"] += elapsed
                    
                    print(msg)
                    
                except Exception as e:
                    with self.lock:
                        self.stats["total_requests"] += 1
                        self.stats["failed_requests"] += 1
                    print(f"请求 {idx}: 执行异常 - {str(e)}")
        
        self.stats["total_time"] = time.time() - start_total
        return self.stats
    
    def print_statistics(self):
        """打印统计信息"""
        print("\n" + "=" * 50)
        print("请求统计:")
        print(f"  总请求数: {self.stats['total_requests']}")
        print(f"  成功请求: {self.stats['successful_requests']}")
        print(f"  失败请求: {self.stats['failed_requests']}")
        print(f"  总耗时: {self.stats['total_time']:.2f} 秒")
        if self.stats['total_requests'] > 0:
            print(f"  平均每个请求耗时: {self.stats['total_time']/self.stats['total_requests']:.2f} 秒")
            print(f"  QPS: {self.stats['total_requests']/self.stats['total_time']:.2f}")
        
        # 成功率
        if self.stats['total_requests'] > 0:
            success_rate = (self.stats['successful_requests'] / self.stats['total_requests']) * 100
            print(f"  成功率: {success_rate:.2f}%")


def parse_arguments():
    """解析命令行参数"""
    parser = argparse.ArgumentParser(
        description="HTTP请求发送脚本，支持自定义参数发送POST请求",
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
示例:
  %(prog)s
  %(prog)s --model-name deepseek --ip 192.168.1.100 --port 9000
  %(prog)s --count 10 --prompt-length 200
  %(prog)s --prefix-similarity 50 --parallel
  %(prog)s -m qwen2.5_7B -i 192.168.1.100 -p 8080 -c 5 -l 150 -s 75 --parallel --max-workers 10
  %(prog)s --seed 42  # 使用随机种子确保结果可复现
        """
    )
    
    # 网络参数
    parser.add_argument(
        "--ip", "-i",
        type=str,
        default="127.0.0.1",
        help="目标服务器IP地址 (默认: 127.0.0.1)"
    )
    
    parser.add_argument(
        "--port", "-p",
        type=int,
        default=8080,
        help="目标服务器端口 (默认: 8080)"
    )
    
    # 请求参数
    parser.add_argument(
        "--model-name", "-m",
        type=str,
        default="qwen2.5_7B",
        help="目标服务器访问的模型名称 (默认: qwen2.5_7B)"
    )

    parser.add_argument(
        "--count", "-c",
        type=int,
        default=1,
        help="发送请求的次数 (默认: 1)"
    )
    
    parser.add_argument(
        "--prompt-length", "-l",
        type=int,
        default=100,
        help="每条请求的prompt字符长度 (默认: 100)"
    )
    
    parser.add_argument(
        "--prefix-similarity", "-s",
        type=int,
        default=0,
        choices=range(0, 101),
        metavar="[0-100]",
        help="请求前缀相同的百分比，0表示完全不同，100表示完全相同 (默认: 0)"
    )
    
    # 新增：随机种子参数 
    parser.add_argument(
        "--seed",
        type=int,
        default=None,
        help="随机种子值，用于确保多次运行生成相同结果 (默认: None，表示不使用固定种子)"
    )

    parser.add_argument(
        "--wait-time", "-t",
        type=float,
        default=10.0,
        help="发送请求的等待响应时间 (单位：秒，默认: 10.0s)"
    )
    
    # 性能参数
    parser.add_argument(
        "--parallel", "-P",
        action="store_true",
        help="启用并行发送模式"
    )
    
    parser.add_argument(
        "--max-workers",
        type=int,
        default=5,
        help="并行模式下的最大线程数 (默认: 5)"
    )
    
    # 其他参数
    parser.add_argument(
        "--dry-run",
        action="store_true",
        help="只显示配置，不实际发送请求"
    )
    
    parser.add_argument(
        "--verbose", "-v",
        action="store_true",
        help="显示详细输出"
    )
    
    return parser.parse_args()


def main():
    """主函数"""
    args = parse_arguments()
    
    # 验证参数
    if args.count <= 0:
        print("错误: 请求次数必须大于0", file=sys.stderr)
        sys.exit(1)
    
    if args.prompt_length <= 0:
        print("错误: prompt长度必须大于0", file=sys.stderr)
        sys.exit(1)
    
    # 创建配置对象
    config = RequestConfig(
        ip=args.ip,
        port=args.port,
        model_name=args.model_name,
        count=args.count,
        prompt_length=args.prompt_length,
        prefix_similarity=args.prefix_similarity,
        seed=args.seed,  # 新增：传递随机种子参数
        wait_time=args.wait_time,
    )
    
    # 显示配置
    print("=" * 50)
    print("请求配置:")
    print(f"  目标地址: http://{config.ip}:{config.port}/v1/completions")
    print(f"  模型名称: {config.model_name}")
    print(f"  请求次数: {config.count}")
    print(f"  Prompt长度: {config.prompt_length} 字符")
    print(f"  前缀相同率: {config.prefix_similarity}%")
    print(f"  随机种子: {config.seed if config.seed is not None else '未设置'}")
    # 使用 fields() 函数动态获取所有字段并生成参数字符串
    other_params = []
    for f in fields(config):
        # 过滤掉已经单独打印过的字段，避免重复
        if f.name not in ['ip', 'port', 'model_name', 'count', 'prompt_length', 'prefix_similarity', 'seed']:
            value = getattr(config, f.name)
            other_params.append(f"{f.name}={value}")

    # 将列表连接成字符串并打印
    if other_params:  # 确保列表不为空
        print(f"  其他参数: {', '.join(other_params)}")
    print(f"  发送模式: {'并行' if args.parallel else '顺序'}")
    if args.parallel:
        print(f"  并发线程数: {args.max_workers}")
    print("=" * 50)
    
    if args.dry_run:
        print("Dry-run模式: 不发送实际请求")
        sys.exit(0)
    
    # 创建发送器
    sender = RequestSender(config)
    
    # 发送请求
    try:
        if args.parallel:
            stats = sender.send_requests_parallel(max_workers=args.max_workers)
        else:
            stats = sender.send_requests_sequential()
        
        # 显示统计信息
        sender.print_statistics()
        
    except KeyboardInterrupt:
        print("\n\n程序被用户中断")
        sys.exit(0)
    except Exception as e:
        print(f"\n发生错误: {str(e)}", file=sys.stderr)
        sys.exit(1)


if __name__ == "__main__":
    main()

```

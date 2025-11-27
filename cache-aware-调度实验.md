## 实验设置
<img width="799" height="496" alt="image" src="https://github.com/user-attachments/assets/595c6cf5-412b-4e33-968a-c4e705c18e79" />

* 实验使用了两台服务器，每台各使用两卡分别部署1P1D实例
* 使用了两个数据集，数据集1：500条数据，每条长度1.5K； 数据集2：500条数据，每条长度1K（截取至数据集1，模拟prefix hit场景）

### global_segment_size配置
一般假设本地cache读取速度远快于 remote cache读取，为了方便测试这种场景下的性能，设置node B的global_segment_size为46G，node A的global_segment_size为0，那么数据都会写入nodeB

## baseline
使用了一套基于负载均衡的proxy,尽可能让每个prefill/decode实例处理的token数接近，代码位于：
https://github.com/vllm-project/vllm-ascend/blob/main/examples/disaggregated_prefill_v1/load_balance_proxy_server_example.py
跑数据集1的性能测试结果：
<img width="1592" height="347" alt="image" src="https://github.com/user-attachments/assets/43bb83dd-8e30-4012-9f1a-642e63a37e44" />

跑数据集2的性能测试结果（模拟cache hit，从mooncake池子中读取代替计算）：
<img width="1591" height="365" alt="image" src="https://github.com/user-attachments/assets/4cd4a6fd-2b46-438d-9b5b-c884df165d54" />

## cache aware route
使用了当前demo实现的prefill cache aware + decode load_balance proxy, 代码位于https://github.com/yejj710/Mooncake/blob/proxy/mooncake-conductor/py/proxy.py
请求调度过程为：
* 随机挑选prefill实例做tokenize，拿到token id
* 计算block_hash（当前未使用任何模型并行策略，因此可以将mooncake_connector计算mooncake_key的过程直接复制一份放在proxy中）
* 基于block_hash查询 key的命中率，计算最大cache hit前缀
* 获取最大cache hit 的replica，计算哪个node上kvcache持有率最高，将请求调度给该节点

跑数据集1的性能测试结果：
<img width="1598" height="360" alt="image" src="https://github.com/user-attachments/assets/bdee4d4d-852e-425c-95c1-a83aeea890b6" />

跑数据集2的性能测试结果：
<img width="1576" height="348" alt="image" src="https://github.com/user-attachments/assets/09f0db5e-e218-4d6b-a7be-ab6e2f0f61f6" />

## 结论
相比于简单的负载均衡调度，如果一个推理引擎接入了mooncake池化，感知mooncake cache进行调度能够带来明显受益

## roadmap
Mooncake Conductor
* support Mooncake kv event publish & management
* support max cache hit compute
* cache aware route
* conductor reverse proxy and P/D disaggregated control
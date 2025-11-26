## 实验设置
<img width="799" height="496" alt="image" src="https://github.com/user-attachments/assets/595c6cf5-412b-4e33-968a-c4e705c18e79" />

* 实验使用了两台服务器，每台各使用两卡分别部署1P1D实例
* 使用了两个数据集，数据集1：500条数据，每条长度1.5K； 数据集2：500条数据，每条长度1K（截取至数据集1，模拟prefix hit场景）

### global_segment_size配置
一般假设本地cache读取速度远快于 remote cache读取，为了方便测试这种场景下的性能，设置node B的global_segment_size为46G，node A的global_segment_size为0，那么数据都会写入nodeB

## baseline
使用了一套基于负载均衡的proxy,尽可能让每个prefill示例处理的token数接近，代码位于：
https://github.com/vllm-project/vllm-ascend/blob/main/examples/disaggregated_prefill_v1/load_balance_proxy_server_example.py
跑数据集1的性能测试结果：
<img width="1592" height="347" alt="image" src="https://github.com/user-attachments/assets/43bb83dd-8e30-4012-9f1a-642e63a37e44" />

跑数据集2的性能测试结果（模拟cache hit，从mooncake池子中读取代替计算）：
<img width="1591" height="365" alt="image" src="https://github.com/user-attachments/assets/4cd4a6fd-2b46-438d-9b5b-c884df165d54" />

## cache aware route

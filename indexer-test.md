# 1. 启动mooncake_master
<img width="1433" height="264" alt="image" src="https://github.com/user-attachments/assets/cc6a5554-8f82-41c6-9afb-80d4681ee9b8" />

# 2. 拉起prefill节点，开启 kv-connector + kv-event
<img width="1090" height="789" alt="image" src="https://github.com/user-attachments/assets/bec06b1c-d14f-4fa0-ab96-934d13e9a9b0" />

# 3. 编译并执行mooncake_conductor
<img width="1241" height="200" alt="image" src="https://github.com/user-attachments/assets/73cef47c-982d-48b9-9583-3f1d116b5103" />

# 4. 注册节点
<img width="1091" height="245" alt="image" src="https://github.com/user-attachments/assets/93bd0742-33bb-4cd7-9f6b-0d910a61dd79" />

查看conductor，有提示Successfully subscribed to service
<img width="1437" height="234" alt="image" src="https://github.com/user-attachments/assets/f410ec81-d076-4bec-bf72-b57508efd5ab" />

# 5. 发送请求
<img width="1544" height="245" alt="image" src="https://github.com/user-attachments/assets/0d7189ca-6370-4752-8714-132f1e982f6f" />
<img width="1426" height="836" alt="image" src="https://github.com/user-attachments/assets/5213da18-7a0f-4cdf-8c41-754f18e7326f" />

prefix-cache和kv-connector的数据均被mooncake_conductor所注册

# 6. 使用这条请求的输入tokens 去查询hit情况
结果完全符合预期
<img width="1434" height="101" alt="image" src="https://github.com/user-attachments/assets/ec525d9c-4b93-4ae8-890c-4fb72ef2c078" />


https://docs.google.com/document/d/1Ab6TMW1E2CdHJJyCrpJnLhgmE2b_6leH5MVP9k72sjw/edit?tab=t.0
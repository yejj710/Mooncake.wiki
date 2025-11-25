```cpp
std::vector<Replica::Descriptor> PyClient::getreplica(const std::string &key) {
    auto query_result = client_->Query(key);
    if (!query_result) {
        if (query_result.error() == ErrorCode::OBJECT_NOT_FOUND ||
            query_result.error() == ErrorCode::REPLICA_IS_NOT_READY) {
            VLOG(1) << "Object not found for key: " << key;
        }
        LOG(ERROR) << "Query failed for key: " << key
                   << " with error: " << toString(query_result.error());
    }
    const std::vector<Replica::Descriptor> &replica_list =
        query_result.value().replicas;
    if (replica_list.empty()) {
        LOG(ERROR) << "Empty replica list for key: " << key;
    }
    return std::move(replica_list);
}

std::map<std::string, std::vector<Replica::Descriptor>> PyClient::batchgetreplica(const std::vector<std::string>& keys) {
    auto query_results = client_->BatchQuery(keys);
    std::map<std::string, std::vector<Replica::Descriptor>> replica_map;
    if (query_results.size() != keys.size()) {
        LOG(ERROR) << "batchgetreplica response size mismatch.";
        return replica_map;
    }
    
    // const std::vector<Replica::Descriptor> &replica_list =
    //     query_results.replicas;
    for (auto i = 0; i < query_results.size(); ++i) {
        replica_map[keys[i]] = query_results[i].value().replicas;
    }
    return std::move(replica_map);
}




        // .def("get_replica", &MooncakeStorePyWrapper::get_replica)
        .def(
            "get_replica",
            [](MooncakeStorePyWrapper &self,
               const std::string &key) {
                py::gil_scoped_release release;
                std::vector<AllocatedBuffer::Descriptor> mem_replica;
                auto replica_result = self.store_->getreplica(key);
                for (const auto& replica : replica_result) {
                    mem_replica.push_back(replica.get_memory_descriptor().buffer_descriptor);
                }
                return mem_replica;
            },
            py::arg("key"))
        .def(
            "batch_get_replica",
            [](MooncakeStorePyWrapper &self,
               const std::vector<std::string> &keys) {
                py::gil_scoped_release release;
                auto replicas_map = self.store_->batchgetreplica(keys);
                std::map<std::string, std::vector<AllocatedBuffer::Descriptor>> batch_mem_descs;
                for (const auto& key : keys) {
                    for (const auto& replica : replicas_map[key]) {
                        batch_mem_descs[key].push_back(replica.get_memory_descriptor().buffer_descriptor);
                    }
                }
                return batch_mem_descs;
            },
            py::arg("keys"));
```
```python


```
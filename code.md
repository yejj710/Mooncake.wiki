```
func (p *PrefixCacheTable) ProcessStoreEvent(event common.StoredEvent) error {
	if len(event.BlockHashes) == 0 {
		return nil
	}
	slog.Debug("In ProcessStoreEvent", "event.ModelName", event.ModelName, "event.LoraID", event.LoraID)

	contextData := p.getContextData(event.ModelName, event.LoraID)

	contextData.hashmapMu.Lock()
	defer contextData.hashmapMu.Unlock()
	proxyHashMap := contextData.proxyHashMapping

	if len(event.BlockHashes)*p.blockSize != len(event.TokenIds) {
		if len(event.BlockHashes) != 1 {
			return fmt.Errorf("block hashes and tokens length mismatch")
		}
		prefixStore := contextData.prefixStore
		slog.Info("------mooncake event-------", "event", event)
		for _, blockHash := range event.BlockHashes {
			if existingHash, exists := proxyHashMap[blockHash]; exists {
				p.addNewPrefixStore(prefixStore, existingHash, event.EngineIp)
			}
		}
		return nil
	}

	newPrefixStore := make([]struct {
		hashValue uint64
		engineIp  string
	}, 0)

	var parentHash uint64 = p.seed
	if event.ParentBlockHash != 0 {
		slog.Debug("parent Block HASH is not None.")
		if pbh, exists := proxyHashMap[event.ParentBlockHash]; exists {
			parentHash = pbh
		}
	}

	// TODO currently, mooncake kv-event does not contained token_ids,
	// so you must enable vllm prefix_cache to get it.
	for i, blockHash := range event.BlockHashes {
		// cache already exists, add engine info and continue
		if existingHash, exists := proxyHashMap[blockHash]; exists {
			newPrefixStore = append(newPrefixStore, struct {
				hashValue uint64
				engineIp  string
			}{existingHash, event.EngineIp})
			continue
		}
		// if not exists, compute hash
		hashValue := p.computeHash(parentHash, event.TokenIds[i*p.blockSize:(i+1)*p.blockSize])
		parentHash = hashValue

		proxyHashMap[blockHash] = hashValue
		slog.Debug("----------!!!!!!!!!!!----------", "blockHash", blockHash, "hashValue", hashValue)

		newPrefixStore = append(newPrefixStore, struct {
			hashValue uint64
			engineIp  string
		}{
			hashValue: hashValue,
			engineIp:  event.EngineIp,
		})

	}
	if len(newPrefixStore) > 0 {
		contextData.prefixMu.Lock()
		defer contextData.prefixMu.Unlock()

		prefixStore := contextData.prefixStore
		for _, newPrefix := range newPrefixStore {
			slog.Info("show new prefix data", "newPrefix", newPrefix)
			p.addNewPrefixStore(prefixStore, newPrefix.hashValue, newPrefix.engineIp)
		}
	}
	p.debugPrefixCacheTable()
	p.debugStoreEvent(event)
	return nil
}
```
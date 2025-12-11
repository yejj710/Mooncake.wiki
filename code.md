handler.go
```
//go:build zmq

package kvevent

import (
	"context"
	"encoding/binary"
	"fmt"
	"time"

	"log/slog"

	"conductor/zmq"
	"conductor/common"
)

// staticEventHandler adapts the generic EventHandler interface for StaticManager.
// It is instantiated in static_manager.go but implemented here to keep files clean.
type staticEventHandler struct {
	manager   *StaticManager
	svcName   string
	modelName string
	loraID    int64
}

func (h *staticEventHandler) HandleEvent(event zmq.KVEvent) error {
	// 1. Lifecycle check
	h.manager.mu.RLock()
	if h.manager.stopped {
		h.manager.mu.RUnlock()
		return fmt.Errorf("manager stopped")
	}
	h.manager.mu.RUnlock()

	// 2. Create context for processing
	ctx, cancel := context.WithTimeout(h.manager.ctx, 10*time.Second)
	defer cancel()


	slog.Info("Successfully")

	// 4. Dispatch event
	// The decodes messages into specific event types (BlockStored/Removed).
	switch e := event.(type) {
	case *zmq.BlockStoredEvent:
		slog.Info("[%s] BlockStored: %d blocks", h.svcName, len(e.BlockHashes))
		return h.handleBlockStored(ctx, e)
	case *zmq.BlockRemovedEvent:
		slog.Info("[%s] BlockRemoved: %d blocks", h.svcName, len(e.BlockHashes))
		return h.handleBlockRemoved(ctx, e)

	default:
		slog.Warn("Unknown event type: %T", event)
		return nil
	}
}

func (h *staticEventHandler) handleBlockStored(ctx context.Context, event *zmq.BlockStoredEvent) error {

	// Convert to conductor event
	syncEvent := common.StoredEvent{
		BlockHashes:     event.BlockHashes,
		ModelName:       h.modelName,
		LoraID:          h.loraID,
		EngineIp:       h.svcName,
		ParentBlockHash: event.ParentBlockHash,
		TokenIds:        event.TokenIDs,
	}
	indexer := h.manager.getIndexer()
	er := indexer.ProcessStoreEvent(syncEvent)
	if er != nil {
		slog.Error("process store event failed.")
	}

	slog.Debug("Sync event generated (not sent)",
		"model", syncEvent.ModelName,
		"lora_id", syncEvent.LoraID,
	)

	return nil
}

func (h *staticEventHandler) handleBlockRemoved(ctx context.Context, event *zmq.BlockRemovedEvent) error {

	// Convert to sync event
	syncEvent := common.RemovedEvent{
		BlockHashes: event.BlockHashes,
		ModelName:   h.modelName,
		LoraID:      h.loraID,
		SourcePod:   h.svcName,
	}

	slog.Debug("Sync event generated (not sent)",
		"model", syncEvent.ModelName,
		"lora_id", syncEvent.LoraID,
	)

	return nil
}

func convertTokenIDs(tokenIDs [][]int32) [][]byte {
	result := make([][]byte, len(tokenIDs))
	for i, ids := range tokenIDs {
		result[i] = tokenIDsToBytes(ids)
	}
	return result
}

func tokenIDsToBytes(tokenIDs []int32) []byte {
	bytes := make([]byte, len(tokenIDs)*4)
	for i, id := range tokenIDs {
		binary.BigEndian.PutUint32(bytes[i*4:], uint32(id))
	}
	return bytes
}
```
manager.go
```
//go:build zmq

package kvevent

import (
	"context"
	"fmt"
	"sync"
	"time"
	"log/slog"
	"net/http"
	"encoding/json"

	"conductor/common"
	"conductor/zmq"
	"conductor/prefixindex"
)


type StaticManager struct {
	// Dependencies
	indexer *prefixindex.PrefixCacheTable

	// Configuration
	services []common.ServiceConfig

	// Subscriber management
	// Using utils.SyncMap for type safety with Generics
	subscribers common.SyncMap[string, *zmq.StaticZMQClient]

	// Lifecycle management
	ctx     context.Context
	cancel  context.CancelFunc
	mu      sync.RWMutex
	stopped bool
}

func NewStaticManager(
	services []common.ServiceConfig,
	indexer  *prefixindex.PrefixCacheTable,
) *StaticManager {
	ctx, cancel := context.WithCancel(context.Background())
	return &StaticManager{
		services:     services,
		indexer:      indexer,
		ctx:          ctx,
		cancel:       cancel,
	}
}

// Start initializes the manager and establishes subscriptions for all configured services.
func (m *StaticManager) Start() error {
	slog.Info("Starting Static KV Event Manager...")

	// 2. Subscribe to all services concurrently
	var wg sync.WaitGroup
	errChan := make(chan error, len(m.services))

	for _, svc := range m.services {
		wg.Add(1)
		go func(service common.ServiceConfig) {
			defer wg.Done()
			if err := m.subscribeToService(service); err != nil {
				slog.Error("Failed to initiate subscription",
					"service_type", service.Type,
					"service_name", service.Name,
					"service_ip", service.IP,
					"error", err,
				)
				errChan <- fmt.Errorf("failed to subscribe to %s: %w", service.Name, err)
			}
		}(svc)
	}

	wg.Wait()
	close(errChan)


	failureCount := len(errChan)
	successCount := len(m.services) - failureCount
	slog.Info("Static KV Event Manager started. Subscriptions",
		"success", successCount,
		"failed", failureCount,
	)
	// TODO 

	return nil
}

// Stop gracefully shuts down the manager and all subscriptions.
func (m *StaticManager) Stop() {
	m.mu.Lock()
	if m.stopped {
		m.mu.Unlock()
		return
	}
	m.stopped = true
	m.mu.Unlock()

	slog.Info("Stopping Static KV Event Manager")

	// 1. Cancel context
	m.cancel()

	// 2. Stop all ZMQ clients
	m.subscribers.Range(func(key string, client *zmq.StaticZMQClient) bool {
		client.Stop()
		slog.Info("Stopped subscription",
			"service_key", key,
		)
		return true
	})
}

// subscribeToService establishes a ZMQ subscription for a single service.
func (m *StaticManager) subscribeToService(svc common.ServiceConfig) error {
	if _, exists := m.subscribers.Load(svc.Name); exists {
		return nil
	}

	// Create handler instance directly.
	// The implementation of staticEventHandler is in static_handler.go
	handler := &staticEventHandler{
		manager:   m,
		svcName:   svc.Name,
		modelName: svc.ModelName,
		loraID:    svc.LoraID,
	}

	// Configure ZMQ Client
	zmqConfig := &zmq.ZMQClientConfig{
		PodKey:         svc.Name,
		PodIP:          svc.IP,
		PubPort:        svc.Port,
		ModelName:      svc.ModelName,
		PollTimeout:    100 * time.Millisecond,
		ReplayTimeout:  5 * time.Second,
		ReconnectDelay: 1 * time.Second,
		RouterPort:     svc.Port + 1,
	}

	// Create and start client
	client := zmq.NewStaticZMQClient(zmqConfig, handler)
	if err := client.Start(); err != nil {
		return fmt.Errorf("failed to start ZMQ client: %w", err)
	}

	m.subscribers.Store(svc.Name, client)
	slog.Info("Successfully subscribed to service",
		"service_type", svc.Type,
		"service_name", svc.Name,
		"service_ip", svc.IP,
		"service_port", svc.Port,
	)

	return nil
}

func (m *StaticManager) getIndexer() *prefixindex.PrefixCacheTable {
	return m.indexer
}

// TODO 初始化一个http server bind一个端口  endpoint 可以使用/cache
func (m *StaticManager) StartHTTPServer(port string) {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		// 构造要返回的字典
		response := map[string]interface{}{
			"message": "Hello from Go HTTP server",
			"status":  "ok",
		}

		// 设置 Content-Type 为 application/json
		w.Header().Set("Content-Type", "application/json")

		// 序列化并写回响应
		if err := json.NewEncoder(w).Encode(response); err != nil {
			http.Error(w, "Internal Server Error", http.StatusInternalServerError)
			return
		}
	})

	slog.Info("Server listening on port", "port", port)
	if err := http.ListenAndServe(":"+port, nil); err != nil {
		slog.Error("Failed to start server:", "err", err)
	}
}

```

indexer.go
```
package prefixindex

import (
	"encoding/binary"
	"fmt"
	"log/slog"
	"math/rand"
	"sync"
	"sync/atomic"
	"time"

	"github.com/cespare/xxhash/v2"
	"conductor/common"
)

var (
	gatewayType        = common.LoadEnv("GATEWAY_TYPE", "None")
	conductorBlockSize = common.LoadIntEnv("CONDUCTOR_BLOCK_SIZE", 128)
	noneHash           = common.LoadIntEnv("NONE_HASH", 1234)
)

type ModelContext struct {
	ModelName string
	LoraID    int64 // -1 represents no LoRA adapter
}

type EngineInfo struct {
	LastAccessTime atomic.Int64
	EngineIp       string
}

type HashMapStore struct {
	// conductor prefixHash -> engine ip -> engineInfo list
	// TODO 这里需要进行简化，将 map[string]EngineInfo标记为一个单独的Type类型
	prefixMap map[uint64]map[string]*EngineInfo

	createTime    time.Time
	lastAccess    atomic.Int64
	totalPrefixes int64
}

type ContextData struct {
	prefixMu  sync.RWMutex
	hashmapMu sync.RWMutex

	// Data structures
	prefixStore      *HashMapStore
	proxyHashMapping map[int64]uint64 // engine block hash → proxy prefix hash
}

type PrefixCacheTable struct {
	contextMap sync.Map // ModelContext → *ContextData

	// Global configuration
	seed      uint64
	blockSize int

	// Global state
	contextCount atomic.Int32
}

func NewPrefixCacheTable() *PrefixCacheTable {
	// 初始化seed用于conductor first blockhash
	r := rand.New(rand.NewSource(time.Now().Unix()))
	seed := r.Uint64()

	slog.Info("mooncake-conductor prefix_hash_table_configurations",
		"block_size", conductorBlockSize,
		"seed", seed)

	p := &PrefixCacheTable{
		seed:      seed,
		blockSize: conductorBlockSize,
	}

	return p
}

func (p *PrefixCacheTable) getContextData(modelName string, loraID int64) *ContextData {
	ctx := ModelContext{
		ModelName: modelName,
		LoraID:    loraID,
	}
	value, exists := p.contextMap.Load(ctx)
	if exists {
		return value.(*ContextData)
	}
	newContextData := &ContextData{
		prefixStore: &HashMapStore{
			prefixMap:     make(map[uint64]map[string]*EngineInfo),
			createTime:    time.Now(),
			totalPrefixes: 0,
		},
		proxyHashMapping: make(map[int64]uint64),
	}
	newContextData.prefixStore.lastAccess.Store(time.Now().Unix())
	p.contextMap.Store(ctx, newContextData)
	slog.Info("", "newContextData", newContextData)
	p.contextCount.Add(1)
	return newContextData
}

// TODO 封装restful api 给gateway/example-proxy调用，返回prefixMatchEngines
// remote tokenizer交给gateway/proxy 处理，这里只负责prefix match
func (p *PrefixCacheTable) ComputePrefixHash(tokenIds []int32) []uint64 {
	numBlocks := len(tokenIds) / p.blockSize
	prefixHashes := make([]uint64, 0, numBlocks)
	var parentHash uint64 = p.seed
	// 链式计算每个block的hash
	for i := 0; i < numBlocks; i++ {
		start := i * p.blockSize
		end := start + p.blockSize
		if end > len(tokenIds) {
			break
		}
		hashValue := p.computeHash(parentHash, tokenIds[start:end])
		prefixHashes = append(prefixHashes, hashValue)
		parentHash = hashValue
	}
	return prefixHashes
}

func (p *PrefixCacheTable) CacheHitCompute(modelName string, loraID int64, tokenIds []int32, candidateEngine map[string]struct{}) map[string]int {
	ctx := ModelContext{
		ModelName: modelName,
		LoraID:    loraID,
	}

	value, exists := p.contextMap.Load(ctx)
	if !exists {
		return map[string]int{}
	}

	prefixHashes := p.ComputePrefixHash(tokenIds)

	contextData := value.(*ContextData)
	contextData.prefixMu.RLock()
	defer contextData.prefixMu.RUnlock()
	prefixStore := contextData.prefixStore
	prefixMatchEngines := map[string]int{}

	for i, prefixHash := range prefixHashes {
		engineInfos, exists := prefixStore.prefixMap[prefixHash]
		if !exists || len(engineInfos) == 0 {
			break
		}

		prefixMatchPercent := (i + 1) * 100 / len(prefixHashes)

		hasOneEngineMatch := false
		for engineIp := range engineInfos {
			if _, inCandidate := candidateEngine[engineIp]; inCandidate {
				prefixMatchEngines[engineIp] = prefixMatchPercent
				hasOneEngineMatch = true
			}
		}
		if !hasOneEngineMatch {
			break
		}
	}

	prefixStore.lastAccess.Store(time.Now().Unix())

	return prefixMatchEngines
}

func (p *PrefixCacheTable) ProcessStoreEvent(event common.StoredEvent) error {
	if len(event.BlockHashes) == 0 {
		return nil
	}
	if len(event.BlockHashes)*p.blockSize != len(event.TokenIds) {
		return fmt.Errorf("block hashes and tokens length mismatch")
	}
	slog.Info("-------yjj-------:  in process store event")

	contextData := p.getContextData(event.ModelName, event.LoraID)

	contextData.hashmapMu.Lock()
	defer contextData.hashmapMu.Unlock()
	proxyHashMap := contextData.proxyHashMapping
	newPrefixStore := make([]struct {
		hashValue uint64
		engineIp  string
	}, 0)

	// 参考aibrix和dynamo 使用xxhash  64bit计算更快
	var parentHash uint64 = p.seed
	if event.ParentBlockHash != nil {
		if pbh, exists := proxyHashMap[*event.ParentBlockHash]; exists {
			parentHash = pbh
		}
	}

	for i, blockHash := range event.BlockHashes {
		// cache已存在，增加持有该cache engine信息
		// engine blockhash 使用int64
		if existingHash, exists := proxyHashMap[blockHash]; exists {
			newPrefixStore = append(newPrefixStore, struct {
				hashValue uint64
				engineIp  string
			}{existingHash, event.EngineIp})
			continue
		}
		hashValue := p.computeHash(parentHash, event.TokenIds[i:i+p.blockSize])
		// TODO aibrix中每个block都是直接连接的seed控制的parent
		// 当前使用了传统的链式hash实现，后续可以优化cachehit计算耗时
		parentHash = hashValue

		proxyHashMap[blockHash] = hashValue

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
			p.addNewPrefixStore(prefixStore, newPrefix.hashValue, newPrefix.engineIp)
		}
	}
	p.debugPrefixCacheTable()
	return nil
}

func (p *PrefixCacheTable) ProcessRemoveEvent(event common.RemovedEvent) error {
	// TODO 处理remove event
	return nil
}

func (p *PrefixCacheTable) computeHash(parentHash uint64, blockTokenIDs []int32) uint64 {
	digest := xxhash.NewWithSeed(p.seed)
	var parentHashBytes [8]byte
	binary.LittleEndian.PutUint64(parentHashBytes[:], parentHash)
	_, _ = digest.Write(parentHashBytes[:])

	var tokenIDsBytes [8]byte
	for _, tokenID := range blockTokenIDs {
		binary.LittleEndian.PutUint32(tokenIDsBytes[:], uint32(tokenID))
		_, _ = digest.Write(tokenIDsBytes[:])
	}
	return digest.Sum64()
}

// aibrix在每次调度成功后，会将未命中的blockhash直接通过AddPrefix
// 添加到prefixMap中  当前我们的设计中，只有kv event才可以刷新prefixMap
func (p *PrefixCacheTable) addNewPrefixStore(prefixStore *HashMapStore, hashValue uint64, engineIp string) {
	now := time.Now().Unix()
	slog.Info( "", "hashValue", hashValue,
	         "engineIp", engineIp)
	if prefixStore.prefixMap[hashValue] == nil {
        prefixStore.prefixMap[hashValue] = make(map[string]*EngineInfo)
        prefixStore.totalPrefixes++
	}
	engines := prefixStore.prefixMap[hashValue]
	slog.Info( "", "prefixMap", prefixStore.prefixMap)

	slog.Info("", "engines", engines)

	if engineInfo, exists := engines[engineIp]; exists {
		engineInfo.LastAccessTime.Store(now)
	} else {
		engines[engineIp] = &EngineInfo{
			EngineIp: engineIp,
		}
		engines[engineIp].LastAccessTime.Store(now)
	}
}


func (p *PrefixCacheTable) debugPrefixCacheTable() {
	slog.Info("---------------------show PrefixCacheTable--------------------")
	slog.Info("", "seed: ", p.seed, "blockSize:", p.blockSize)
	slog.Info("", "contextCount: ", p.contextCount)
	p.contextMap.Range(func(key, value interface{}) bool {
		ctx := key.(ModelContext)
		ctxdata := p.getContextData(ctx.ModelName, ctx.LoraID)
		slog.Info("-----modelcontext-----", "ModelName: ", ctx.ModelName, "LoraID:", ctx.LoraID)
		slog.Info("", "proxyHashMapping: ", ctxdata.proxyHashMapping)
		prefixstore := ctxdata.prefixStore
		slog.Info("-----prfixstore-----", "totalPrefixes: ", prefixstore.totalPrefixes, "lastAccess:", prefixstore.lastAccess)
		for engip := range prefixstore.prefixMap {
			slog.Info("----prefixMap----", "EngineIp", engip)
		}
		return true
	})
	slog.Info("---------------------end show PrefixCacheTable--------------------")
}
```
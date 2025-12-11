sync map.go


package common

import (
	"sync"
	"sync/atomic"
)

type SyncMap[K any, V any] struct {
	m   sync.Map
	len atomic.Int32
}

func (sm *SyncMap[K, V]) Delete(key K) {
	sm.LoadAndDelete(key)
}

func (sm *SyncMap[K, V]) Load(key K) (typedVal V, ok bool) {
	value, ok := sm.m.Load(key)
	if ok {
		typedVal = value.(V)
	}
	return
}

func (sm *SyncMap[K, V]) LoadAndDelete(key K) (typedVal V, loaded bool) {
	value, loaded := sm.m.LoadAndDelete(key)
	if loaded {
		typedVal = value.(V)
		sm.len.Add(-1)
	}
	return
}

func (sm *SyncMap[K, V]) LoadOrStore(key K, value V) (V, bool) {
	actual, loaded := sm.m.LoadOrStore(key, value)
	if !loaded {
		sm.len.Add(1)
	}
	return actual.(V), loaded
}

func (sm *SyncMap[K, V]) Range(f func(key K, value V) bool) {
	sm.m.Range(func(key, value any) bool {
		return f(key.(K), value.(V))
	})
}

func (sm *SyncMap[K, V]) Keys() []K {
	k := make([]K, 0, sm.Len())
	sm.m.Range(func(key, value any) bool {
		k = append(k, key.(K))
		return true
	})
	return k
}

func (sm *SyncMap[K, V]) Values() []V {
	v := make([]V, 0, sm.Len())
	sm.m.Range(func(key, value any) bool {
		v = append(v, value.(V))
		return true
	})
	return v
}

func (sm *SyncMap[K, V]) Store(key K, value V) {
	sm.Swap(key, value)
}

func (sm *SyncMap[K, V]) CompareAndDelete(key K, old V) (deleted bool) {
	if deleted = sm.m.CompareAndDelete(key, old); deleted {
		sm.len.Add(-1)
	}
	return
}

func (sm *SyncMap[K, V]) CompareAndSwap(key K, old V, new V) bool {
	return sm.m.CompareAndSwap(key, old, new)
}

func (sm *SyncMap[K, V]) Swap(key K, value V) (V, bool) {
	old, loaded := sm.m.Swap(key, value)
	if !loaded {
		var ret V
		sm.len.Add(1)
		return ret, loaded
	}
	return old.(V), loaded
}

func (sm *SyncMap[K, V]) Len() int {
	return int(sm.len.Load())
}
-------------
types.go
package common


const (
	ServiceTypeVLLM     string = "vLLM"
	ServiceTypeMooncake string = "Mooncake"
)

type ServiceConfig struct {
	Name      string      // Unique identifier (e.g., "vllm-worker-0")
	IP        string      // Service IP address
	Port      int         // ZMQ publisher port (e.g., 5557)
	Type      string // Service type (vLLM/Mooncake)
	ModelName string      // Model name hosted by the service
	LoraID    int64       // LoRA ID (-1 if not applicable)
}

type StoredEvent struct {
	BlockHashes     []int64
	ModelName       string
	LoraID          int64
	EngineIp       string
	ParentBlockHash *int64
	TokenIds          []int32
}

type RemovedEvent struct {
	BlockHashes []int64
	ModelName   string
	LoraID      int64
	SourcePod   string
}
------------
utils.go

package common

import (
	"log"
	"os"
	"strconv"
	"strings"
)


func LoadEnv(envName, defaultEnv string) string {
	value := os.Getenv(envName)
	if value == "" {
		log.Println("environment variable %s is not set, using default value: %s", envName, defaultEnv)
		return defaultEnv
	}
	return value
}

func LoadIntEnv(envName string, defaultEnv int) int {
	value := os.Getenv(envName)
	trimmedValue := strings.TrimSpace(value)
	if value != "" {
		intValue, err := strconv.Atoi(value)
		if err != nil {
			log.Println("invalid value: %s", trimmedValue)
		} else {
			return intValue
		}
	}
	log.Println("environment variable %s is not set, using default value: %s", envName, defaultEnv)
	return defaultEnv
}
main.go
```

//go:build zmq

package main

import (
	"log/slog"
	"os"
	"os/signal"
	"syscall"


	"conductor/kvevent"
	"conductor/prefixindex"
	"conductor/common"
)

func main() {
	logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelDebug, // Enable Debug logs to see ZMQ details
	}))
	slog.SetDefault(logger)

	slog.Info("Starting KV Event Manager Demo...")

	services := []common.ServiceConfig{
		{
			Name:      "vllm-local",
			IP:        "127.0.0.1", // Assuming vLLM is running locally
			Port:      5557,        // Default vLLM ZMQ port
			Type:      common.ServiceTypeVLLM,
			ModelName: "qwen2.5-7b",
			LoraID:    -1,
		},
	}

	// 2. Initialize prefixindexer
	indexer := prefixindex.NewPrefixCacheTable()

	// 3. Create Manager
	manager := kvevent.NewStaticManager(services, indexer)

	if err := manager.StartHTTPServer("33333"); err != nil {
		slog.Error("Failed to start HTTP server", "err", err)
	}

	// 4. Start Manager
	if err := manager.Start(); err != nil {
		slog.Error("Failed to start manager", "error", err)
		os.Exit(1)
	}

	// 5. Wait for Signal (Graceful Shutdown)
	sigChan := make(chan os.Signal, 1)
	signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)

	slog.Info("Manager is running. Press Ctrl+C to stop.")
	<-sigChan

	// 6. Shutdown
	slog.Info("Shutting down...")
	manager.Stop()
	slog.Info("Bye!")
}

```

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
func (m *StaticManager) StartHTTPServer(port string) error {
	// 创建一个独立的 ServeMux（可选，但比全局 DefaultServeMux 更清晰）
	mux := http.NewServeMux()
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		response := map[string]interface{}{
			"message": "Hello from Go HTTP server",
			"status":  "ok",
		}
		w.Header().Set("Content-Type", "application/json")
		if err := json.NewEncoder(w).Encode(response); err != nil {
			slog.Error("Failed to encode response", "err", err)
			http.Error(w, "Internal Server Error", http.StatusInternalServerError)
			return
		}
	})

	server := &http.Server{
		Addr:    ":" + port,
		Handler: mux,
	}

	// 启动服务器在后台 goroutine
	var wg sync.WaitGroup
	wg.Add(1)
	go func() {
		defer wg.Done()
		slog.Info("HTTP server listening", "port", port)
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			slog.Error("HTTP server failed", "err", err)
		}
	}()

	// 启动一个 goroutine 监听 context 取消，用于优雅关闭
	go func() {
		<-m.ctx.Done()
		slog.Info("Shutting down HTTP server")
		// 5秒超时强制关闭
		shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		if err := server.Shutdown(shutdownCtx); err != nil {
			slog.Error("HTTP server shutdown error", "err", err)
			server.Close() // 强制关闭
		}
	}()

	return nil
}
```
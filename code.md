et.go
```
package zmq

import "time"


type EventType string

// Note on Token Representation:
// - vLLM sends token IDs as []int32 arrays
// - Gateway expects tokens as []byte for hashing
// - Conversion: Each int32 is encoded as 4 bytes in big-endian format
// - Example: []int32{1, 2} becomes []byte{0, 0, 0, 1, 0, 0, 0, 2}

const (
	// EventTypeBlockStored indicates that blocks have been stored in the KV cache
	EventTypeBlockStored EventType = "BlockStored"

	// EventTypeBlockRemoved indicates that blocks have been removed from the KV cache
	EventTypeBlockRemoved EventType = "BlockRemoved"

	// EventTypeAllCleared indicates that all blocks have been cleared from the cache
	EventTypeAllCleared EventType = "AllBlocksCleared"
)

type KVEvent interface {
	GetType() EventType
	GetTimestamp() time.Time
}

type BlockStoredEvent struct {
	Type            EventType `msgpack:"type"`
	Timestamp       time.Time `msgpack:"timestamp"`
	BlockHashes     []int64   `msgpack:"block_hashes"`
	TokenIDs        []int32   `msgpack:"token_ids"`                   // One array per block
	ParentBlockHash *int64    `msgpack:"parent_block_hash,omitempty"` // Parent hash for chaining
	ModelName       string    `msgpack:"model_name"`
	PodName         string    `msgpack:"-"` // Set by subscriber
	BlockSize       *int64
}

// GetType returns the event type
func (e *BlockStoredEvent) GetType() EventType {
	return e.Type
}

func (e *BlockStoredEvent) GetTimestamp() time.Time {
	return e.Timestamp
}

// BlockRemovedEvent represents blocks being removed from KV cache
type BlockRemovedEvent struct {
	Type        EventType `msgpack:"type"`
	Timestamp   time.Time `msgpack:"timestamp"`
	BlockHashes []int64   `msgpack:"block_hashes"`
	ModelName   string    `msgpack:"model_name"`
	PodName     string    `msgpack:"-"` // Set by subscriber
}

func (e *BlockRemovedEvent) GetType() EventType {
	return e.Type
}

func (e *BlockRemovedEvent) GetTimestamp() time.Time {
	return e.Timestamp
}

type AllBlocksClearedEvent struct {
	Type      EventType `msgpack:"type"`
	Timestamp time.Time `msgpack:"timestamp"`
	ModelName string    `msgpack:"model_name"`
	PodName   string    `msgpack:"-"` // Set by subscriber
}

func (e *AllBlocksClearedEvent) GetType() EventType {
	return e.Type
}

func (e *AllBlocksClearedEvent) GetTimestamp() time.Time {
	return e.Timestamp
}

type EventBatch struct {
	Events []KVEvent `msgpack:"events"`
}

```

md.go
```
package zmq

import (
	"fmt"
	"time"
	"log/slog"

	msgpack "github.com/shamaton/msgpack/v2"
)

// DecodeEventBatch decodes a MessagePack encoded event batch
func DecodeEventBatch(data []byte) (*EventBatch, error) {
	// 当前传入的data是[timestamp, events, status]

	var arr []interface{}

	if len(data) > 0 {
		slog.Info("First byte of payload", "hex", fmt.Sprintf("%02x", data[0]))
	}

	if err := msgpack.Unmarshal(data, &arr); err != nil {
		return nil, fmt.Errorf("failed to unmarshal event batch: %w", err)
	}

	if len(arr) != 3 {
        return nil, fmt.Errorf("expected 3-element array, got %d", len(arr))
    }

	for i, elem := range arr {
		slog.Info("Array element", "index", i, "type", fmt.Sprintf("%T", elem), "value", elem)
	}

    eventsRaw := map[string]interface{}{
        "timestamp": arr[0],
        "event":     arr[1],
        "status":    arr[2],
    }

	eventRaw, ok := eventsRaw["event"].([]interface{})
	if !ok || len(eventsRaw) == 0 {
		return nil, fmt.Errorf("invalid event structure: expected non-empty []interface{}")
	}

	batch := &EventBatch{
		Events: make([]KVEvent, 0, len(eventRaw)),
	}

	for i, subeventRaw := range eventRaw {
		event, ok := subeventRaw.([]interface{})
		if !ok {
			return nil, fmt.Errorf("subeventRaw is not a slice: %T", subeventRaw)
		}
		res, err := parseEvent(event, eventsRaw["timestamp"])
		if err != nil {
			return nil, fmt.Errorf("failed to parse event at index %d: %w", i, err)
		}
		
		batch.Events = append(batch.Events, res)
	}

	return batch, nil
}


// parseEvent parses a single event from raw data
func parseEvent(raw interface{}, timestamp interface{}) (KVEvent, error) {
	// Handle both map[string]interface{} and map[interface{}]interface{}
	
	subevent, ok := raw.([]interface{})
	if !ok {
		fmt.Errorf("subevent is not a slice: %T", subevent)
	}

	eventType, ok := subevent[0].(string)
	if !ok {
		fmt.Errorf("missing event type")
	}
	
	// slog.Info("Raw eventType bytes:", "bytes", eventType)
	// slog.Info("Raw eventType bytes:", "bytes", eventType)
	// fmt.Printf("Raw eventType bytes: %s\n", eventType)

	switch EventType(eventType) {
	case EventTypeBlockStored:
		return parseBlockStoredEvent(subevent, timestamp)
	case EventTypeBlockRemoved:
		return parseBlockRemovedEvent(subevent, timestamp)
	case EventTypeAllCleared:
		return parseAllBlocksClearedEvent(subevent, timestamp)
	default:
		return nil, fmt.Errorf("unknown event type: %s", eventType)
	}
}

// // parseBlockStoredEvent parses a BlockStoredEvent from raw data
func parseBlockStoredEvent(data []interface{}, timestamp interface{}) (*BlockStoredEvent, error) {
	event := &BlockStoredEvent{
		Type: EventTypeBlockStored,
	}

	slog.Info("succcesss parseBlockStoredEvent")
	for i, elem := range data {
		slog.Info("Array element", "index", i, "type", fmt.Sprintf("%T", elem), "value", elem)
	}

	slog.Info("Raw eventType bytes:", "timestamp", timestamp)
	// Parse timestamp
	if ts, err := parseTimestamp(timestamp); err == nil {
		slog.Info("timestamp:", "timestamp", ts)
		event.Timestamp = ts
	} else {
		return nil, fmt.Errorf("failed to parse timestamp: %w", err)
	}

	// Parse model name
	// if modelName, ok := data["model_name"].(string); ok {
	// 	event.ModelName = modelName
	// } else {
	// 	return nil, fmt.Errorf("missing or invalid model_name")
	// }

	// // Parse block hashes
	if hashes, err := parseInt64Array(data[1]); err == nil {
		slog.Info("BlockHashes:", "BlockHashes", hashes)
		event.BlockHashes = hashes
	} else {
		return nil, fmt.Errorf("failed to parse block_hashes: %w", err)
	}

	// // Parse token IDs (array of arrays)
	if tokenIDsRaw, ok := data[3].([]interface{}); ok {
		tokens, err := parseInt32Array(tokenIDsRaw)
		if err != nil {
			return nil, fmt.Errorf("failed to parse token_ids at index %w", err)
		}
		event.TokenIDs = tokens
		slog.Info("TokenIDs:", "TokenIDs", event.TokenIDs)
	} else {
		return nil, fmt.Errorf("missing or invalid token_ids")
	}


	var parentHashInt64 int64
	if data[2] == nil{
		parentHashInt64 = -1
	} else {
		hash, err := parseInt64(data[2])
		if err != nil {
			return nil, fmt.Errorf("failed to parse parent_block_hash: %w", err)
		}
		parentHashInt64 = hash
	}
	event.ParentBlockHash = &parentHashInt64


	if blocksize, err := parseInt64(data[4]); err == nil {
		event.BlockSize = &blocksize
	} else {
		return nil, fmt.Errorf("failed to parse field at index 4 as integer: %w", err)
	}
	


	return event, nil
}


// // parseBlockRemovedEvent parses a BlockRemovedEvent from raw data
func parseBlockRemovedEvent(data []interface{}, timestamp interface{}) (*BlockRemovedEvent, error) {
	event := &BlockRemovedEvent{
		Type: EventTypeBlockRemoved,
	}

	if ts, err := parseTimestamp(timestamp); err == nil {
		slog.Info("timestamp:", "timestamp", ts)
		event.Timestamp = ts
	} else {
		return nil, fmt.Errorf("failed to parse timestamp: %w", err)
	}

	if hashes, err := parseInt64Array(data[1]); err == nil {
		slog.Info("BlockHashes:", "BlockHashes", hashes)
		event.BlockHashes = hashes
	} else {
		return nil, fmt.Errorf("failed to parse block_hashes: %w", err)
	}


	return event, nil
}


// // parseAllBlocksClearedEvent parses an AllBlocksClearedEvent from raw data
func parseAllBlocksClearedEvent(data []interface{}, timestamp interface{}) (*AllBlocksClearedEvent, error) {
	event := &AllBlocksClearedEvent{
		Type: EventTypeAllCleared,
	}

	if ts, err := parseTimestamp(timestamp); err == nil {
		slog.Info("timestamp:", "timestamp", ts)
		event.Timestamp = ts
	} else {
		return nil, fmt.Errorf("failed to parse timestamp: %w", err)
	}

	return event, nil
}


// // Helper functions for parsing common types
func parseTimestamp(v interface{}) (time.Time, error) {
	switch t := v.(type) {
	case time.Time:
		return t, nil
	case int64:
		// Unix timestamp in seconds
		return time.Unix(t, 0).UTC(), nil
	case int:
		// Unix timestamp in seconds
		return time.Unix(int64(t), 0).UTC(), nil
	case int32:
		// Unix timestamp in seconds
		return time.Unix(int64(t), 0).UTC(), nil
	case uint32:
		// Unix timestamp in seconds
		return time.Unix(int64(t), 0).UTC(), nil
	case uint64:
		// Unix timestamp in seconds
		return time.Unix(int64(t), 0).UTC(), nil
	case float64:
		// Unix timestamp with fractional seconds
		sec := int64(t)
		nsec := int64((t - float64(sec)) * 1e9)
		return time.Unix(sec, nsec).UTC().Truncate(time.Microsecond), nil
	case float32:
		// Unix timestamp with fractional seconds
		f64 := float64(t)
		sec := int64(f64)
		nsec := int64((f64 - float64(sec)) * 1e9)
		return time.Unix(sec, nsec).UTC().Truncate(time.Microsecond), nil
	case string:
		// Try to parse RFC3339 format
		return time.Parse(time.RFC3339, t)
	default:
		return time.Time{}, fmt.Errorf("unsupported timestamp type: %T", v)
	}
}


func parseInt64(v interface{}) (int64, error) {
	switch n := v.(type) {
	case int64:
		return n, nil
	case int:
		return int64(n), nil
	case int32:
		return int64(n), nil
	case int16:
		return int64(n), nil
	case int8:
		return int64(n), nil
	case uint:
		return int64(n), nil
	case uint64:
		return int64(n), nil
	case uint32:
		return int64(n), nil
	case uint16:
		return int64(n), nil
	case uint8:
		return int64(n), nil
	case float64:
		return int64(n), nil
	case float32:
		return int64(n), nil
	default:
		return 0, fmt.Errorf("unsupported int64 type: %T", v)
	}
}


func parseInt64Array(v interface{}) ([]int64, error) {
	arr, ok := v.([]interface{})
	if !ok {
		return nil, fmt.Errorf("expected array, got %T", v)
	}

	result := make([]int64, 0, len(arr))
	for i, item := range arr {
		val, err := parseInt64(item)
		if err != nil {
			return nil, fmt.Errorf("failed to parse element at index %d: %w", i, err)
		}
		result = append(result, val)
	}
	return result, nil
}


func parseInt32Array(v interface{}) ([]int32, error) {
	arr, ok := v.([]interface{})
	if !ok {
		return nil, fmt.Errorf("expected array, got %T", v)
	}

	result := make([]int32, 0, len(arr))
	for i, item := range arr {
		switch n := item.(type) {
		case int32:
			result = append(result, n)
		case int:
			result = append(result, int32(n))
		case int64:
			result = append(result, int32(n))
		case int16:
			result = append(result, int32(n))
		case int8:
			result = append(result, int32(n))
		case uint:
			result = append(result, int32(n))
		case uint64:
			result = append(result, int32(n))
		case uint32:
			result = append(result, int32(n))
		case uint16:
			result = append(result, int32(n))
		case uint8:
			result = append(result, int32(n))
		case float64:
			result = append(result, int32(n))
		case float32:
			result = append(result, int32(n))
		default:
			return nil, fmt.Errorf("unsupported int32 type at index %d: %T", i, item)
		}
	}
	return result, nil
}

```

ty.go
```
package zmq

import (
	"fmt"
	"net"
	"time"
)

// EventHandler processes received KV events
type EventHandler interface {
	HandleEvent(event KVEvent) error
}

// ZMQClientConfig contains configuration for the ZMQ client
type ZMQClientConfig struct {
	PodKey         string
	PodIP          string
	ModelName      string
	PubPort        int
	RouterPort     int
	PollTimeout    time.Duration
	ReplayTimeout  time.Duration
	ReconnectDelay time.Duration
}

// Constants for ZMQ client configuration
const (
	// Default ZMQ ports
	DefaultPubPort    = 5557
	DefaultRouterPort = 5558

	// Timeouts and intervals
	DefaultPollTimeout       = 100 * time.Millisecond
	DefaultReplayTimeout     = 5 * time.Second
	DefaultReconnectInterval = 1 * time.Second
	MaxReconnectInterval     = 30 * time.Second
	ReconnectBackoffFactor   = 2.0

	// Buffer sizes
	EventChannelBufferSize = 1000
)

// DefaultZMQClientConfig returns a default configuration
func DefaultZMQClientConfig(podKey, podIP, modelName string) *ZMQClientConfig {
	return &ZMQClientConfig{
		PodKey:         podKey,
		PodIP:          podIP,
		ModelName:      modelName,
		PubPort:        DefaultPubPort,
		RouterPort:     DefaultRouterPort,
		PollTimeout:    DefaultPollTimeout,
		ReplayTimeout:  DefaultReplayTimeout,
		ReconnectDelay: DefaultReconnectInterval,
	}
}

// ValidateConfig validates the ZMQ client configuration
func ValidateConfig(config *ZMQClientConfig) error {
	if config.PodIP == "" {
		return fmt.Errorf("pod IP is required")
	}

	// Validate IP address format
	if ip := net.ParseIP(config.PodIP); ip == nil {
		return fmt.Errorf("invalid IP address: %s", config.PodIP)
	}

	// Validate port ranges
	if config.PubPort <= 0 || config.PubPort > 65535 {
		return fmt.Errorf("invalid publisher port: %d", config.PubPort)
	}

	if config.RouterPort <= 0 || config.RouterPort > 65535 {
		return fmt.Errorf("invalid router port: %d", config.RouterPort)
	}

	return nil
}

```

zc.go
```
//go:build zmq

package zmq

import (
	"context"
	"encoding/binary"
	"fmt"
	"log/slog"
	"sync"
	"time"

	zmq "github.com/pebbe/zmq4"
)

// StaticZMQClient is a simplified ZMQ client optimized for static service deployments.
type StaticZMQClient struct {
	config *ZMQClientConfig

	// ZMQ sockets
	subSocket    *zmq.Socket
	replaySocket *zmq.Socket

	// Event handler
	eventHandler EventHandler

	// State management
	mu             sync.RWMutex
	connected      bool
	lastSeq        int64
	reconnectDelay time.Duration

	// Lifecycle
	ctx    context.Context
	cancel context.CancelFunc
	wg     sync.WaitGroup
}

// NewStaticZMQClient creates a new client instance.
func NewStaticZMQClient(config *ZMQClientConfig, handler EventHandler) *StaticZMQClient {
	ctx, cancel := context.WithCancel(context.Background())
	return &StaticZMQClient{
		config:         config,
		eventHandler:   handler,
		lastSeq:        -1,
		reconnectDelay: config.ReconnectDelay,
		ctx:            ctx,
		cancel:         cancel,
	}
}

// Start initiates the connection and background event consumption loop.
func (c *StaticZMQClient) Start() error {
	// Attempt initial connection
	if err := c.Connect(); err != nil {
		return fmt.Errorf("initial connection failed: %w", err)
	}

	c.wg.Add(1)
	go c.loop()

	slog.Info("Static ZMQ client started", "service", c.config.PodKey)
	return nil
}

// Stop gracefully shuts down the client.
func (c *StaticZMQClient) Stop() {
	c.cancel()
	c.wg.Wait()

	c.mu.Lock()
	c.cleanupSockets()
	c.mu.Unlock()

	slog.Info("Static ZMQ client stopped", "service", c.config.PodKey)
}

// loop is the main background loop handling events and reconnections.
// Simplified: Fixed reconnect interval, single loop structure.
func (c *StaticZMQClient) loop() {
	defer c.wg.Done()

	for {
		// Check if we should stop
		select {
		case <-c.ctx.Done():
			return
		default:
		}

		// 1. If disconnected, wait for ticker then try to reconnect
		if !c.isConnected() {
			c.handleReconnect()
			continue
		}

		// 2. If connected, consume events
		if err := c.consume(); err != nil {
			slog.Error("Consumption error", "service", c.config.PodKey, "error", err)
			c.markDisconnected()
		}
	}
}

func (c *StaticZMQClient) handleReconnect() {
	slog.Info("Attempting to reconnect to %s after %v", c.config.PodKey, c.reconnectDelay)

	ticker := time.NewTicker(c.config.ReconnectDelay)
	defer ticker.Stop()

	select {
	case <-c.ctx.Done():
		return
	case <-ticker.C:
	}

	if err := c.Connect(); err != nil {
		slog.Error("Reconnect failed", "service", c.config.PodKey, "error", err)
	}

	// Reconnected! Request replay from last known sequence
	lastSeq := c.getLastSequence()
	if lastSeq >= 0 {
		slog.Info("Reconnected", "service", c.config.PodKey, "resuming_from", lastSeq+1)
		if err := c.requestReplay(lastSeq + 1); err != nil {
			slog.Warn("Failed to request replay after reconnect for %s: %v", c.config.PodKey, err)
		}
	}

}

// Connect establishes the ZMQ SUB and DEALER sockets.
func (c *StaticZMQClient) Connect() error {
	c.mu.Lock()
	defer c.mu.Unlock()

	if c.connected {
		return nil
	}

	// Ensure clean state
	c.cleanupSockets()

	// Create Sockets
	sock, err := zmq.NewSocket(zmq.SUB)
	if err != nil {
		return fmt.Errorf("create socket failed: %w", err)
	}

	if err := sock.SetIpv6(true); err != nil {
		_ = sock.Close()
		return fmt.Errorf("failed to enable IPv6 on socket: %w", err)
	}

	endpoint := formatZMQTCPEndpoint(c.config.PodIP, c.config.PubPort)
	if err := sock.Connect(endpoint); err != nil {
		_ = sock.Close()
		return fmt.Errorf("failed to connect to %s: %w", endpoint, err)
	}

	// Important: Subscribe to all topics
	if err := sock.SetSubscribe(""); err != nil {
		_ = sock.Close()
		return fmt.Errorf("failed to subscribe: %w", err)
	}

	replaySocket, err := zmq.NewSocket(zmq.DEALER)
	if err != nil {
		sock.Close()
		return fmt.Errorf("failed to create DEALER socket: %w", err)
	}

	c.subSocket = sock
	c.replaySocket = replaySocket
	c.connected = true

	slog.Info("Successfully connected to vLLM pod %s at %s", c.config.PodKey, c.config.PodIP)

	return nil
}

// consume reads and processes messages from the SUB socket.
func (c *StaticZMQClient) consume() error {
	c.mu.RLock()
	socket := c.subSocket
	c.mu.RUnlock()

	if socket == nil {
		return fmt.Errorf("socket is nil")
	}

	poller := zmq.NewPoller()
	poller.Add(socket, zmq.POLLIN)

	// Poll for data
	polled, err := poller.Poll(c.config.PollTimeout)
	if err != nil {
		return fmt.Errorf("poll error: %w", err)
	}
	if len(polled) == 0 {
		return nil // No data, continue loop
	}

	// Process message
	if err := c.processMessage(socket); err != nil {
		return fmt.Errorf("failed to process message: %w", err)
	}

	return nil

}

func (c *StaticZMQClient) processMessage(socket *zmq.Socket) error {

	if socket == nil {
		return fmt.Errorf("socket is nil")
	}

	// Read Frames: [Topic, Seq, Payload]
	topic, err := socket.RecvBytes(0)
	if err != nil {
		return err
	}
	seqBytes, err := socket.RecvBytes(0)
	if err != nil {
		return err
	}
	payload, err := socket.RecvBytes(0)
	if err != nil {
		return err
	}

	if len(seqBytes) != 8 {
		return fmt.Errorf("invalid sequence length")
	}
	seq := int64(binary.BigEndian.Uint64(seqBytes))

	c.mu.RLock()
	lastSeq := c.lastSeq
	c.mu.RUnlock()

	if lastSeq != -1 && seq > lastSeq+1 {
		slog.Warn("Event gap detected",
			"service", c.config.PodKey,
			"missed", seq-lastSeq-1,
			"last", lastSeq,
			"current", seq,
		)
		// Trigger replay for missed events?
		// Usually we just log warning here, or could auto-trigger requestReplay
	}

	// Update Sequence immediately to keep state fresh
	c.mu.Lock()
	c.lastSeq = seq
	c.mu.Unlock()

	// Decode & Handle
	batch, err := DecodeEventBatch(payload)
	if err != nil {
		return fmt.Errorf("decode failed: %w", err)
	}

	slog.Info("Get batch!!!!!!!!")

	for _, event := range batch.Events {
		// Inject Source Name
		switch e := event.(type) {
		case *BlockStoredEvent:
			e.PodName = c.config.PodKey
		case *BlockRemovedEvent:
			e.PodName = c.config.PodKey
		}

		if err := c.eventHandler.HandleEvent(event); err != nil {
			slog.Error("Handler error", "service", c.config.PodKey, "error", err)
		}
	}

	slog.Debug("Processed batch", "service", c.config.PodKey, "seq", seq, "topic", string(topic))
	return nil

}

func (c *StaticZMQClient) requestReplay(fromSeq int64) error {
	c.mu.RLock()
	socket := c.replaySocket
	c.mu.RUnlock()

	if socket == nil {
		return fmt.Errorf("replay socket is nil")
	}

	req := make([]byte, 8)
	binary.BigEndian.PutUint64(req, uint64(fromSeq))

	if _, err := socket.SendBytes(req, 0); err != nil {
		return fmt.Errorf("failed to send replay request: %w", err)
	}

	// Ideally, we should wait for an ACK here if the protocol supports it
	// For simplicity in static client, we fire and forget the request,
	// assuming the server will send the replayed events via the SUB channel (or DEALER response)
	// Original code read response from DEALER, let's keep that.

	_ = socket.SetRcvtimeo(c.config.ReplayTimeout)

	resp, err := socket.RecvBytes(0)
	if err != nil {
		return fmt.Errorf("failed to receive replay response: %w", err)
	}

	slog.Info("Replay requested", "service", c.config.PodKey, "from", fromSeq, "resp_len", len(resp))
	return nil
}

func (c *StaticZMQClient) cleanupSockets() {
	if c.subSocket != nil {
		c.subSocket.Close()
		c.subSocket = nil
	}
	if c.replaySocket != nil {
		c.replaySocket.Close()
		c.replaySocket = nil
	}
	c.connected = false
}

func (c *StaticZMQClient) markDisconnected() {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.connected = false
}

func (c *StaticZMQClient) isConnected() bool {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.connected
}

func (c *StaticZMQClient) getLastSequence() int64 {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.lastSeq
}

```
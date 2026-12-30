# Developer Guide

This document provides a technical overview of the project and highlights the most important packages and concepts.

## Overview

`access-log-exporter` is a high-performance Go application that acts as a Prometheus exporter for access logs. It receives log messages via syslog protocol, parses them according to configurable rules, and exposes the extracted metrics in Prometheus format.

### Key Features

- **High-throughput processing**: Concurrent worker architecture for processing thousands of log lines per second
- **Flexible configuration**: YAML-based configuration with support for multiple metric presets
- **Multiple metric types**: Support for Prometheus counters, gauges, and histograms
- **Label processing**: Advanced label extraction with regular expression replacements and user agent parsing
- **Upstream support**: Special handling for load balancer upstream servers
- **Memory efficient**: Uses sync.Pool for object reuse to minimize garbage collection pressure
- **Thread-safe**: Designed for concurrent access across multiple goroutines

## Architecture

The application follows a pipeline architecture with the following main components:

```
Syslog Server → Message Buffer → Worker Pool → Metric Processing → Prometheus Export
```

### Core Components

1. **Syslog Server** (`internal/syslog`): Receives and parses syslog messages
2. **Collector** (`internal/collector`): Manages worker pool and coordinates metric processing
3. **Metric Engine** (`internal/metric`): Processes log lines and updates Prometheus metrics
4. **Configuration** (`internal/config`): Handles YAML configuration and validation
5. **HTTP Server**: Exposes `/metrics` endpoint for Prometheus scraping

## How It Works

### 1. Startup and Initialization

The application starts by:

1. **Configuration Loading**: Reads YAML configuration file or environment variables
2. **Preset Selection**: Chooses the active metric preset from configuration
3. **Syslog Server Setup**: Creates UDP or Unix socket listener for syslog messages
4. **Metric Initialization**: Creates Prometheus metric collectors based on configuration
5. **Worker Pool**: Spawns concurrent workers (defaults to number of CPU cores)
6. **HTTP Server**: Starts web server for `/metrics` and `/health` endpoints

### 2. Message Flow

#### Syslog Reception
```go
// Syslog server receives messages on UDP/Unix socket
// Strips syslog headers and extracts the actual log message
// Sends cleaned message to buffered channel
```

The syslog component:
- Listens on UDP or Unix domain sockets
- Parses RFC 3164 (e.g., `<34>Oct 11 22:14:15 nginx: actual_log_message`) and RFC 5424 headers without regular expressions
- Strips the syslog header and keeps only the log message
- Reuses a single 64 KiB receive buffer; message payloads are copied into strings before entering the worker queue

#### Concurrent Processing
```go
// Multiple worker goroutines process messages concurrently
func (c *Collector) lineHandlerWorker(ctx context.Context, logger *slog.Logger, messageCh <-chan syslog.Message) {
    fields := make([]string, 0, 16) // reused per worker

    for msg := range messageCh {
        // Split message into fields (tab-separated) without allocating per line
        fields = splitLineFields(fields, msg.Line)

        // Process each configured metric
        for _, metric := range c.metrics {
            metric.Parse(fields)
        }
    }
}
```

Workers operate independently and process messages from a shared channel, providing high throughput through parallel processing.

When the message buffer is full, the syslog receiver blocks on the channel send and stops reading from the socket.
The kernel then drops datagrams silently. The `log_buffer_length` and `log_buffer_size` metrics show how close the
buffer is to that point, and `log_messages_received_total` makes a throughput drop visible.

#### Metric Processing
```go
// Each metric processes the log line according to its configuration
func (m *Metric) Parse(line []string) error {
    // 1. Validate line format and extract value
    // 2. Get labels map from sync.Pool (thread-safe reuse)
    // 3. Process each configured label
    // 4. Apply transformations (user agent parsing, regular expression replacements)
    // 5. Set metric value (counter, gauge, or histogram)
    // 6. Return labels map to pool
}
```

### 3. Configuration System

The configuration system supports:

#### Presets
```yaml
presets:
  nginx:
    metrics:
      - name: http_requests_total
        type: counter
        help: "Total HTTP requests"
        labels:
          - name: host
            lineIndex: 0
          - name: method
            lineIndex: 1
```

#### Metric Types
- **Counter**: Monotonically increasing values (request counts, error counts)
- **Gauge**: Values that can go up and down (response times, queue sizes)
- **Histogram**: Distribution of values (response time distributions)

#### Advanced Features
- **Math transformations**: Apply multiplication/division to metric values
- **Label replacements**: Use regular expression to transform label values
- **User agent parsing**: Extract browser family from user agent strings
- **Upstream handling**: Special support for load balancer upstream servers

### 4. Performance Optimizations

#### Memory Management
- **sync.Pool**: Reuses `prometheus.Labels` maps across goroutines to reduce allocations
- **Reusable receive buffer**: Syslog server uses one 64 KiB buffer for datagram reads instead of retaining a buffer per queued message
- **Pre-sized allocations**: Maps and slices are allocated with known capacity

#### Concurrency
- **Worker pool**: Parallel processing across multiple CPU cores
- **Thread-safe design**: All components designed for concurrent access
- **Channel-based communication**: Non-blocking message passing between components

#### Parsing Optimizations
- **Bounds check elimination**: Uses Go compiler hints to eliminate array bounds checks
- **Efficient string operations**: Uses `strings.IndexByte` for fast comma parsing
- **Regular expression optimization**: Only calls regular expression replacement when match is found

### 5. Key Packages

#### `internal/metric`
Core metric processing engine:
- `Parse()`: Main entry point for processing log lines
- `setMetric()`: Handles value parsing and Prometheus metric updates
- `labelValueReplacements()`: Applies regular expression transformations to labels
- Thread-safe design using sync.Pool for label map reuse

#### `internal/collector`
Manages the worker pool and coordinates metric processing:
- `lineHandlerWorkers()`: Creates concurrent worker goroutines
- `lineHandlerWorker()`: Individual worker that processes messages
- Implements Prometheus collector interface

#### `internal/syslog`
Handles syslog protocol reception:
- Supports UDP and Unix domain sockets
- Parses syslog format and extracts log messages
- Reuses a single 64 KiB receive buffer for high-performance message processing

#### `internal/config`
Configuration management and validation:
- YAML/JSON configuration parsing
- Environment variable support
- Configuration validation and defaults
- Support for multiple metric presets

### 6. Monitoring and Observability

The exporter includes built-in metrics:
- `log_messages_received_total`: Counter of messages taken from the buffer for processing
- `log_parse_errors_total`: Counter of parsing errors
- `log_last_received_timestamp_seconds`: Timestamp of last received message
- `log_buffer_size`: Capacity of the message buffer (`bufferSize`)
- `log_buffer_length`: Messages currently waiting in the buffer; a value near `log_buffer_size` means the receiver is about to block and the kernel will drop datagrams
- Standard Go runtime metrics (memory, GC, goroutines)
- Optional nginx stub_status metrics

### 7. Testing and Benchmarking

The project includes comprehensive benchmarks:
- `BenchmarkMetricParseSimple`: Tests basic metric parsing performance
- `BenchmarkMetricParseUserAgent`: Tests user agent parsing overhead
- `BenchmarkMetricParseUpstream`: Tests upstream processing performance

Performance targets:
- Zero allocations in the hot path for simple metrics
- Sub-microsecond processing time per log line
- Scales linearly with number of CPU cores

## Releases

[semrel](https://www.semrel.io/) creates releases from the commits on `main`. Its configuration is in `.semrel.yaml`, and the `semrel` job in `.github/workflows/ci.yaml` runs it on every push to `main` after the other jobs passed:

1. semrel calculates the next version and tags the commit. `feat` commits raise the minor version, `fix` commits raise the patch version, and `!` marks a breaking change that raises the major version. Other commits don't cause a release.
2. The job starts CI on the new tag. GoReleaser builds and publishes the release with the release notes from `.github/release.yml`.

If a tag exists but CI did not start on it, run the CI workflow on that tag by hand. The Create Tag workflow still creates tags by hand, for example for prereleases.

The major version is part of the Go module path. Before merging a breaking change, change the path in `go.mod`, all imports and `.goreleaser.yaml`.

## Development Workflow

See [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution rules and the checks to run before committing. Use `go test -bench=.` to measure performance.

The application is designed for high-throughput log processing environments where performance and memory efficiency are critical requirements.

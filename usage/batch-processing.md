# Batch Processing Guide

This guide explains the CodeChunking system's advanced batch processing architecture, priority queue system, and embedding generation workflow.

## Overview

The CodeChunking system uses a sophisticated batch processing architecture that enables efficient embedding generation at scale through:

- **Priority-based queue management** - Different processing priorities for different use cases
- **Adaptive batching** - Dynamic batch sizing based on workload characteristics
- **Multiple processing strategies** - Sequential and batch modes with intelligent fallback
- **Cost optimization** - Efficient API usage through strategic batching

## Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   API Request   │───▶│  Priority Queue  │───▶│  Batch Manager  │
│                 │    │                  │    │                 │
│ - Priority Set  │    │ - Realtime       │    │ - Smart Batching│
│ - Chunk Count   │    │ - Interactive    │    │ - Rate Limiting │
│ - Deadline      │    │ - Background     │    │ - Fallback      │
│                 │    │ - Batch          │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                                       │
                                                       ▼
                                            ┌────────────────────┐
                                            │  Embedding Engine  │
                                            │                    │
                                            │ - Gemini API       │
                                            │ - Sequential Mode  │
                                            │ - Error Handling   │
                                            │ - Retry Logic      │
                                            └────────────────────┘
```

## Priority System Deep Dive

### How Priorities Work

The priority system uses a multi-level queue architecture where jobs are processed based on their assigned priority level, queue position, and available capacity.

#### Queue Processing Algorithm

```python
def process_queues():
    while True:
        # Priority order: realtime > interactive > background > batch
        for priority in PRIORITY_ORDER:
            if can_process(priority):
                job = get_next_job(priority)
                if job:
                    process_batch(job, priority)
```

#### Priority Characteristics

| Priority | Queue Position | Processing Rate | Resource Allocation | SLA Target |
|----------|----------------|-----------------|--------------------|------------|
| **Realtime** | 1st | Immediate | 40% of capacity | < 100ms |
| **Interactive** | 2nd | Fast | 30% of capacity | < 1s |
| **Background** | 3rd | Standard | 20% of capacity | < 5s |
| **Batch** | 4th | Optimized | 10% of capacity | Best effort |

### Resource Allocation Strategy

The system dynamically allocates processing resources based on:

1. **Current queue depths** - Priorities with more waiting jobs get more capacity
2. **SLA compliance** - Realtime and interactive maintain strict latency targets
3. **Cost efficiency** - Background and batch maximize API usage efficiency
4. **System health** - Overall system performance impacts allocation ratios

#### Dynamic Resource Adjustment

```
High Load Scenario:
Realtime:    60% of capacity (maintain SLA)
Interactive: 25% of capacity (responsive)
Background:  10% of capacity (reduced)
Batch:        5% of capacity (minimal)

Low Load Scenario:
Realtime:    20% of capacity (reduced since minimal demand)
Interactive: 20% of capacity (maintain responsiveness)
Background:  30% of capacity (increased for efficiency)
Batch:       30% of capacity (maximum efficiency)
```

## Batching Mechanics

### Smart Batching Algorithm

The system uses an intelligent batching algorithm that considers multiple factors:

```go
type BatchDecision struct {
    MinSize      int           // Minimum chunks for this batch
    MaxSize      int           // Maximum chunks for this batch
    TargetSize   int           // Optimal size for efficiency
    WaitTime     time.Duration // Maximum wait time to fill batch
    Priority     PriorityLevel // Priority for this batch
}

func determineBatchSize(chunks []Chunk, priority PriorityLevel) BatchDecision {
    return BatchDecision{
        MinSize:    getMinPrioritySize(priority),
        MaxSize:    getMaxPrioritySize(priority),
        TargetSize: calculateOptimalSize(chunks, priority),
        WaitTime:   getWaitTime(priority),
        Priority:   priority,
    }
}
```

#### Batch Formation Rules

1. **Priority Constraints**: Each priority has min/max batch size limits
2. **Timeout Constraints**: Maximum wait time before processing partial batches
3. **Efficiency Targets**: Target batch sizes for optimal API usage
4. **Resource Limits**: Memory and processing capacity constraints
5. **SLA Requirements**: Latency targets for different priorities

### Batch Processing Flow

#### 1. Job Submission
```
API Request
├── Determine priority based on use case
├── Calculate chunk count
├── Estimate processing time
└── Submit to appropriate priority queue
```

#### 2. Batch Formation
```
Queue Manager
├── Monitor queue depth per priority
├── Check timeout constraints
├── Group chunks into batches
├── Validate batch size constraints
└── Submit to batch processor
```

#### 3. API Interaction
```
Batch Processor
├── Rate limiting management
├── API call preparation
├── Request submission
├── Response handling
└── Error recovery
```

#### 4. Result Distribution
```
Result Handler
├── Parse API response
├── Update chunk embeddings
├── Notify completion
└── Update metrics
```

## Processing Modes

### 1. Sequential Mode

**When used**: Small batches, test embeddings, or fallback from batch mode

**Characteristics**:
- Process chunks one by one
- Simple error handling
- Higher API cost per chunk
- Immediate feedback
- Lower memory usage

**Use Cases**:
```yaml
use_test_embeddings: true  # Sequential with synthetic embeddings
threshold_chunks: 5        # Small repositories
fallback_to_sequential: true # When batch processing fails
```

### 2. Batch Mode

**When used**: Normal production operations with sufficient chunks

**Characteristics**:
- Process multiple chunks together
- Lower API cost per chunk
- Efficient resource usage
- Complex error handling
- Higher memory requirements

**Batch API Integration**:
- Google Gemini Batches API for large-scale processing
- Asynchronous job submission
- Polling for job completion
- Result retrieval and processing

#### Batch Processing States

```go
type BatchJobState int

const (
    BatchStatePending    BatchJobState = iota // Waiting to be submitted
    BatchStateSubmitted                       // Submitted to Gemini API
    BatchStateProcessing                      // Currently processing
    BatchStateCompleted                       // Successfully completed
    BatchStateFailed                          // Failed with error
    BatchStateTimedOut                        // Exceeded processing time
)
```

## Performance Optimization

### Throughput vs Latency Trade-offs

| Strategy | Throughput | Latency | Cost Efficiency | Use Case |
|----------|------------|---------|-----------------|----------|
| **Realtime + Small Batches** | Low | Minimal | Low | Live assistance |
| **Interactive + Medium Batches** | Medium | Low | Medium | Web applications |
| **Background + Large Batches** | High | Medium | High | Indexing jobs |
| **Batch + Maximum Batches** | Maximum | High | Maximum | Bulk processing |

### Batch Size Optimization

The system continuously optimizes batch sizes based on:

1. **Historical Performance** - Track success rates and processing times
2. **API Rate Limits** - Adapt to current rate limiting conditions
3. **System Load** - Scale batch sizes based on available resources
4. **Error Rates** - Reduce batch sizes if error rates increase

#### Adaptive Batching Algorithm

```go
func adaptiveBatching(currentSize int, metrics BatchMetrics) int {
    if metrics.ErrorRate > ERROR_THRESHOLD {
        return max(currentSize * 0.8, MIN_BATCH_SIZE)
    }

    if metrics.SuccessRate > SUCCESS_THRESHOLD &&
       metrics.AvgLatency < LATENCY_TARGET {
        return min(currentSize * 1.2, MAX_BATCH_SIZE)
    }

    return currentSize // Maintain current size
}
```

### Cost Optimization Strategies

#### 1. API Token Usage

- **Batch Mode**: Reduces API calls by up to 500x compared to sequential
- **Smart Grouping**: Groups similar operations to maximize efficiency
- **Rate Limit Awareness**: Avoids expensive rate limit violations

#### 2. Processing Efficiency

- **Priority Scheduling**: Ensures high-value workloads get priority processing
- **Resource Pooling**: Shares resources across multiple priority levels
- **Background Optimization**: Uses idle capacity for background processing

## Monitoring and Metrics

### Key Performance Indicators

#### Throughput Metrics
- **Chunks per Second**: Overall processing rate
- **Batch Success Rate**: Percentage of successful batch operations
- **API Efficiency**: Cost per chunk processed
- **Queue Depth**: Number of pending jobs per priority

#### Latency Metrics
- **End-to-End Time**: From request to result delivery
- **Queue Wait Time**: Time spent waiting in queue
- **Processing Time**: Active processing duration
- **API Response Time**: External API call duration

#### Quality Metrics
- **Error Rate**: Percentage of failed operations
- **Retry Rate**: Frequency of retry attempts
- **Fallback Rate**: How often sequential fallback is used

### Monitoring Dashboard

A comprehensive monitoring dashboard provides:

1. **Real-time Queue Status**: Current queue depths and wait times
2. **Performance Trends**: Historical throughput and latency patterns
3. **Cost Analysis**: API usage and cost optimization opportunities
4. **Error Analysis**: Failure patterns and root cause identification

## Configuration Best Practices

### Environment-Specific Settings

#### Development Configuration
```yaml
batch_processing:
  enabled: true
  threshold_chunks: 5        # Low threshold for testing
  use_test_embeddings: true  # Avoid API costs
  max_batch_size: 25         # Small batches for quick iteration
  poller_interval: 10s       # Frequent polling for debugging
  default_priority: "background"
  fallback_to_sequential: false # Test both modes
```

#### Staging Configuration
```yaml
batch_processing:
  enabled: true
  threshold_chunks: 25       # Medium threshold
  use_test_embeddings: false # Real API for integration testing
  max_batch_size: 100        # Medium batches
  poller_interval: 30s       # Standard polling
  default_priority: "background"
  fallback_to_sequential: true # Robust fallback
```

#### Production Configuration
```yaml
batch_processing:
  enabled: true
  threshold_chunks: 100      # High threshold for efficiency
  use_test_embeddings: false # Production embeddings
  max_batch_size: 500        # Large batches for cost efficiency
  poller_interval: 60s       # Efficient polling
  default_priority: "background"
  fallback_to_sequential: true # Reliable fallback

  # Prioritized batch sizes
  batch_sizes:
    realtime:
      min: 5
      max: 25
      timeout: 5m
    interactive:
      min: 10
      max: 50
      timeout: 10m
    background:
      min: 50
      max: 200
      timeout: 30m
    batch:
      min: 100
      max: 500
      timeout: 60m
```

### Performance Tuning Guidelines

#### 1. Batch Size Optimization
- **Start Small**: Begin with conservative batch sizes
- **Monitor Performance**: Track success rates and latency
- **Scale Gradually**: Increase batch sizes as confidence grows
- **Set Limits**: Establish max batch sizes based on memory constraints

#### 2. Priority Configuration
- **Match Use Cases**: Align priorities with application requirements
- **Resource Allocation**: Design capacity distribution
- **SLA Monitoring**: Track compliance with latency targets
- **Dynamic Adjustment**: Adapt to changing workload patterns

#### 3. Cost Management
- **Threshold Tuning**: Set appropriate batch processing thresholds
- **Rate Limit Awareness**: Configure for API rate limits
- **Fallback Strategy**: Plan for cost-effective fallback mechanisms
- **Usage Tracking**: Monitor API usage and costs

## Troubleshooting

### Common Issues

#### 1. High Latency
**Symptoms**: Slow response times, queue buildup

**Possible Causes**:
- Batch sizes too large for available resources
- API rate limiting
- Insufficient worker concurrency
- Network latency to external APIs

**Solutions**:
- Reduce `max_batch_size`
- Increase `worker.concurrency`
- Tune `poller_interval`
- Check API rate limit configurations

#### 2. Cost Overruns
**Symptoms**: Higher than expected API costs

**Possible Causes**:
- Low `threshold_chunks` causing sequential processing
- Inefficient batch sizes
- Frequent retries due to errors

**Solutions**:
- Increase `threshold_chunks`
- Optimize batch size configuration
- Reduce error rates through better configuration

#### 3. Queue Starvation
**Symptoms**: Low priority queues never get processed

**Possible Causes**:
- High priority queues consuming all capacity
- Insufficient overall processing resources

**Solutions**:
- Increase `worker.concurrency`
- Adjust resource allocation ratios
- Monitor queue depth statistics

### Debugging Tools

#### 1. Queue Inspection
```bash
# Check current queue status
codechunking worker --debug --log-level debug

# Monitor specific priority queues
curl -s http://localhost:8080/metrics | grep queue_depth
```

#### 2. Batch Analysis
```bash
# Check batch processing performance
curl -s http://localhost:8080/metrics | grep batch_

# View recent batch jobs
curl -s http://localhost:8080/admin/batch-jobs
```

#### 3. Performance Profiling
```bash
# Enable detailed performance logging
CODECHUNK_LOG_LEVEL=debug codechunking worker --profile

# Monitor resource usage
top -p $(pgrep codechunking)
```

## Integration Examples

### Real-time Code Completion
```go
// Prioritize immediate processing
job := &EmbeddingJob{
    Priority:     "realtime",
    Chunks:       completionChunks,
    Deadline:     time.Now().Add(100 * time.Millisecond),
    MaxBatchSize: 5, // Small for immediate processing
}
```

### Repository Indexing
```go
// Efficient batch processing
job := &EmbeddingJob{
    Priority:     "background",
    Chunks:       repoChunks,
    MaxBatchSize: 200, // Large for efficiency
    Timeout:      30 * time.Minute,
}
```

### Bulk Migration
```go
// Maximum throughput processing
job := &EmbeddingJob{
    Priority:     "batch",
    Chunks:       migrationChunks,
    MaxBatchSize: 500, // Maximum size
    Timeout:      60 * time.Minute,
}
```

## Future Enhancements

### Planned Features

1. **Dynamic Priority Adjustment**: Machine learning-based priority optimization
2. **Predictive Batching**: Anticipate optimal batch sizes based on workload patterns
3. **Cost-aware Scheduling**: Process based on real-time API cost optimization
4. **Multi-region Processing**: Distributed batch processing across regions

### Performance Targets

- **Realtime**: < 50ms end-to-end latency
- **Interactive**: < 500ms end-to-end latency
- **Background**: < 5s end-to-end latency
- **Batch**: Maximum throughput with < 1% error rate
- **Cost**: < $0.001 per chunk processed

This guide provides comprehensive understanding of the batch processing system for both operators and developers working with the CodeChunking system.
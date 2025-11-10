# Path Migration Guide

## Overview

The path migration feature provides tools to migrate code chunk file paths from UUID-prefixed absolute paths to relative paths. This is useful when transitioning from older workspace structures or correcting path storage issues.

## Problem Statement

Early versions of the system stored file paths with UUID-prefixed workspace directories:
```
/tmp/codechunking-workspace/550e8400-e29b-41d4-a716-446655440000/repo-name/src/main.go
```

This approach had several issues:
- **Non-portable**: Paths are specific to the machine and workspace
- **Hard to read**: UUID prefix obscures actual file location
- **Search complexity**: Difficult to query by actual file paths

The migration converts these to relative paths:
```
repo-name/src/main.go
```

## Architecture

The path migration system follows hexagonal architecture with clear separation of concerns:

### Components

1. **Service Layer** (`internal/application/service/path_migration.go`)
   - Business logic and orchestration
   - Migration execution and validation
   - Backup and rollback operations

2. **Repository Layer** (`internal/adapter/outbound/repository/path_migration_repository.go`)
   - Database operations
   - Batch processing
   - Progress tracking

3. **Supporting Components**
   - `PathConverter`: Path transformation logic
   - `RetryExecutor`: Retry mechanism with exponential backoff
   - `MigrationError`: Typed error handling

## Usage

### Detecting UUID-Prefixed Paths

Check how many chunks need migration:

```go
import (
    "context"
    "codechunking/internal/application/service"
    "codechunking/internal/adapter/outbound/repository"
)

// Create repository and service
repo := repository.NewPathMigrationRepository(dbPool, nil)
svc, err := service.NewPathMigrationService(repo, nil)
if err != nil {
    log.Fatal(err)
}

// Detect all UUID paths
count, err := svc.DetectUUIDPaths(ctx)
fmt.Printf("Found %d chunks with UUID-prefixed paths\n", count)

// Detect for specific repository
repoID := uuid.MustParse("...")
count, err = svc.DetectUUIDPathsForRepo(ctx, repoID)
```

### Creating a Backup

Always create a backup before migration:

```go
// Backup all chunks
backup, err := svc.CreateMigrationBackup(ctx)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Backed up %d chunks\n", len(backup))

// Backup specific repository
backup, err := svc.CreateMigrationBackupForRepo(ctx, repoID)
```

### Executing Migration

Migrate all chunks or a specific repository:

```go
// Migrate all chunks
result, err := svc.ExecutePathMigration(ctx)
if err != nil {
    log.Printf("Migration failed: %v", err)
    // Rollback if needed
    if err := svc.RollbackPathMigration(ctx, backup); err != nil {
        log.Fatal("Rollback failed:", err)
    }
    return
}

fmt.Printf("Migration Results:\n")
fmt.Printf("  Total: %d\n", result.Stats.TotalChunks)
fmt.Printf("  Migrated: %d\n", result.Stats.MigratedChunks)
fmt.Printf("  Failed: %d\n", result.Stats.FailedChunks)
fmt.Printf("  Duration: %v\n", result.Stats.Duration)

// Migrate specific repository
result, err := svc.ExecutePathMigrationForRepo(ctx, repoID)
```

### Monitoring Progress

Track migration progress in real-time:

```go
progress, err := svc.GetMigrationProgress(ctx)
if err != nil {
    log.Fatal(err)
}

fmt.Printf("Progress: %.2f%%\n", progress.ProgressPercentage)
fmt.Printf("Migrated: %d/%d\n", progress.MigratedChunks, progress.TotalChunks)
```

### Rollback

If migration fails or produces incorrect results:

```go
err := svc.RollbackPathMigration(ctx, backup)
if err != nil {
    log.Fatal("Rollback failed:", err)
}
fmt.Println("Successfully rolled back migration")
```

## Configuration

The migration service accepts configuration options:

```go
config := &service.MigrationConfig{
    BatchSize:      100,           // Number of chunks per batch
    MaxRetries:     3,              // Retry attempts on failure
    RetryDelayMs:   1000,           // Initial retry delay
    EnableBackoff:  true,           // Exponential backoff
    SkipMalformed:  false,          // Skip or fail on malformed paths
}

svc, err := service.NewPathMigrationService(repo, config)
```

### Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `BatchSize` | 100 | Number of chunks to process in each batch |
| `MaxRetries` | 3 | Maximum retry attempts for failed batches |
| `RetryDelayMs` | 1000 | Initial delay between retries (ms) |
| `EnableBackoff` | true | Use exponential backoff for retries |
| `SkipMalformed` | false | Skip malformed paths instead of failing |

## Safety Features

### 1. Advisory Locking
Prevents concurrent migrations:
```go
// Automatically acquired before migration
lockAcquired, err := repo.AcquireMigrationLock(ctx)
if !lockAcquired {
    return errors.New("migration already in progress")
}
defer repo.ReleaseMigrationLock(ctx)
```

### 2. Validation
Pre-migration validation checks:
```go
validation, err := svc.ValidateMigrationData(ctx)
if err != nil {
    log.Fatal(err)
}

if len(validation.Errors) > 0 {
    log.Println("Validation errors:")
    for _, err := range validation.Errors {
        log.Printf("  - %s\n", err)
    }
}
```

### 3. Batch Processing
Processes chunks in configurable batches to avoid memory issues and allow for granular error recovery.

### 4. Retry Logic
Automatic retry with exponential backoff for transient failures:
- Initial delay: configurable (default 1s)
- Max delay: 30s
- Backoff factor: 2.0
- Jitter: optional randomization

## Error Handling

The system uses typed errors for different failure scenarios:

```go
import "codechunking/internal/application/service"

switch err := err.(type) {
case *service.MigrationError:
    switch err.Type {
    case service.ErrorTypeValidation:
        log.Println("Invalid path format:", err.Message)
    case service.ErrorTypeDatabase:
        log.Println("Database error:", err.Message)
    case service.ErrorTypeLock:
        log.Println("Lock acquisition failed:", err.Message)
    case service.ErrorTypeTransaction:
        log.Println("Transaction failed:", err.Message)
    case service.ErrorTypeRetry:
        log.Println("Retry exhausted:", err.Message)
    }
}
```

## Performance Considerations

### Current Scale
- **106 chunks**: Migration completes in < 1 second
- **No specialized indexes needed** at this scale
- Standard B-tree index on `file_path` is sufficient

### Future Scale
When chunk count grows:
- **10,000+ chunks**: Consider monitoring query performance
- **100,000+ chunks**: Add trigram index for regex queries:
  ```sql
  CREATE EXTENSION IF NOT EXISTS pg_trgm;
  CREATE INDEX idx_code_chunks_file_path_trgm ON code_chunks
      USING gin (file_path gin_trgm_ops);
  ```
- **1,000,000+ chunks**: Consider partitioning or scheduled migration windows

## Best Practices

### 1. Always Backup
```go
backup, err := svc.CreateMigrationBackup(ctx)
// Store backup somewhere safe
```

### 2. Test on Sample First
```go
// Test with one repository
result, err := svc.ExecutePathMigrationForRepo(ctx, testRepoID)
// Verify results before migrating all
```

### 3. Run During Low Traffic
Schedule migrations during maintenance windows to minimize impact.

### 4. Monitor Logs
The migration system logs extensively using structured logging:
```go
slogger.Info(ctx, "Migration completed", slogger.Fields{
    "total_migrated": result.Stats.MigratedChunks,
    "duration_ms": result.Stats.Duration.Milliseconds(),
})
```

### 5. Verify After Migration
```go
// Check no UUID paths remain
count, err := svc.DetectUUIDPaths(ctx)
if count > 0 {
    log.Printf("Warning: %d chunks still have UUID paths", count)
}
```

## Troubleshooting

### Migration Fails with Lock Error
Another migration is already running. Wait for it to complete or release the lock manually:
```sql
SET search_path TO codechunking, public;
SELECT pg_advisory_unlock(12345);
```

### Some Paths Not Migrated
Check validation errors:
```go
validation, err := svc.ValidateMigrationData(ctx)
for _, err := range validation.Errors {
    log.Println(err)
}
```

### Rollback Fails
Ensure backup data is intact and database connection is stable. Check logs for specific error details.

### Performance Issues
- Reduce batch size: `config.BatchSize = 50`
- Increase retry delay: `config.RetryDelayMs = 2000`
- Enable backoff: `config.EnableBackoff = true`

## API Reference

### Service Methods

#### `DetectUUIDPaths(ctx) (int, error)`
Returns count of chunks with UUID-prefixed paths.

#### `ExecutePathMigration(ctx) (*MigrationResult, error)`
Executes migration for all chunks.

#### `ExecutePathMigrationForRepo(ctx, repoID) (*MigrationResult, error)`
Executes migration for specific repository.

#### `CreateMigrationBackup(ctx) (map[string]string, error)`
Creates backup of original paths. Returns map of chunk_id → original_path.

#### `RollbackPathMigration(ctx, backup) error`
Restores original paths from backup data.

#### `GetMigrationProgress(ctx) (*MigrationProgress, error)`
Returns current migration progress statistics.

#### `ValidateMigrationData(ctx) (*MigrationValidation, error)`
Validates data before migration.

### Data Structures

#### `MigrationResult`
```go
type MigrationResult struct {
    Success bool
    Stats   MigrationStats
    Error   error
}
```

#### `MigrationStats`
```go
type MigrationStats struct {
    TotalChunks      int
    MigratedChunks   int
    FailedChunks     int
    SkippedChunks    int
    BatchesProcessed int
    StartTime        time.Time
    EndTime          time.Time
    Duration         time.Duration
    Errors           []MigrationError
}
```

## Related Documentation

- [Database Configuration](../configuration/Database-Configuration.md)
- [Worker Configuration](../configuration/Worker-Configuration.md)
- [Logging Configuration](../configuration/Logging-Configuration.md)

## Support

For issues or questions:
1. Check logs for detailed error messages
2. Verify database connectivity and permissions
3. Report issues at [GitHub Issues](https://github.com/anthropics/claude-code/issues)

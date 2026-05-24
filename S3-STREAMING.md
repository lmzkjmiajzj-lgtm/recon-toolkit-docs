# S3 streaming -- RAM to S3, zero disk

## Overview

All recon downloads now stream directly from RAM to S3 with no intermediate disk writes. This eliminates disk I/O as a bottleneck and makes the system work on droplets with minimal storage.

## Two implementations

### 1. wayback-dl native streaming (`main.go`)

Built directly into the download pipeline. When `initS3()` is called at startup:

```go
s3Client = &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        600,
        MaxIdleConnsPerHost: 500,
        MaxConnsPerHost:     500,
        IdleConnTimeout:     90 * time.Second,
    },
}
s3Sem = make(chan struct{}, 500)  // max 500 concurrent uploads
```

In `dl()`, after a successful Wayback download:

```go
// NO DISK -- upload straight to S3 from RAM
s3Sem <- struct{}{}  // acquire slot (blocks if 500 in flight = backpressure)
go func(key string, data []byte) {
    defer func() { <-s3Sem }()  // release slot
    req, _ := http.NewRequest("POST", s3API+"/upload/"+key, bytes.NewReader(data))
    req.Header.Set("Authorization", "Bearer "+s3Token)
    resp, err := s3Client.Do(req)
    if err == nil {
        resp.Body.Close()
        atomic.AddInt64(&s3Uploaded, 1)
        atomic.AddInt64(&s3Bytes, int64(len(data)))
    }
}(s3Prefix+name+ext, bodyBytes)
```

**Key design decisions:**
- **500 semaphore**: caps RAM at ~100MB (500 x 200KB average file). Too high = OOM. Too low = download stalls.
- **Async upload in goroutine**: download workers don't block waiting for S3 response.
- **Backpressure via semaphore**: if S3 is slow, download goroutines naturally slow down.
- **Shared http.Client**: connection pooling avoids TCP handshake overhead for 500 concurrent connections.

### 2. crawl-api S3 sync (`api/main.go`)

The crawl-api syncs results after every download operation:

```go
func s3Sync(remoteDir, s3Prefix string) {
    // 1. List files on droplet via SSH
    // 2. For each file: SSH cat -> RAM -> S3 upload
    // 3. Log: "[s3] synced /path -> s3://prefix (N/M files, E errors)"
}
```

Auto-triggered after:
- `wayback-dl` downloads (`/api/historic/download`)
- jxscout captures (after Chrome crawl completes)
- urlscan results
- URL discovery outputs

Additional helpers:
- `s3Upload(localPath, s3Key)` -- upload a local file
- `s3UploadRemote(remotePath, s3Key)` -- read from droplet via SSH, upload to S3
- `s3UploadBytes(data, s3Key)` -- upload raw bytes

## S3 API backend

Endpoint: `http://192.34.62.213:8800` (v2)

| Endpoint | Method | Purpose |
|---|---|---|
| `/upload/<key>` | POST | Upload file (body = raw bytes) |
| `/list?prefix=<prefix>` | GET | List objects |
| `/download/<key>` | GET | Presigned download URL |

Auth: `Authorization: Bearer s3x-K9mPqR4vN7wJ2yF8hT1bG5cD3eA6s`

Connection pool: 200 connections.

## Retrieval via crawl-api

Two new endpoints on crawl-api (`:7778`):

### `GET /api/s3/list?prefix=X`
Lists S3 objects under a prefix. Returns keys and sizes.

### `GET /api/s3/download?key=X`
Returns a presigned download URL (1h expiry).

Both require the standard `Authorization: Bearer rcn_...` token.

## Performance

| Metric | Value |
|---|---|
| Sustained upload rate | 500 concurrent |
| RAM cap | ~100MB (500 x 200KB avg) |
| Connection pool | 500 MaxConnsPerHost |
| wayback-dl throughput | 542 files/s with S3 streaming |
| Idle connection timeout | 90s |

## Why zero disk matters

1. **Droplet storage is expensive** -- 4GB RAM droplets have 80GB disk. Wayback downloads for one large domain can be 8-15GB.
2. **No cleanup needed** -- no post-download disk cleanup scripts, no cron to delete old files.
3. **Resume is free** -- the manifest (`downloaded.json`) tracks what was uploaded. Re-runs skip already-uploaded files.
4. **S3 is permanent** -- files survive droplet rebuilds, restarts, and migrations.

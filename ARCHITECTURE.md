# Architecture

## 1. The two-box layout

```
┌──────────────────────────────────────┐         ┌────────────────────────────────────────────────┐
│  LOCAL BOX                           │         │  DROPLET  64.227.9.11  (claude-user)           │
│                                      │         │                                                │
│  crawl-api  :7778                    │ ssh ──► │  /home/claude-user/                            │
│    /home/claude-user/recon-toolkit/  │         │     gather.sh   visit.sh   3-visit.js          │
│         api/crawl-api  (Go bin)      │         │     google-blast, firecrawl-map, cdx-fast,     │
│         api/main.go    (source)      │         │     cdx-blast, cc-blast, otx-blast,            │
│                                      │         │     urlscan-blast, vt-blast, domain-grab,      │
│                                      │         │     crawl-blast, wayback-dl                    │
│                                      │         │                                                │
│                                      │         │  unified-api :7780 (historic-data wrapper)     │
│                                      │         │     /home/claude-user/wayback-dl/unified-api   │
│                                      │         │                                                │
│                                      │         │  jxscout :8080 (MITM, localhost-only)          │
│                                      │         │     project=recon-all, in-scope=<allowlist>    │
│                                      │         │                                                │
│                                      │         │  tinyproxy :9090 → webshare residential        │
│                                      │         │                                                │
│                                      │         │  Output:                                       │
│                                      │         │     ~/jxscout-pro/recon-all/static_assets/     │
│                                      │         │     ~/recon-cache/{cdx-urls,vt-urls,           │
│                                      │         │                    wayback-index,raw}/         │
│                                      │         │     /tmp/urls-<domain>.txt                     │
│                                      │         │     /tmp/visit-<domain>.log                    │
└──────────────────────────────────────┘         └────────────────────────────────────────────────┘
```

The local box is a thin dispatcher. It owns:
- The HTTP surface (`:7778`)
- Job state (`jobs map[int]*CrawlJob`, in-memory, `api/main.go:117`)
- The auth token (`apiToken`, `api/main.go:988`)
- S3 auto-sync (all downloads stream to S3 on completion)
- S3 retrieval endpoints (`/api/s3/list`, `/api/s3/download`)

That's it. Every actual recon binary runs on the droplet. The local box reaches in via `ssh -o StrictHostKeyChecking=no -o ConnectTimeout=5 claude-user@64.227.9.11 <cmd>` (one helper, `ssh()` at `api/main.go:122`). All output paths in the JSON responses are droplet-side paths.

## 1b. Adaptive crawler flow

The system probes each target for Cloudflare before choosing a browser strategy:

```
/api/start?domain=X
        │
        ▼
  probeCF(domain)
  curl -sI https://domain
  check: Server:cloudflare, cf-ray, cf-cache-status
        │
        ├── NOT CF ──► chrome-visit (chromedp, Go-native)
        │               50 tabs, 3s timeout, phase-tuning
        │               23 URLs/s throughput
        │
        └── CF ──────► puppeteer + stealth plugin
                        15 tabs, networkidle2
                        1.2 URLs/s (stealth overhead)
                        
  Auto-fallback: if chromedp fails (timeouts, 403s),
  retry same domain with puppeteer+stealth
```

**chrome-visit binary** (`chrome-visit/main.go`): Go/chromedp native browser with:
- Phase-based tuning: initial=5s (warm up), mid=3s (steady), tail=2s (cleanup)
- Stealth JS injection (hides webdriver flag, spoofs plugins/permissions)
- Adaptive mode: monitors failure rate, switches strategy mid-crawl

## 1c. S3 streaming architecture

All downloads auto-sync from RAM to S3 with zero disk writes:

```
┌─────────────┐     ┌───────────┐     ┌──────────────────┐
│ Wayback     │     │           │     │ S3 API           │
│ Machine     │────►│ RAM buffer│────►│ 192.34.62.213    │
│ (5k workers)│     │           │     │ :8800 (v2)       │
└─────────────┘     └───────────┘     └──────────────────┘
                         │
                    500 concurrent
                    upload semaphore
                    (~100MB RAM cap)
                         │
                    shared http.Client
                    500 MaxConnsPerHost
                    connection pooling
```

- **crawl-api** (`api/main.go`): `s3Sync()` uploads after every download operation (wayback, jxscout, urlscan, discover)
- **wayback-dl** (`main.go`): `initS3()` sets up native streaming; `dl()` uploads directly from download buffer
- **Backpressure**: download goroutines block when 500 uploads in flight
- **Retrieval**: `/api/s3/list` and `/api/s3/download` (presigned URLs, 1h expiry)

## 2. Request flow

```
client                crawl-api :7778                  droplet (ssh)
  │                       │                                │
  │ GET /api/start?       │                                │
  │  domain=stake.com     │                                │
  ├──────────────────────►│                                │
  │                       │ create CrawlJob, status=streaming
  │                       │ go func() { …                  │
  │                       ├─ ssh "echo URL > /tmp/urls-…" ►│ writes seed file
  │                       │                                │
  │                       ├─ ssh "FAST=1 gather.sh X & visit.sh X 25 ; wait"
  │ ◄── 200 {id, poll}    │                          ▼     │
  │                       │                  (gather.sh runs)
  │                       │                  (visit.sh runs in parallel)
  │                       │                                │
  │ GET /api/status/1     │                                │
  ├──────────────────────►│                                │
  │                       │ if status==running: countFiles  │
  │ ◄── job snapshot      │                                │
  │                       │                                │
  │   (… polls …)         │                                │
  │                       │                          gather + visit finish
  │                       │                                │
  │                       │ enrichJobFromLog (parse /tmp/visit-X.log)
  │                       │ status=done, duration, counts  │
```

All blocking work is in the `go func()`. The HTTP handler returns immediately with a job id and a poll URL.

## 3. Proxy chain

```
┌──────────────────┐
│  Chrome          │  --proxy-server=http://127.0.0.1:8080
│  3-visit.js      │  --ignore-certificate-errors (trusts jxscout's MITM cert)
└────────┬─────────┘
         │ all HTTP(S) requests
         ▼
┌──────────────────┐
│  jxscout :8080   │  MITM. Captures every response.
│  localhost-only  │  Recurses on JS chunk references.
└────────┬─────────┘  Saves to ~/jxscout-pro/recon-all/static_assets/...
         │ --upstream-proxy :9090
         ▼
┌──────────────────┐
│  tinyproxy :9090 │  Forwards to webshare residential.
└────────┬─────────┘
         │ webshare credentials in tinyproxy.conf
         ▼
┌──────────────────┐
│  webshare        │  Rotating residential exit IPs. ~5K IP pool.
│  residential     │  Looks human to Cloudflare / Akamai.
└────────┬─────────┘
         │
         ▼
   target site
```

Why three hops, not two:
- **jxscout** is a Rust MITM that needs to terminate TLS to inspect content. It generates a self-signed CA at install; Chrome trusts it because we pass `--ignore-certificate-errors`. jxscout is locked to `127.0.0.1` because its public-facing history of botnet abuse means binding it to `0.0.0.0` invites trouble (`visit.sh:9` enforces that it's up before proceeding).
- **tinyproxy** lives between jxscout and webshare because jxscout's upstream-proxy support speaks plain HTTP, not authenticated forward proxy. tinyproxy holds the webshare credentials so jxscout's config stays simple.
- **webshare** is the actual exit. Datacenter IPs would get 403'd in seconds by CF; residential rotation puts every request on a different consumer ISP IP.

Side path — the Firecrawl fallback for CF walls doesn't go through this chain. It's an outbound HTTPS POST direct to `api.firecrawl.dev` from the node process (`3-visit.js:95`).

## 4. The two API ports

Both APIs live on the droplet network ... almost. The local crawl-api is the only one a client actually reaches. `unified-api` runs on the droplet and is exposed via a transparent proxy:

```
client                local :7778                  droplet :7780
  │                       │                          │
  │ GET /api/unified/cdx? │                          │
  │      domain=X         │                          │
  ├──────────────────────►│                          │
  │                       │  http.Get("http://localhost:7780/cdx?domain=X")
  │                       │                          │
  │                       │                          (because crawl-api SSHs in,
  │                       │                           "localhost:7780" from its
  │                       │                           POV reaches the droplet
  │                       │                           through an ssh tunnel set
  │                       │                           up at startup)
  │                       │                          │
  │                       │ ◄────── JSON ───────────│
  │ ◄── verbatim body ────│                          │
```

The proxy lives at `api/main.go:541`. It strips the `/api/unified` prefix, forwards the method+query+body, and writes back the upstream response. Used for the `cdx`, `vt`, `wayback`, `all`, `job/{id}`, `job/{id}/stream` (SSE), and `report` endpoints that `unified-api` exposes.

Why split: `unified-api` was originally written for the wayback-dl project. Rather than re-implement caching + SSE job streaming in `crawl-api`, the design just proxies through.

## 5. jxscout — MITM + recursive chunk discovery

jxscout is the heart of the JS-capture pipeline. It's a third-party Rust tool (snap binary on the droplet) that:

```
                ┌────────────────────┐
Chrome ────────►│   MITM TLS         │
                │   intercept        │
                └─────────┬──────────┘
                          │
                          ▼
              ┌───────────────────────────┐
              │ Capture response body     │
              │ Check Content-Type        │
              │   text/html → save .html  │
              │   text/javascript → .js   │
              └───────────┬───────────────┘
                          │
                          ▼
              ┌───────────────────────────┐
              │ Parse JS for chunks       │
              │   - import("./X.js")      │
              │   - modulepreload         │
              │   - sourcemap refs        │
              │   - import maps           │
              └───────────┬───────────────┘
                          │
                          ▼
              ┌───────────────────────────┐
              │ For each found chunk URL: │
              │   fetch through SELF      │
              │   (same proxy chain →     │
              │    same residential IP)   │
              └───────────────────────────┘
```

Crucial property: jxscout's recursive fetches go through its own proxy port. They share the residential exit IP pool with Chrome's traffic, so the recursion doesn't trigger CF (a sudden direct-from-datacenter fetch storm would).

Files land at `~/jxscout-pro/recon-all/static_assets/current/js_and_html/<host>/<path>/<file>`. The directory tree mirrors the URL tree. The Go API counts files in this tree at `api/main.go:150` (`countFiles`) and `:158` (`countFilesForDomain`).

The daemon is started once at boot with a wide `--in-scope` list (`droplet/jxscout-daemon.sh:11` — currently ~14 casino domains plus their subdomains). Anything not in scope is forwarded but not captured. The `recon-all` project name is shared across every domain, which is why all output lands in the same tree.

## 6. Streaming gather + visit

The default flow (`/api/start`) does NOT wait for gather to finish before launching Chrome. Both fire simultaneously:

```
t=0       /tmp/urls-stake.com.txt is empty (or has 1 seed: https://stake.com/)
          ↓
          ssh "echo 'https://stake.com/' > /tmp/urls-stake.com.txt"
          ↓
t=0+ε     ssh "FAST=1 gather.sh X >>log 2>&1 &  visit.sh X 25 >>log 2>&1 ; wait"
            │                                    │
            ├─ gather.sh runs:                   ├─ visit.sh launches Chrome
            │   sitemap fetch  (parallel)        │   on the seed URL
            │   google-blast   (parallel)        │
            │   firecrawl-map  (parallel)        │
            │   merge + filter → urls-X.txt      │
            │   APPENDS to seed file             │
            │                                    │
t≈2-8s    file size grows from 1 → 200+ lines    │
            │                                    │
            │                                    │  3-visit.js:48 — setInterval
            │                                    │  every 4s reads the file
            │                                    │  and absorbs new lines into
            │                                    │  the BFS queue.
            │                                    │
t≈10s     gather.sh exits                        │
                                                 │
t≈2-30s                                          │  Chrome keeps visiting until
                                                 │  MAX_PAGES or 45s idle
                                                 │
                                                 ▼
                                              Chrome exits
                                              `wait` returns
                                              Go closes job
```

The streaming bit means Chrome never sits waiting for URL discovery to complete. On a fast site, gather finishes before Chrome has cleared the first 20 URLs. On a slow site (lots of sitemap subindexes), Chrome is already capturing JS while URLs are still flowing in.

The implementation:
- `3-visit.js:46-68` polls `SEED` (the urls-<domain>.txt file) every 4 seconds.
- `seenSeedLines` (Set) dedupes against prior reads.
- `lastSeedGrowMs` tracks when the queue last grew (file OR BFS link extraction in DEEP mode).
- Main loop (`:392`) exits when `MAX_PAGES` hit OR `(Date.now() - lastSeedGrowMs) > 45000` AND queue is empty.

This idle-based exit is what catches "gather is done and we've drained everything" without needing an explicit signal between the bash subshell and the node process.

## 7. Port map

| Port | Where | Process | Public? | Auth |
|---|---|---|---|---|
| 7778 | local | crawl-api | yes | Bearer token |
| 7780 | droplet | unified-api | no (loopback only, proxied via :7778) | none — relies on isolation |
| 7771 | droplet | vt-api (legacy) | no | none |
| 8080 | droplet | jxscout MITM | no (loopback only) | none |
| 9090 | droplet | tinyproxy | no (loopback only) | none |
| 8900 | external | proxy API (`192.34.62.213`) | yes | token in URL |
| 8443 | external | PROXYMAX | yes | key in URL |

The two important bits to remember: jxscout MUST be loopback (botnet abuse), and crawl-api is the ONLY thing the client should touch.

## 8. Disk layout

On the droplet:

```
/home/claude-user/
├── jxscout-pro/recon-all/static_assets/        ← ALL captured JS+HTML, by host+path
│   └── current/js_and_html/<host>/<path>/<filename>
├── .jxscout-pro/projects/recon-all/temp_static_assets/   ← jxscout's staging area
│                                                            (rsync'd to static_assets
│                                                             by 3-visit.js:225, every 1.5s)
├── recon-cache/
│   ├── cdx-urls/<domain>.json                  ← cdx-fast cache (json array of URLs)
│   ├── vt-urls/<domain>.json                   ← vt-api cache
│   ├── wayback-index/<domain>.json             ← raw CDX rows ([T,U,M,S,D] tuples)
│   ├── wayback-index/<domain>.stats.json       ← per-run stats
│   ├── wayback-index/<domain>.downloaded.json  ← digest manifest (resume marker)
│   └── raw/<domain>/{html,js}/<sha256[:16]>.{html,js}   ← domain-grab output
├── wayback-<domain>/                           ← wayback-dl output (digest-named files)
├── crawl-live/<domain>/                        ← crawl-blast output
└── /tmp/
    ├── urls-<domain>.txt                       ← gather output
    ├── discover-{tool}-<domain>.txt            ← per-source discover output
    ├── discover-all-<domain>.txt               ← merged+deduped
    ├── visit-<domain>.log                      ← Chrome run log
    ├── gather-<domain>.log                     ← gather log
    ├── grab-<domain>.log                       ← domain-grab log
    └── crawl-live-<domain>.log                 ← crawl-blast log
```

`enrichJobFromLog` (`api/main.go:43`) parses `/tmp/visit-<domain>.log` to populate `CFDetected`, `ProbeMs`, `Mode`, `Dropped`, and `CFFallbacks` on the job record after Chrome exits.

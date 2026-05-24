# API reference

Two HTTP services. `crawl-api` on the local box (`:7778`) is the only one a client touches directly. `unified-api` on the droplet (`:7780`) is reachable via the `/api/unified/*` passthrough.

All `crawl-api` endpoints (except `/`) require:

```
Authorization: Bearer rcn_92a8f4d6e3b7c019_recon_toolkit
```

Defined in `api/main.go:988`. The middleware lives at `api/main.go:990`.

Response content type is `application/json` everywhere except `/api/js-content/...` (raw `text/plain`).

---

## Discovery endpoints

### `GET /api/probe?domain=X`

Lightweight Cloudflare detector. Issues `curl -sI` from the droplet against the target, parses headers for CF signatures. ~150-300 ms.

| Param | Required | Notes |
|---|---|---|
| `domain` | yes | bare hostname, no scheme |

**Response**
```json
{
  "domain": "bitstarz.com",
  "cloudflare": true,
  "http_status": 200,
  "server": "cloudflare",
  "probe_ms": 182,
  "recommended": "fast (with stealth + CF detection)"
}
```

**Internal:** `probeCF()` at `api/main.go:78`. Looks for `Server: cloudflare`, `cf-ray:`, or `cf-cache-status:`.

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/probe?domain=bitstarz.com' | jq
```

---

### `GET /api/gather?domain=X`

URL discovery only (no Chrome). Async — returns the job record immediately.

**Internal:** spawns `gather.sh <domain>` on droplet (which `exec`s `1-discover.sh`). That runs sitemap + `google-blast` + `firecrawl-map` in parallel, then merges and filters to main domain via inline Python. Final list is `/tmp/urls-<domain>.txt`. Typical: 8 seconds, 200-1500 URLs.

```bash
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/gather?domain=stake.com'
# poll with /api/status/{id}
```

---

### `GET /api/urls/X`

Returns the gathered URL list. No-op if `gather` hasn't run.

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/urls/stake.com' | jq '.count, .urls[:3]'
```

```json
{
  "domain": "stake.com",
  "count": 1247,
  "urls": ["https://stake.com/", "https://stake.com/casino", ...]
}
```

---

### `GET /api/discover/{tool}?domain=X`

Run ONE specific URL source. Blocks until done. Output written to `/tmp/discover-{tool}-{domain}.txt` on droplet.

| Tool | Binary | What it does | Typical time |
|---|---|---|---|
| `google` | `/home/claude-user/google-blast` | 25 SerpAPI + 1 Serper, 56 dorks, paginated | 30-90s |
| `firecrawl` | `/home/claude-user/firecrawl-map` | `/v1/map` with 8 sub-paths × 2 (www/no-www) parallel | 8-30s |
| `wayback` | `/home/claude-user/cdx-fast` | Recent CDX, hedged 4-way proxy mix | 20-60s |
| `wayback-all` | `/home/claude-user/cdx-blast` | Deeper CDX history | 1-5min |
| `commoncrawl` | `/home/claude-user/cc-blast` | 5 most recent CC indexes parallel | 1-3min |
| `otx` | `/home/claude-user/otx-blast` | AlienVault OTX paginated | 30-120s |
| `urlscan` | `/home/claude-user/urlscan-blast` | 17 keys rotated + deep result scrape | 1-5min |
| `virustotal` | `/home/claude-user/vt-blast` | 10 keys + multi-endpoint mining | 1-10min |

**Response**
```json
{
  "tool": "google",
  "domain": "bitstarz.com",
  "urls_found": 4827,
  "duration_ms": 41203,
  "output_file": "/tmp/discover-google-bitstarz.com.txt",
  "sample": ["https://bitstarz.com/en/", "https://bitstarz.com/casino/...", ...]
}
```

Source: `api/main.go:348`. Implemented as a string lookup `binMap` of tool name → binary path. Unknown tools return 404 with the available list.

---

### `GET /api/discover/all?domain=X`

Runs ALL 8 sources in parallel, then merges + dedupes. Bash command:
```
google-blast X /tmp/discover-google-X.txt 2>/dev/null & \
firecrawl-map X /tmp/discover-firecrawl-X.txt 2>/dev/null & \
… all 8 & wait
cat /tmp/discover-*-X.txt | sort -u > /tmp/discover-all-X.txt
```

**Response**
```json
{
  "domain": "bitstarz.com",
  "total_unique": 12847,
  "per_source": {
    "google": 4827,
    "firecrawl": 1203,
    "wayback": 3211,
    "wayback-all": 8912,
    "commoncrawl": 2103,
    "otx": 412,
    "urlscan": 781,
    "virustotal": 982
  },
  "duration_ms": 184000,
  "output_file": "/tmp/discover-all-bitstarz.com.txt"
}
```

Source: `api/main.go:365`. Total time ≈ max of the per-tool times (truly parallel).

---

## Visit / crawl endpoints

### `GET /api/start?domain=X[&mode=fast|deep&tabs=N&max_pages=N&drop_min_js=N]`

The main endpoint. Streaming gather + visit fire simultaneously. Returns immediately, poll status to follow.

| Param | Default | Effect |
|---|---|---|
| `mode` | `fast` | `fast` → 200 pages, no scroll/hover/BFS, `domcontentloaded`. `deep` → 500 pages, scroll+hover+BFS, `networkidle2`. |
| `tabs` | `25` (fast) / `20` (deep) | Concurrent Chrome tabs. Capped at 15 if CF detected, else 30. |
| `max_pages` | `200` (fast) / `500` (deep) | Hard cap on pages visited. |
| `drop_min_js` | `20` | FAST-mode abort threshold: if fewer than this many JS captured after 30 pages, kill the crawl. |

**Response (immediate)**
```json
{
  "id": 7,
  "domain": "bitstarz.com",
  "mode": "FAST",
  "tabs": "25",
  "max_pages": "",
  "status": "streaming",
  "poll": "GET /api/status/7"
}
```

**What it does** (`api/main.go:270`):
1. Writes `https://<domain>/` to `/tmp/urls-<domain>.txt` (seed for streaming).
2. Builds env-var prefix string: `FAST=1 MAX_PAGES=N FAST_DROP_MIN_JS=N `.
3. Spawns gather + visit in parallel via a single ssh call:
   ```bash
   gather.sh X >log 2>&1 & ENV_VARS visit.sh X 25 >log 2>&1 ; wait
   ```
4. After `wait` returns, counts files for the domain (and `www.<domain>`), parses log for `[probe]`, `[config]`, `[drop]`, and final `DONE:` lines.

**Why env vars are inlined per-command:** bash `export X=Y` doesn't propagate into `cmd1 & cmd2` subshells reliably. The inline `X=Y cmd` syntax works in subshells. See `api/main.go:321-325` comment.

```bash
# Deep, override caps
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/start?domain=stake.com&mode=deep&max_pages=1000&tabs=20'
```

---

### `GET /api/visit?domain=X[&tabs=N]`

Chrome only. Requires that `/tmp/urls-<domain>.txt` already exists (i.e., gather already ran). Returns immediately, async.

Spawns `visit.sh <domain> <tabs>` on droplet. Source: `api/main.go:751`.

---

### `POST /api/visit-urls`

Visit an arbitrary URL list (you supply the URLs). Body:

```json
{
  "domain": "example.com",
  "tabs": 15,
  "urls": ["https://example.com/foo", "https://example.com/bar", ...]
}
```

The URLs are written to `/tmp/urls-custom-<id>.txt` on the droplet, then `node 3-visit.js <domain> <tabs> <tmpfile>` runs against that file. The seed file is deleted after Chrome exits. Source: `api/main.go:657`.

---

### `GET /api/crawl?domain=X` (legacy, blocking)

Old combined endpoint. Calls `recon.sh` (which used SerpAPI + Firecrawl + Chrome). Blocks until done. Source: `api/main.go:216`. Prefer `/api/start` for new work.

---

### `GET /api/crawl/live?domain=X[&depth=N&workers=N&save_js=1]`

Pure-HTTP crawler. No headless browser. Uses `crawl-blast` with multi-IP proxy rotation. Each request from a different proxy IP → looks like different users. Cannot run JS but extracts URLs from HTML/JS string literals.

| Param | Default |
|---|---|
| `depth` | 3 |
| `workers` | 200 |
| `save_js` | off |

Output dir: `/home/claude-user/crawl-live/<domain-dashed>/`. Source: `api/main.go:427`.

```bash
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/crawl/live?domain=mybank.com&depth=4&save_js=1'
```

---

### `GET /api/grab/domain?domain=X[&workers=N]`

`domain-grab`. Reads cached URL lists from `recon-cache/{cdx-urls,vt-urls}/<domain>.json`, filters to main domain, then fetches HTML in parallel via paid datacenter proxies. For each HTML page, extracts `<script src>` references and downloads the JS files too.

Output: `/home/claude-user/recon-cache/raw/<domain>/{html,js}/`. Requires that `cdx-fast` or `vt-api` ran for this domain first (otherwise the URL caches are empty). Source: `api/main.go:483`.

---

## Status endpoints

### `GET /api/status/{id}`

Returns the `CrawlJob` record. If status is `running`, also refreshes `js_files`/`html_files` counts live.

```json
{
  "id": 7,
  "domain": "bitstarz.com",
  "status": "done",
  "mode": "FAST",
  "tabs": 25,
  "max_pages": 200,
  "cf_detected": true,
  "probe_ms": 182,
  "pages": 187,
  "js_files": 5887,
  "html_files": 119,
  "cf_fallbacks": 12,
  "started_at": "2026-05-22T11:32:18Z",
  "done_at": "2026-05-22T11:36:44Z",
  "duration": "4m26s"
}
```

`dropped: true` would mean the FAST-mode low-yield abort fired. Source: `api/main.go:782`.

---

### `GET /api/jobs`

List all jobs in memory. Cleared on `crawl-api` restart (no persistence).

---

### `GET /api/stats/X`

Clean snapshot for one domain. Counts files for both `X` and `www.X`, sums bytes, runs a fresh CF probe.

```json
{
  "domain": "bitstarz.com",
  "js_files": 5887,
  "html_files": 119,
  "bytes_stored": 184127492,
  "cf": true,
  "http_status": 200,
  "server": "cloudflare",
  "probe_ms": 174
}
```

Source: `api/main.go:630`.

---

## Result endpoints

### `GET /api/domains`

All crawled domains. Lists `~/jxscout-pro/` and `/root/jxscout-pro/` (legacy). Returns counts per domain.

### `GET /api/js/{domain}`

List all captured `.js` + `.html` files for one domain. Returns paths relative to `static_assets/`.

### `GET /api/js-content/{domain}/{path}`

Returns the raw file content. Content-Type: `text/plain`. Source: `api/main.go:858`.

```bash
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/js-content/bitstarz.com/current/js_and_html/bitstarz.com/js/app.js'
```

---

## Historic / wayback endpoints

### `GET /api/historic/download?domain=X`

Spawns `wayback-dl <domain>` in background via `nohup`. Returns immediately. The actual download may run for hours.

Output dir: `/home/claude-user/wayback-<domain-dashed>/`. Source: `api/main.go:568`.

### `GET /api/historic/status?domain=X`

Polls `find ... | wc -l` and `du -sb` for the output dir, plus `tail -3` of the log and `pgrep` for the running process.

```json
{
  "domain": "stake.com",
  "output_dir": "/home/claude-user/wayback-stake-com",
  "files": 184729,
  "bytes": 8447293812,
  "running": true,
  "recent_log": ["[12:43:18] ✓142109 ✗41 ⊘8120 ↻2014 | 8047MB | 482/s | 77% | alive:5117 ...", ...]
}
```

Source: `api/main.go:603`.

---

## Unified-API passthrough (`/api/unified/*`)

Anything matching `/api/unified/<path>` is proxied through to `http://localhost:7780/<path>` on the droplet. Method, query, body, and status code are preserved verbatim. Source: `api/main.go:541`.

Endpoints exposed by `unified-api`:

| Method+Path | Description |
|---|---|
| `POST /cdx?domain=X[&refresh=1]` | Spawn cdx-fast job. Returns `{job_id, stream}`. |
| `POST /vt?domain=X[&refresh=1]` | Proxy to vt-api (port 7771). Synchronous. |
| `POST /wayback?domain=X[&refresh=1]` | Spawn wayback-dl. Returns `{job_id, stream}`. |
| `POST /all?domain=X[&refresh=1]` | Run cdx + vt + wayback in parallel. |
| `GET /job/{id}` | Job snapshot. |
| `GET /job/{id}/stream` | SSE stream of job stdout/stderr (real-time). |
| `GET /jobs` | All jobs. |
| `GET /report?domain=X` | Combined cached report — instant, reads cache files. |
| `GET /status` | Service stats. |

Example — start a wayback job and tail the SSE stream:

```bash
ID=$(curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/unified/wayback?domain=foo.com' | jq -r .job_id)

curl -N -H "Authorization: Bearer $TOKEN" \
  "http://localhost:7778/api/unified/job/$ID/stream"
# event: status
# data: running
# data: [cdx] page 0 ✓ 1822ms (1042 entries)
# data: [cdx] page 5 ✓ 1502ms (1042 entries)
# ...
# event: done
# data: done
```

The SSE implementation lives in `unified-api.go:373`. Each job has a per-subscriber channel (`Job.subs`) that gets a copy of every line written by `runStream()`.

---

## S3 endpoints

### `GET /api/s3/list?prefix=X`

List objects in the S3 bucket under a given prefix. Returns keys and sizes.

```bash
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/s3/list?prefix=wayback/stake.com/'
```

```json
{
  "prefix": "wayback/stake.com/",
  "objects": [
    {"key": "wayback/stake.com/abc123.js", "size": 45210},
    {"key": "wayback/stake.com/def456.html", "size": 12083}
  ],
  "count": 2
}
```

---

### `GET /api/s3/download?key=X`

Returns a presigned URL for downloading an S3 object. Valid for 1 hour.

```bash
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/s3/download?key=wayback/stake.com/abc123.js'
```

```json
{
  "key": "wayback/stake.com/abc123.js",
  "url": "https://...",
  "expires_in": "1h"
}
```

S3 API backend: `192.34.62.213:8800` (v2 with 200 connection pool). All downloads (wayback, jxscout, urlscan, discover) auto-sync to S3 on completion.

---

## Infrastructure endpoint

### `GET /api/proxy/health`

Live check of the proxy chain:
- jxscout listening on `:8080`?
- tinyproxy listening on `:9090`?
- Current webshare exit IP (via `curl https://ifconfig.me/ip` through tinyproxy)
- `proxy-router` (port 8900) `/stats` response

```json
{
  "jxscout_alive": true,
  "tinyproxy_alive": true,
  "current_exit_ip": "84.252.114.39",
  "proxy_router_response": "{...}"
}
```

Source: `api/main.go:524`.

---

## Root `/` (docs)

GET `/` (no auth) returns an inline JSON description of every endpoint. Useful for `curl localhost:7778/ | jq` if you forget what's available. The big map is at `api/main.go:898`.

# Tools

One section per binary, focused on the algorithm (not the CLI). All sources live under `/home/claude-user/fast-gau/cmd/<name>/main.go` unless noted.

---

## google-blast

**Source:** `/home/claude-user/fast-gau/cmd/google-blast/main.go` (264 lines)
**Purpose:** Maximum Google URL extraction via SerpAPI + Serper.dev.

### Algorithm

```
keys: 25 SerpAPI + 1 Serper.dev
dorks: 56 templates (`site:%s`, `site:%s filetype:js`, `site:%s inurl:api`, …)
```

For each dork × each backend, fire in parallel:

- **SerpAPI:** one key per dork (round-robin by dork index, `keyIdx % 25` at line 153). Paginate `start=0,10,20,...,490` — up to 50 pages × 10 results = 500 URLs per dork. Stops paginating when a page returns 0 results (line 177).
- **Serper.dev:** every dork in parallel, paginate `page=1..10` (line 199). Serper returns up to 10/page. Same early-stop on empty page.

All URLs deduped through a `sync.Map`. Final output sorted.

### Why this is fast

- 56 dorks × 2 backends = 112 concurrent goroutines.
- SerpAPI uses dedicated key per dork (each key has its own rate limit; no cross-contention).
- Serper is ~2× faster per request than SerpAPI, runs alongside as a cheap booster.
- No mutex on URL storage — `sync.Map` handles concurrent writes.

### What you get

Casino-specific dorks (`inurl:wallet`, `inurl:kyc`, `inurl:provably-fair`, `inurl:pragmatic`) plus the usual suspects (`filetype:js`, `inurl:swagger`, `inurl:graphql`, `inurl:debug`). Total surface: hundreds-to-thousands of indexed URLs in 30-90 seconds.

---

## firecrawl-map

**Source:** `/home/claude-user/recon-toolkit/firecrawl-map.go` (141 lines)
**Purpose:** Fast URL discovery via Firecrawl's `/v1/map` endpoint.

### Why `/v1/map`, not `/v1/crawl`

`/v1/crawl` actually visits and renders pages (~211s for a moderate site). `/v1/map` returns a flat URL list in 5-8s. 26× speedup with no loss of recall for the discovery phase. We're not asking Firecrawl for content — we just want the URL graph.

### Algorithm

```
paths = ["", "/blog", "/help", "/casino", "/sports", "/games", "/promotions", "/about"]
subs  = ["", "www."]
→ 8 × 2 = 16 parallel /v1/map calls
```

Each goroutine tries up to 3 keys before giving up (line 110-122) — necessary because Firecrawl free keys are frequently exhausted. Key cycling via mutex-guarded `keyIdx`. 147 keys total in `/home/claude-user/firecrawl-keys.txt`.

Results merged into a `seen` map (mutex-guarded). Output is the dedup'd URL list.

### Limit

`limit=300` per call (line 112). Multiplied across 16 endpoints, theoretical max is ~4800 unique URLs; realistic is 200-1500 because of overlap across sub-paths.

---

## cdx-fast

**Source:** `/home/claude-user/fast-gau/cmd/cdx-fast/main.go` (400 lines)
**Purpose:** Pull recent Wayback CDX URLs as fast as possible.

### The hedging algorithm

The Wayback CDX API rate-limits aggressively per IP. Each "page" request can take 1-30s depending on which exit IP we use. Naive sequential is murder. The fix:

```
For each CDX page:
  spawn hedgeFactor=4 goroutines simultaneously
  half use rotating residential proxies (guaranteed fresh IP/req)
  half use paid datacenter (fast when IP is fresh)
  first one to return 200 + valid body WINS
  signal others to stop via close(done)
```

See `fetchPage()` at line 163. The mixed tier is deliberate — datacenter is faster *if* the IP is fresh, residential is slower but always has a clean IP, so we race them.

### Proxy pools

Two buckets, populated in `loadAll()` (line 88):

- **rotating** — entries from `elite-proxies.txt` containing `superproxy.io` or `-rotate` (BrightData rotating residential). Each request = new TCP = new exit IP.
- **paid** — everything else (webshare datacenter), pulled from the proxy API at `192.34.62.213:8900/paid`.

`DisableKeepAlives: true` on the transport (line 54) is the trick that forces new TCP per request, which forces a new exit IP from the rotating endpoint.

### Disk cache

URL list lands at `/home/claude-user/recon-cache/cdx-urls/<domain>.json`. Next call returns instantly from cache unless `--refresh`. Cache check at line 261.

---

## cdx-blast

(Same algorithm as cdx-fast, but goes deeper into Wayback history — broader URL filter, more pages, longer total time. Same proxy hedging.)

---

## cc-blast

**Source:** `/home/claude-user/fast-gau/cmd/cc-blast/main.go` (299 lines)
**Purpose:** Multi-index CommonCrawl URL extraction.

### Algorithm

```
indexes = first 5 from index.commoncrawl.org/collinfo.json
For each index in parallel:
  GET ?url=domain/*&showNumPages=true → pages count
  For each page in parallel (20 concurrent per index):
    GET ?url=domain/*&output=json&fl=url&page=N
    parse line-delimited JSON, store each `url` field
```

Each request picks a random proxy from the pool. Same elite/paid/PROXYMAX 3-tier pool as `wayback-dl`, with rotating residential entries replicated 50× to multiply concurrent unique IPs (line 124).

### Why multi-index

CommonCrawl publishes a new index every few months. Each is a snapshot — different URLs disappear/appear. `gau` only queries the latest. We query 5 most recent, parallel, which catches deleted/old URLs that the latest index dropped.

---

## otx-blast

**Source:** `/home/claude-user/fast-gau/cmd/otx-blast/main.go` (203 lines)
**Purpose:** AlienVault OTX URL extraction.

### Why sequential pagination

OTX's `url_list` endpoint paginates with `?page=N` and tells you `has_next:true/false`. There's no way to know total pages upfront. We can't parallelize without N+1 wasted requests (or worse, hitting their soft rate limit).

So: serial pagination, but each page fetch uses a different proxy (line 149: `pickProxy()` inside the retry loop). Falls through to a direct `http.Client` (no proxy) if all 5 retries fail (line 159) — OTX is permissive enough that direct works often.

### Notable

`limit=200` per page is the maximum OTX allows. Some domains have 50+ pages = 10K+ URLs.

---

## urlscan-blast

**Source:** `/home/claude-user/fast-gau/cmd/urlscan-blast/main.go` (327 lines)
**Purpose:** URLScan search + deep result extraction. 17 keys rotated smartly.

### Two-phase mining

```
Phase 1: Search
  GET /api/v1/search/?q=domain:X&size=10000
  paginate with `search_after` cursor
  store result.page.url for each hit
  also collect result._id (scan IDs)
```

```
Phase 2: Deep extraction
  for each scan ID in parallel (20 concurrent):
    GET /api/v1/result/<scanID>/
    extract:
      result.lists.urls[]           (gold: all URLs the scan recorded)
      result.data.requests[].request.request.url  (every HTTP request the scanner made)
```

A single URLScan scan record contains 100-300 URLs (page resources, fetched assets, redirects). Phase 2 explodes the URL count by ~50-100× vs Phase 1 alone.

### Key rotation

`getBestKey()` at line 58 picks the key with the highest remaining quota OR an untested key. After each request, `updateKeyState()` parses `X-Rate-Limit-Remaining` and `X-Rate-Limit-Reset-After` headers to track per-key state. On 429, the key is parked until reset. 17 keys × 60 search/min = 1020 req/min theoretical ceiling.

---

## vt-blast

**Source:** `/home/claude-user/fast-gau/cmd/vt-blast/main.go` (482 lines)
**Purpose:** VirusTotal URL mining across multiple endpoints. 10 keys with aggressive throttling.

### The throttle problem

VT free tier: 4 req/min per key. With 10 keys, that's 40 req/min total — but we can't just round-robin or one key will get hit twice in <15s.

`claimKey()` at line 47 solves this. It holds a global mutex, scans for the next key with `now - keyLastUsed >= 16s`, and atomically marks it used. If none available, computes the soonest one to free, sleeps that long. Bounded by `5s` max sleep so worker doesn't stall forever.

### What it mines (per domain)

Five endpoints in parallel via `mineDomain()` (line 254):

1. **`v2/domain/report`** — undetected + detected URLs + subdomains + siblings (one shot, no pagination).
2. **`v3/domains/X/subdomains`** — paginated subdomain list (max 5 pages, 40/page).
3. **`v3/domains/X/resolutions`** — IP↔hostname pairs (extract hostnames).
4. **`v3/domains/X/referrer_files`** — files that REFERENCE this domain (paginated, max 3 pages).
5. **`v3/domains/X/communicating_files`** — files that talk TO this domain.

The referrer_files and communicating_files give you file hashes, which feed Phase 3 (if `--mine-files`):

### Phase 3 — file URL mining

For each file hash from Phases 1-2, fetch `v3/files/<hash>/contacted_urls`. This is the gold mine — each known-malicious or known-related file's outbound URL list. Often discovers C2 paths and beta endpoints not visible from regular crawls.

5 concurrent (`sem` at line 414) to avoid burning quota.

---

## crawl-blast

**Source:** `/home/claude-user/fast-gau/cmd/crawl-blast/main.go` (520 lines)
**Purpose:** Pure-HTTP live crawler. No headless browser. Multi-IP per request.

### Why no browser

Browsers are expensive (RAM, CPU, startup time). For sites that don't NEED JS execution (most marketing/content sites, most APIs), a smart HTTP fetch + link extraction is faster and more parallel-friendly.

The trade-off: doesn't execute JS, so SPA routes won't be discovered. Compensated by aggressive regex extraction:

```go
hrefRe  = `(?:href|src|action)=["']([^"']+)["']`            // HTML attrs
urlRe   = `https?://[^\s"'<>{}|\^`\[\]]+`                    // bare URLs anywhere
jsURLRe = `["']((?:/|https?://)[^\s"'<>{}]+)["']`           // string literals in JS
```

Line 207-211. Combined, these catch URLs from HTML `href/src`, plain text mentions, JS string literals, JSON config, etc.

### BFS with depth limit

`crawlURL()` returns extracted links. They're queued for the next depth. `currentDepth` loop (line 421) processes one depth at a time, waits for the batch, then proceeds. `depth=3` default, `--depth N` to override.

### Multi-IP magic

Same 3-tier proxy pool (elite + paid + PROXYMAX, with rotating multiplied 50×). Per request, `pickProxy()` rotates. Result: 200 workers, 200 different exit IPs in flight, looks like 200 different users from CF's POV.

### Backoff

On 403/429, the proxy is `blacklist()`ed for 60s (line 280). On network error: blacklist 30s. Auto-unparks via the `now < UnblackAt` check in `pickProxy()`.

---

## domain-grab

**Source:** `/home/claude-user/fast-gau/cmd/domain-grab/main.go` (381 lines)
**Purpose:** Bulk HTML+JS fetcher for a domain. Uses cached URL lists.

### Why this exists

`crawl-blast` discovers URLs by following links. `domain-grab` SKIPS discovery — it reads pre-existing URL lists from `recon-cache/{cdx-urls,vt-urls}/<domain>.json` and just downloads them all. Use case: you've already run `cdx-fast` and want to fetch everything Wayback knows about.

### Two-phase

```
Phase 1: HTML
  load URLs from caches
  filter to MAIN DOMAIN only (regex anchors, no subdomains)
  N workers fetch each in parallel
  extract <script src="..."> + inline /\.js/ refs → jsURLs set

Phase 2: JS
  filter jsURLs to main domain
  N workers download each
  save by sha256[:16].js
```

Both phases save to `recon-cache/raw/<domain>/{html,js}/`. Files named by `sha256(URL)[:16]` so duplicate URLs don't double-write.

### Why main-domain only

Avoids accidentally pulling 500MB of CDN assets from `*.cloudfront.net` referenced by every page. The regex at line 120 (and again at line 315 for JS) hard-anchors `https?://(www\.)?domain(/|$)`.

### Proxy strategy

Simpler than cdx-fast: just round-robin all proxies (line 73). No hedging because individual requests are cheap and parallelism is the speedup, not race-to-finish.

---

## chrome-visit

**Source:** `/home/claude-user/recon-toolkit/chrome-visit/main.go`
**Purpose:** Go-native headless Chrome crawler using chromedp. Replaces puppeteer for non-CF sites.

### Why chromedp instead of puppeteer

Puppeteer (Node.js) adds ~200ms startup overhead per tab and consumes 3x more RAM. chromedp talks Chrome DevTools Protocol directly from Go -- same stealth, 20x less overhead. For sites without Cloudflare protection, this is the fast path.

### Algorithm

```
1. Load URL file (one URL per line)
2. Launch Chrome with stealth flags + proxy
3. Phase-based timeout tuning:
   - Initial phase (first 20 URLs): 5s timeout (cold caches, DNS)
   - Mid phase (20-80%): 3s timeout (steady state)
   - Tail phase (last 20%): 2s timeout (cleanup)
4. Concurrent tabs (default 50, configurable)
5. Each tab: navigate, wait for load, inject stealth JS
6. Adaptive mode (--adaptive): monitor failure rate
   - >40% failures: increase timeout
   - >60% failures: reduce concurrency
   - >80% failures: signal fallback to puppeteer
```

### Stealth JS

Injected before every page load:
- Removes `navigator.webdriver` flag
- Spoofs `navigator.languages` and `navigator.plugins`
- Adds `window.chrome` runtime object
- Patches `navigator.permissions.query`

### Speed

23 URLs/s on non-CF sites (50 tabs, 3s avg). vs puppeteer at 1.2 URLs/s.

---

## Docker deployment

**Source:** `/home/claude-user/recon-toolkit/docker-build/`
**Image:** `recon-toolkit:latest` (240MB)

### What's in the container

All Go binaries (pre-built), jxscout, chromium, tinyproxy, openssh-server (for crawl-api's SSH-to-self pattern). Managed by supervisord:

| Process | Port | Purpose |
|---|---|---|
| crawl-api | 7778 | Main HTTP API |
| unified-api | 7780 | SSE streaming + job tracking |
| jxscout | 8080 | MITM JS capture |
| tinyproxy | 9090 | Upstream to webshare residential |
| vt-api | 7771 | VirusTotal wrapper |
| sshd | 22 | Internal (crawl-api SSH-to-self) |

### SSH-to-self trick

crawl-api hardcodes `ssh claude-user@64.227.9.11` for all droplet commands. In the container, `~/.ssh/config` maps `64.227.9.11` to `127.0.0.1` with a local SSH key. The same code that works across two boxes works inside a single container.

```bash
docker build -t recon-toolkit:latest -f docker-build/Dockerfile docker-build/
docker run -d -p 7778:7778 -p 7780:7780 recon-toolkit:latest
```

---

## wayback-dl

**Source:** `/home/claude-user/wayback-dl/main.go` (~1200 lines)
**Purpose:** Bulk historic download of every Wayback snapshot for a domain. The biggest binary in the toolkit.

### The pool architecture

The trick is `loadProxies()` at line 380. Residential rotating accounts (BrightData, IPRoyal, Decodo, anything with `-rotate` or `zone-residential` in the URL) get **multiplied 100×**:

```go
if strings.Contains(l, "-rotate") || strings.Contains(l, "zone-residential") || strings.Contains(l, "iproyal") {
    for copy := 0; copy < 100; copy++ {
        addMulti(l, "", true)  // 100 copies of the same URL
    }
}
```

Why: each `*Proxy` struct gets its own `*http.Client` via `getClient()` (line 78), which means its OWN connection pool. 100 clients hitting `superproxy.io` simultaneously open 100 different TCP connections, each of which gets a different exit IP from BrightData's pool. One BrightData account → 100 unique concurrent exit IPs.

5000 workers × 80% premium + 20% free → ~4000 concurrent BrightData IPs + 1000 free overflow.

### Three tiers (line 117)

```
premiumPool = elite/residential rotating + paid webshare datacenter
freePool    = PROXYMAX scraped free proxies
```

`pickProxy()` at line 138 does 80/20 split via `poolIdx % 10 >= 8`. Premium is the workhorse, free is overflow.

### CDX FULL BLAST mode

Before downloading, get the list of every snapshot. Two stages:

1. **Page count**: one request for `?showNumPages=true` to learn how many pages exist.
2. **FULL BLAST page fetch**: ALL pages launched as goroutines simultaneously -- no semaphore, no concurrency limit. Each page gets 20 retries with 15s timeout (was 80 retries x 60s). Proxy pool provides natural backpressure via 1500+ proxies.

**Result: 35 pages/s** (was 0.43 pages/s with old 50-semaphore approach).

Output stored in `pageMap` (`sync.Map`), then deduped by `digest` -- CDX's `collapse=digest` only collapses *consecutive* duplicates, so cross-page dupes still exist.

CDX list cached at `recon-cache/wayback-index/<domain>.json`.

### Download phase (with S3 streaming)

`dl()` at line 574. For each entry:

```
1. Fast skip: if file with this CDX digest already exists on disk → mark done, skip
2. Up to 20 retries with proxy rotation
3. On X-Rl >= 13: rate-limit warning from upstream proxy. Park this proxy 30s, RETRY with another.
   IMPORTANT: do NOT recordSuccess here. Earlier bug: marking rate-limited proxies as
   successful pushed them up the rank → re-picked → infinite loop. (line 606-615)
4. On 429: park 30s, retry.
5. On 5xx: retry (transient Wayback overload).
6. On 4xx (404/403/410): mark done, don't retry next run.
7. On 200: S3 STREAM MODE — upload directly from RAM to S3 (no disk write).
   Acquires slot from 500-cap semaphore (backpressure if 500 uploads in flight).
   Uses shared http.Client with 500 MaxConnsPerHost connection pool.
```

`extFromMime()` (line 556) derives extension from CDX's `mimetype` field — no need to inspect body.

### S3 native streaming

`initS3()` creates a dedicated `http.Client` with aggressive connection pooling:
- 500 `MaxConnsPerHost` / 600 `MaxIdleConns` / 90s `IdleConnTimeout`
- 500 concurrent upload semaphore (500 x 200KB avg = ~100MB RAM cap)
- Backpressure: download goroutines block when all 500 slots occupied
- Progress tracking: `s3:OK 4521/892MB` appended to status line

### Resume manifest

`/home/claude-user/recon-cache/wayback-index/<domain>.downloaded.json` is a JSON array of every digest we've successfully downloaded or marked as 4xx-dead. Loaded at startup (`loadManifest()` line 488), filtered against the CDX list (line 1100) BEFORE queuing jobs. Instant resume — if Wayback added no new snapshots, the queue length is 0 and we exit immediately.

Flushed every 10s via `manifestFlusher()` and on exit.

### Dynamic re-ranking

`rerankPool()` runs every 60s (line 213). Computes `score = successRate*50 + (10000/avgMs)*50`, SOCKS5 bonus 1.5×. Sorts. Top scorers go to the front of `sortedPool`. Dead proxies tested every 30s by `healthChecker()` (line 258).

### State DB

Per-proxy stats persist across runs in SQLite (`/home/claude-user/wayback-dl/proxy-state.db`, line 310). On restart, prior scores load instantly so we don't have to re-learn which proxies are good.

### Output

Files streamed to S3 at `wayback/<domain>/<digest>.<ext>` (or local disk in non-S3 mode). Stats at `recon-cache/wayback-index/<domain>.stats.json` (downloaded/failed/skipped/retried/bytes/duration/speed).

Typical throughput: **542 files/sec sustained** (hilton.com benchmark), **337/s** (softswiss 71k files in 3m32s). Single-IP would do <10/sec before getting park-walled.

---

## proxy-router

**Source:** `/home/claude-user/wayback-dl/proxy-router.go` (405 lines)
**Purpose:** Standalone HTTP service tracking proxy exit IPs and Wayback rate limits.

### Why this exists

Wayback's per-IP rate limit is ~15 req/window. Two physically distinct proxies that share an exit IP (common with poorly-configured datacenter providers) BOTH count against the same 15. Naive proxy-rotation strategies don't notice this.

`proxy-router` does:
1. Discovers actual exit IP for each proxy via `http://157.230.183.139:6666/echo` (line 84).
2. Tracks request count per EXIT IP, not per proxy URL.
3. Parks an IP at 13 hits (2 below Wayback's 15) for `cooldownMin=5` minutes.
4. Exposes `GET /next` → next available proxy that maps to an unparked IP.
5. Exposes `POST /hit?ip=X` for clients to report after each Wayback request.

### Current status

The codebase currently has wayback-dl talking proxy management INTERNALLY (in its own `pickProxy`/`blacklistIP` logic). `proxy-router` is the older, externalized version of the same idea — kept around because some tools (and the `/api/proxy/health` endpoint) still query its `/stats` endpoint.

---

## unified-api

**Source:** `/home/claude-user/wayback-dl/unified-api.go` (514 lines)
**Purpose:** HTTP wrapper around the three historic-data tools (cdx-fast, vt-api, wayback-dl). Cache-first, SSE-streamed.

### Cache strategy

For each tool, check the cache file first. If present and not `?refresh=1`, return it. Otherwise, start a job, run the binary, populate the cache when it finishes.

| Tool | Cache file |
|---|---|
| cdx | `/home/claude-user/recon-cache/cdx-urls/<domain>.json` |
| vt | `/home/claude-user/recon-cache/vt-urls/<domain>.json` (managed by vt-api on :7771) |
| wayback | `/home/claude-user/recon-cache/wayback-index/<domain>.stats.json` |

### Job model

`Job` struct at line 46 holds `output []string` (capped at 1000 lines, rolling window) and `subs []chan string` (live subscribers). Every line printed by the wrapped binary goes through `addLine()` (line 64), which appends to history AND broadcasts to all subscribers.

### runStream (line 144)

```go
cmd := exec.Command(name, args...)
stdout, _ := cmd.StdoutPipe()
stderr, _ := cmd.StderrPipe()
cmd.Start()
go pump(stdout)  // each line → j.addLine
go pump(stderr)
wg.Wait()
cmd.Wait()
```

Both stdout and stderr pumped concurrently. Buffers sized at 256KB to handle long log lines.

### SSE subscriber (line 373)

When a client GETs `/job/<id>/stream`, `subscribe()` allocates a fresh `chan string` and seeds it with the entire output history. Each new line gets `select`-pushed (non-blocking, drops on full buffer). When the job ends, channels are closed and the SSE handler writes `event: done`.

### /all parallelism (line 288)

A single job runs cdx + vt + wayback in 3 goroutines. All output funnels into the same `Job.output` and same SSE stream, prefixed by `[cdx]`, `[vt]`, `[wayback]`. `wg.Wait()` then `finishJob()` marks the combined job done.

---

## Shared infrastructure

Every binary that uses proxies shares the same pool sources, in priority order:

1. **`/home/claude-user/wayback-dl/elite-proxies.txt`** — manually curated BrightData/IPRoyal/webshare endpoints, plus the residential rotating accounts.
2. **`http://192.34.62.213:8900/paid?token=...`** — proxy API returning newline-separated paid datacenter proxies.
3. **`http://192.34.62.213:8443/fastest?limit=99999&key=...`** — PROXYMAX free proxy scraper, returns JSON with `ms` (latency) ratings. Anything >5000ms dropped.

The 100× multiplication for rotating residential is the trick that gives most tools their unique-IP concurrency. Same idea everywhere it's used (wayback-dl: ×100, crawl-blast/cc-blast/otx-blast: ×50). The number was tuned per-tool based on observed concurrent-IP-per-account limits from BrightData.

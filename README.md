# recon-toolkit

A two-box JS/HTML recon system. A local Go HTTP API (`crawl-api`, port 7778) drives a DigitalOcean droplet over SSH; the droplet runs a stealth Chrome crawler, a MITM JS interceptor (`jxscout`), and a stack of URL-discovery binaries that pull from Google, Wayback, CommonCrawl, OTX, URLScan, VirusTotal, and Firecrawl. Everything that hits the wire goes through a residential proxy.

The output is the same shape every time: raw `.js` + `.html` files dropped on disk, deduped by URL path, ready to grep for secrets / endpoints / postMessage handlers. The pipeline does not extract findings; that's deliberate (`getFindings` is disabled in `api/main.go:196`). What you get is a high-recall capture of the JS surface of any web target.

## What makes it different

| | Typical recon | recon-toolkit |
|---|---|---|
| URL discovery | Sequential, one source | 8 sources in parallel, key-cycled (`/api/discover/all` returns in seconds) |
| Wayback CDX paging | Sequential w/ retries | Hedged 4-way mix of residential + datacenter, first winner |
| Wayback bulk download | `wget`-style, single IP | 5000 workers, 100-copy proxy multiplier, X-Rl-aware parking |
| Chrome crawl | Vanilla puppeteer | Stealth plugin loaded conditionally based on CF probe, streaming URL absorption |
| JS chunks | Whatever Chrome happens to load | MITM-recursive: jxscout sniffs every bundle and follows `import()` chunks itself |
| CF-walled pages | Just give up | Async Firecrawl fallback, then re-fetch `<script src>` through jxscout proxy |

## Two boxes

```
LOCAL                                DROPLET (64.227.9.11)
─────                                ──────────────────────
crawl-api  :7778  ──── ssh ────►    visit.sh + gather.sh
                                    3-visit.js (Chrome + stealth)
                                    jxscout    :8080 (MITM)
                                    tinyproxy  :9090 → webshare
                                    unified-api :7780  (historic)
                                    wayback-dl, cdx-fast, cc-blast,
                                    google-blast, vt-blast, etc.
```

The local box never touches the target — every binary runs on the droplet via `exec.Command("ssh", ...)` in `api/main.go:122`. All output files live on the droplet; the API just `ssh`s in to count or `cat` them.

## Quick start

The API is auth-gated. Token: `rcn_92a8f4d6e3b7c019_recon_toolkit` (see `api/main.go:988`). Send it as `Authorization: Bearer ...`.

```bash
TOKEN="rcn_92a8f4d6e3b7c019_recon_toolkit"

# 1) Probe a domain (≈200ms HEAD via droplet's exit IP)
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/probe?domain=bitstarz.com'
# → {"domain":"...", "cloudflare":true, "server":"cloudflare", "probe_ms":182}

# 2) Start a streaming gather+visit crawl (FAST mode default, returns immediately)
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/start?domain=bitstarz.com'
# → {"id":1, "domain":"...", "mode":"FAST", "tabs":"25", "status":"streaming", "poll":"GET /api/status/1"}

# 3) Poll
curl -H "Authorization: Bearer $TOKEN" \
  'http://localhost:7778/api/status/1'
# → {..., "status":"done", "pages":118, "js_files":847, "html_files":119, "cf_fallbacks":3}
```

## Reading the rest

| Doc | What |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Box layout, proxy chain, port map, streaming pipeline |
| [API.md](API.md) | Every endpoint on :7778 and :7780, with curl examples |
| [TOOLS.md](TOOLS.md) | Per-binary deep dive — proxy rotation, hedging, key throttling, dedup |
| [PIPELINE.md](PIPELINE.md) | End-to-end walkthrough of `/api/start?domain=X` |
| [CLOUDFLARE.md](CLOUDFLARE.md) | The CF bypass strategy and where it still loses |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Real bugs we hit and the fix for each |

## Source map

| Path (absolute) | Lines | Role |
|---|---|---|
| `/home/claude-user/recon-toolkit/api/main.go` | 1006 | The :7778 API. Every endpoint is one branch of `handler()`. |
| `/home/claude-user/recon-toolkit/droplet/3-visit.js` | 439 | Stealth-Chrome crawler with streaming seed absorption. |
| `/home/claude-user/recon-toolkit/droplet/visit.sh` | 41 | Wraps `3-visit.js`. Reaps zombies, pre-creates jxscout dirs. |
| `/home/claude-user/recon-toolkit/droplet/gather.sh` | 7 | Thin shim, `exec`s `1-discover.sh`. |
| `/home/claude-user/recon-toolkit/droplet/1-discover.sh` | 79 | Parallel sitemap + google + firecrawl, filtered through Python. |
| `/home/claude-user/recon-toolkit/firecrawl-map.go` | 141 | `/v1/map` instead of `/v1/crawl` — 26× faster. |
| `/home/claude-user/wayback-dl/unified-api.go` | 514 | The :7780 API. Caches CDX/VT/wayback results on disk, streams jobs via SSE. |
| `/home/claude-user/wayback-dl/main.go` | 1154 | wayback-dl downloader. Pool of 100-copy residential proxies. |
| `/home/claude-user/wayback-dl/proxy-router.go` | 405 | IP-aware rate-limit park/unpark service. |
| `/home/claude-user/fast-gau/cmd/*/main.go` | ~2900 | 8 URL-discovery binaries (`google-blast`, `cdx-fast`, etc.) |

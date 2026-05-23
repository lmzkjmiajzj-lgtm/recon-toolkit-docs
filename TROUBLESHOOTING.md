# Troubleshooting

Real bugs, real fixes, real damage. Each section: what broke, how we noticed, what's in the code now to prevent it.

---

## 1. jxscout rename fails silently when parent dir missing

**Damage:** 7bitcasino.com showed 0 JS captures after a 5-minute crawl. Chrome happily visited 100+ pages. jxscout daemon showed no errors. Disk was empty.

**Root cause:** jxscout writes files in two stages: first to `~/.jxscout-pro/projects/recon-all/temp_static_assets/<host>/<path>/file`, then `rename()` into `~/jxscout-pro/recon-all/static_assets/current/js_and_html/<host>/<path>/file`. The rename uses POSIX `rename(2)` which **does not create the destination parent directory**. If `<host>/<path>/` doesn't exist on the dest side, the rename returns ENOENT and jxscout swallows the error.

For a fresh domain, the entire `<host>/` tree doesn't exist on the dest side until something creates it. Chrome visits → temp files written → rename fails → silent loss.

**Fix (two layers):**

Layer 1 (`droplet/visit.sh:34`) — pre-create top-level dirs before launching Chrome:
```bash
JX_BASE="/home/claude-user/jxscout-pro/recon-all/static_assets/current/js_and_html"
mkdir -p "$JX_BASE/$DOMAIN" "$JX_BASE/www.$DOMAIN" 2>/dev/null
```

Layer 2 (`droplet/3-visit.js:282`) — pre-create per-URL dirs inside `visit()`:
```js
const u = new URL(url);
let p = u.pathname.replace(/\/+$/, "");
const dir = `${ASSETS_DIR}/current/js_and_html/${u.hostname}${p}`;
fs.mkdirSync(dir, { recursive: true });
```

Layer 3 (`droplet/3-visit.js:225`) — background rsync mirror every 1.5s. Recursively copies the dir TREE (no files, `-f"+ */" -f"- *"`) from temp_static_assets to the dest. Catches anything that jxscout discovers via recursive chunk fetching (which we don't get to pre-create-for because we don't know about those URLs).

```js
const dirMirrorTimer = setInterval(() => {
  require("child_process").execSync(
    `rsync -a -f"+ */" -f"- *" "${TEMP_ROOT}/" "${DEST_ROOT}/" 2>/dev/null || true`,
    { stdio: "ignore" }
  );
}, 1500);
```

The three layers overlap on purpose. Layer 1 handles the root path. Layer 2 handles known URLs Chrome visits. Layer 3 handles unknown chunk paths jxscout discovers recursively.

---

## 2. Chrome zombies blocking new launches

**Symptom:** Second or third invocation of `visit.sh` fails with `Failed to launch browser process`, `SingletonLock` errors, or `chrome failed to bind to socket`. snap-confined chromium can't launch when prior procs hold the user-data-dir lock.

**Root cause:** When `visit.sh` is killed (or `3-visit.js` crashes), Chrome subprocesses can survive as zombies. Their PID stays in `/proc/<pid>/`, holding the user-data-dir lock. snap chromium's confinement means it can't override these locks.

**Fix (`droplet/visit.sh:14`):**
```bash
ACTIVE_CACHES=$(pgrep -af '3-visit.js' | grep -oE 'chrome-cache-[a-z0-9.-]+-[0-9]+' | sort -u)
for proc in $(pgrep chromium); do
  pdir=$(grep -oE 'user-data-dir=[^ ]+' /proc/$proc/cmdline | head -1 | sed 's|user-data-dir=||')
  cache_id=$(basename "$pdir")
  if [ -n "$cache_id" ] && ! echo "$ACTIVE_CACHES" | grep -q "^$cache_id$"; then
    kill -9 $proc 2>/dev/null
  fi
done

# Also clean stale cache dirs
for d in /tmp/chrome-cache-*; do
  pid=$(echo "$d" | grep -oE '[0-9]+$')
  if [ -z "$pid" ] || ! kill -0 "$pid" 2>/dev/null; then
    rm -rf "$d"
  fi
done
```

The key insight: each `3-visit.js` invocation uses a PID-suffixed cache dir (`/tmp/chrome-cache-recon-all-<pid>`). So we can grep `pgrep -af '3-visit.js'` for currently-running node procs, extract their cache IDs, and any chromium with a different cache ID is orphaned. Kill those.

Without this, a manual SIGTERM to one crawl breaks every subsequent crawl until reboot.

---

## 3. Streaming loop early-exit when root extracts 0 children

**Symptom:** On CF-walled sites, Chrome visits root, gets challenge HTML, extracts 0 links, queue is empty, idle timer triggers, crawl exits after 30 seconds with 1 page visited.

**Root cause (early version):** Main loop exit condition was `queue empty AND no batch processed in IDLE_MS`. When root was the only seed and CF blocked the page, the BFS link extraction returned 0 links, queue stayed empty, and IDLE_MS triggered before gather had time to add URLs to the seed file.

**Fix:** Idle timer is keyed off `lastSeedGrowMs`, which gets updated by:
1. The 4s seed-poll absorbing new URLs from the file (`3-visit.js:64`).
2. DEEP-mode BFS link extraction adding URLs (`3-visit.js:372`).

```js
if (added) {
    lastSeedGrowMs = Date.now();
    console.log(`[stream] +${added} new URLs absorbed from seed file (queue=${queue.length})`);
}
```

And the loop check (`3-visit.js:422`):
```js
const idle = Date.now() - lastSeedGrowMs;
if (idle > IDLE_MS) break;        // IDLE_MS = 45000
await new Promise(r => setTimeout(r, 4000));
```

45 seconds of idle (no seed file growth, no BFS growth) before exit. Gives gather time to finish even on slow URL sources.

---

## 4. Env vars don't propagate through `gather.sh & visit.sh`

**Symptom:** Setting `FAST=0` via `ssh "FAST=0 visit.sh ..."` worked, but the compound form `ssh "gather.sh & FAST=0 visit.sh ; wait"` did NOT respect FAST=0 — visit.sh always saw FAST as unset (defaulting to FAST=1 fast mode).

**Root cause:** `ssh "X=Y cmd1 & cmd2"` is interpreted by bash as `(X=Y cmd1) & cmd2`. The env var attaches to cmd1, not cmd2. Trying `ssh "export X=Y; cmd1 & cmd2"` also failed in some shells because `&` creates a subshell that doesn't inherit shell-level state cleanly across all bash versions.

**Fix (`api/main.go:323`):** Build the env-var prefix as a string and concatenate it INTO the command that needs it:
```go
envPrefix := ""
if mode == "fast" { envPrefix += "FAST=1 " } else { envPrefix += "FAST=0 " }
if maxPages != "" { envPrefix += fmt.Sprintf("MAX_PAGES=%s ", maxPages) }

ssh(fmt.Sprintf(
    "gather.sh %s > log & %svisit.sh %s %s > log ; wait",
    domain, envPrefix, domain, tabs))
```

Rendered: `gather.sh foo.com > log & FAST=1 MAX_PAGES=200 visit.sh foo.com 25 > log ; wait`

This is the bash inline-env form — the assignment is part of the simple command, applies only to that command, and works inside `&` subshells.

Code comment on `api/main.go:321`:
```go
// Inline env-var assignment per command — bash's `X=Y cmd` syntax
// works inside `&` subshells too, unlike export.
```

---

## 5. setInterval prevents node exit

**Symptom:** `node 3-visit.js` finishes the main loop, prints "DONE: ...", but the process doesn't exit. Shows up as a stuck node in `ps`. SSH connection from crawl-api stays open indefinitely. Eventually the SSH server times out and the goroutine hangs.

**Root cause:** Node's event loop stays alive as long as any timer is registered. We have two `setInterval`s:
- `seedPollTimer` (line 48) — re-reads seed file every 4s.
- `dirMirrorTimer` (line 225) — rsyncs every 1.5s.

`browser.close()` returns. Main async function resolves. But the timers keep node alive forever.

**Fix:** Two layers.

Layer 1 — explicit `clearInterval` at end of main loop:
```js
clearInterval(ticker);
clearInterval(seedPollTimer);
clearInterval(dirMirrorTimer);
```

Layer 2 — `process.exit(0)` as the final defensive call (`3-visit.js:438`):
```js
console.log(`DONE: ...`);
await browser.close();
process.exit(0);  // defensive — kill any lingering timers/promises
```

The `process.exit` is belt-and-suspenders. Promise rejections in the firecrawl-async branch can leave dangling state; the explicit exit guarantees clean shutdown.

---

## 6. Firecrawl /v1/crawl took 211s — /v1/map takes 8s

**Symptom:** `1-discover.sh` total time was dominated by Firecrawl. 200+ seconds per domain just for URL discovery, mostly waiting on Firecrawl's `/v1/crawl` to render and follow links.

**Root cause:** `/v1/crawl` actually renders pages (full browser, JS execution, link following) and returns content. That's the right tool for content scraping but wildly overkill for URL discovery.

**Fix:** Switched to `/v1/map` (`firecrawl-map.go`):

```go
body := json.Marshal(map[string]interface{}{
    "url":   url,
    "limit": 300,
})
req := POST "https://api.firecrawl.dev/v1/map" with body
```

`/v1/map` returns a flat URL list — Firecrawl's internal crawler runs against their pre-built index. ~5-8s per call. Multiplied across 16 parallel sub-path calls, total still ~8s. **26× speedup, no recall loss for the discovery phase.**

Comment in code (`firecrawl-map.go:1`):
```
// firecrawl-map — uses /v1/map (5s per call) instead of /v1/crawl (210s)
```

---

## 7. Stealth Chrome anomaly threshold was 20% — bitstarz sits at 11%

**Symptom:** On bitstarz.com, the per-page CF check disabled itself early in the crawl, then pages later in the run got CF-walled with no fallback fired.

**Root cause:** The threshold was `CF_DISABLE_THRESHOLD = 0.20` — if <20% of sampled pages were CF, the check would turn off (assumption: "we got past the wall, it's a clean site").

But bitstarz.com has scattered CF challenges — ~11% of pages. Below 20%, so check disabled after the small initial sample. The 89% of clean pages were fine; the 11% later-page CF walls got missed.

**Fix (`3-visit.js:191`):**
```js
const CF_SAMPLE_MIN = 60;           // was 20 — bigger sample
const CF_DISABLE_THRESHOLD = 0.02;  // was 0.20 — only disable if truly clean
                                    // bitstarz had 11% — keep checking that
```

Now we need 60 pages of evidence AND <2% CF rate before disabling. Cost: ~10ms/page extra DOM eval on CF-probed sites. Benefit: 11% of pages on bitstarz now get their Firecrawl fallback.

---

## 8. wayback-dl rate-limit-warning successful-mark feedback loop

**Symptom:** wayback-dl downloads stalled at high failure rate. Same set of proxies kept getting picked despite being rate-limit-warned.

**Root cause (wayback-dl/main.go:604):** When Wayback returns `X-Rl >= 13` (warning that next request will be rate-limited), the code originally did:
```go
if rl >= rlPark {
    r.Body.Close()
    recordSuccess(p, ms)   // ← BUG
    blacklistProxy(p, 30)
    continue
}
```

`recordSuccess` increments `TotalHits` and updates `AvgMs` — which `rerankPool()` uses to compute proxy scores. Rate-limited proxies got rank-boosted because they "responded fast" (their response was a warning, no body). Higher score → picked more often → more rate limits.

**Fix:**
```go
if rl >= rlPark {
    r.Body.Close()
    recordFail(p)          // mark as failure, not success
    blacklistProxy(p, 30)
    continue
}
```

Comment in the code: `// BUG FIX: don't recordSuccess here, the proxy gave us NO data. // Recording success made rate-limited proxies rank high → picked again → infinite loop.`

---

## 9. CDX `collapse=digest` only collapses CONSECUTIVE duplicates

**Symptom:** wayback-dl was downloading the same digest 5-10× when it appeared at multiple non-adjacent timestamps. Wasted bandwidth, wasted proxy budget.

**Root cause:** The `collapse=digest` CDX parameter only collapses adjacent rows with the same digest. If `digest_A` appears at timestamps 2010, 2015, then 2018, then 2010 again (timeline ordering quirks), they don't all collapse.

**Fix (wayback-dl/main.go:1000):** Manual dedup after fetching all CDX pages:
```go
seen := make(map[string]bool, len(entries))
deduped := entries[:0]
for _, e := range entries {
    if e.D == "" {
        deduped = append(deduped, e)
        continue
    }
    if seen[e.D] { continue }
    seen[e.D] = true
    deduped = append(deduped, e)
}
entries = deduped
```

Typical reduction: 30-50% fewer entries to download. On a domain with 200K CDX rows, that's ~80K skipped fetches.

---

## 10. Quick health checks

```bash
TOKEN="rcn_92a8f4d6e3b7c019_recon_toolkit"

# Is crawl-api up?
curl -s 'http://localhost:7778/' | jq .service
# → "recon-toolkit crawl-api"

# Is jxscout up on the droplet?
curl -s -H "Authorization: Bearer $TOKEN" 'http://localhost:7778/api/proxy/health' | jq
# → {jxscout_alive: true, tinyproxy_alive: true, current_exit_ip: "..."}

# Is unified-api up?
curl -s -H "Authorization: Bearer $TOKEN" 'http://localhost:7778/api/unified/status' | jq

# How many domains crawled total?
curl -s -H "Authorization: Bearer $TOKEN" 'http://localhost:7778/api/domains' | jq '.domains | length'

# Tail a live crawl
ssh claude-user@64.227.9.11 'tail -f /tmp/visit-bitstarz.com.log'

# What's stake.com captured count?
curl -s -H "Authorization: Bearer $TOKEN" 'http://localhost:7778/api/stats/stake.com' | jq
```

If `/api/proxy/health` says jxscout dead: `ssh claude-user@64.227.9.11 'bash /home/claude-user/recon-toolkit/droplet/jxscout-daemon.sh restart'`.

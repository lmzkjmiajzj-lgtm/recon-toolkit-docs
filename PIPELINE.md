# Pipeline: `/api/start?domain=X` end-to-end

This is the canonical recon flow. Walking it through line-by-line clarifies what every other endpoint is doing in shorter form.

## 1. HTTP arrives

```
GET /api/start?domain=bitstarz.com&mode=fast HTTP/1.1
Authorization: Bearer rcn_92a8f4d6e3b7c019_recon_toolkit
```

`authMiddleware` (`api/main.go:990`) checks the bearer. `handler()` matches the path at `api/main.go:270`.

## 2. Parse + defaults

```go
domain := r.URL.Query().Get("domain")        // "bitstarz.com"
mode   := r.URL.Query().Get("mode")          // "fast" (default if empty)
tabs   := r.URL.Query().Get("tabs")          // "25" (default for fast)
maxPages  := r.URL.Query().Get("max_pages")  // "" (use script default of 200)
dropMinJS := r.URL.Query().Get("drop_min_js") // ""
```

Defaults at `api/main.go:276-289`.

## 3. Build env-var prefix

```go
envPrefix := "FAST=1 "
// if maxPages set:    envPrefix += "MAX_PAGES=N "
// if dropMinJS set:   envPrefix += "FAST_DROP_MIN_JS=N "
```

The prefix gets concatenated *into* the bash command string (line 324) rather than passed via env on the ssh call. Reason: `ssh ... env FAST=1 cmd` would set the env only for the outermost shell, NOT propagate into background subshells. The inline `FAST=1 visit.sh ...` form is bash syntax that explicitly applies only to that command and works in `&`-backgrounded subshells.

## 4. Allocate job + return immediately

```go
job := &CrawlJob{
    ID: nextID, Domain: domain, Status: "streaming",
    Mode: "FAST", Tabs: 25, MaxPages: 200,
}
jobs[nextID] = job
nextID++
job.StartedAt = time.Now()

go func() { … the actual work … }()

json.NewEncoder(w).Encode(map[string]interface{}{
    "id":     job.ID,
    "status": "streaming",
    "poll":   fmt.Sprintf("GET /api/status/%d", job.ID),
})
```

Response goes back in <10 ms.

## 5. Goroutine — write seed file

```go
ssh(fmt.Sprintf("echo 'https://%s/' > /tmp/urls-%s.txt", domain, domain))
```

The seed file MUST exist before `visit.sh` checks for it (`visit.sh:38` will `touch` it if missing, but writing the root URL is cleaner). On the droplet, `/tmp/urls-bitstarz.com.txt` now contains:

```
https://bitstarz.com/
```

## 6. Goroutine — fire the combined gather+visit

This is the load-bearing line (`api/main.go:323`):

```go
ssh(fmt.Sprintf(
    "/home/claude-user/gather.sh %s > /tmp/gather-%s.log 2>&1 & %s/home/claude-user/visit.sh %s %s > /tmp/visit-%s.log 2>&1 ; wait",
    domain, domain, envPrefix, domain, tabs, domain))
```

Rendered, the bash command is:

```bash
/home/claude-user/gather.sh bitstarz.com > /tmp/gather-bitstarz.com.log 2>&1 & FAST=1 /home/claude-user/visit.sh bitstarz.com 25 > /tmp/visit-bitstarz.com.log 2>&1 ; wait
```

Two processes spawned simultaneously. `wait` blocks until both finish. The SSH connection holds open the entire time.

## 7. gather.sh

`/home/claude-user/gather.sh` is one line: `exec /home/claude-user/1-discover.sh "$DOMAIN"`. So we're really running `1-discover.sh`.

```bash
# 1-discover.sh
set -e
DOMAIN="bitstarz.com"
OUT="/tmp/urls-bitstarz.com.txt"
> "$OUT"     # ← truncates the seed file we just wrote!
```

Wait — we just put the root URL in there, and `1-discover.sh` truncates it. That's intentional. The root URL was for Chrome to start visiting *immediately* (it reads the file at startup). Once gather finishes and writes the full list (line 44 of `1-discover.sh`), Chrome's seed-polling loop picks up the new URLs.

But what if gather truncates the file BEFORE Chrome has read it? Chrome reads the file at `3-visit.js:41`:

```js
try { seeds = fs.readFileSync(SEED, "utf8").trim().split("\n").filter(Boolean); } catch(e) {}
if (!seeds.length) seeds = [`https://${DOMAIN}/`];
```

If Chrome opened the file in the brief window between `echo` and truncate, it has the URL. If it opened after truncate but before gather's writes, it falls back to `https://${DOMAIN}/` on line 42. Either way, Chrome starts on the root.

### gather work happens in parallel inside 1-discover.sh

```bash
(sitemap fetch + recurse) > /tmp/sitemap-bitstarz.com.txt &
(google-blast bitstarz.com /tmp/google-bitstarz.com.txt) &
(firecrawl-map bitstarz.com /tmp/firecrawl-bitstarz.com.txt) &
wait
cat /tmp/sitemap-*.txt /tmp/google-*.txt /tmp/firecrawl-*.txt > /tmp/urls-bitstarz.com.txt
# then python3 filters to main-domain + dedupes paths
```

Sitemap fetch tries 4 common paths, parses both flat `<loc>` lists AND nested sitemap indexes. google-blast fires 56 dorks × 2 backends. firecrawl-map fires 16 parallel /v1/map calls. All finish around the same time (8-30s).

Final filtering (line 48-77 of `1-discover.sh`) is Python inline:
- Drops non-http(s) URLs
- Drops non-main-domain URLs (strict equality on hostname after stripping www)
- Drops noise extensions (.jpg/.pdf/.zip/.woff etc)
- Dedupes by `(path, query)` tuple — so `/foo` and `/foo?utm=x` are different but `/foo?a=1` seen twice is one entry
- Always ensures `https://<domain>/` is first

Result: `/tmp/urls-bitstarz.com.txt` now has 200-1500 main-domain URLs.

## 8. visit.sh

Meanwhile (and continuing after), `visit.sh` is running:

```bash
# visit.sh (paraphrased)
DOMAIN=$1; TABS=$2; SEED=/tmp/urls-$DOMAIN.txt

# Safety checks
ss -tln | grep -q ':8080 ' || { echo "FATAL: jxscout not running"; exit 1; }
ss -tln | grep -q ':9090 ' || { echo "FATAL: tinyproxy not running"; exit 1; }

# Reap chrome zombies (multi-step, see TROUBLESHOOTING.md)
# Pre-create jxscout destination dirs (the 7bitcasino fix)
mkdir -p "$JX_BASE/$DOMAIN" "$JX_BASE/www.$DOMAIN"

# Ensure seed file exists
[ -f "$SEED" ] || touch "$SEED"

# Hand off to node
exec node 3-visit.js "$DOMAIN" "$TABS" "$SEED"
```

The pre-flight is critical — see [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for why each step exists. After exec, the bash process is replaced by node.

## 9. 3-visit.js startup

```js
const DOMAIN = "bitstarz.com";
const TABS = 25;
const SEED = "/tmp/urls-bitstarz.com.txt";
const FAST = true;                  // process.env.FAST !== "0"
const MAX_PAGES = 200;
const PAGE_TIMEOUT_MS = 4000;
const POST_LOAD_WAIT_MS = 1500;

// Load Firecrawl keys for CF fallback (147 keys)
FC_KEYS = fs.readFileSync("/home/claude-user/firecrawl-keys.txt", "utf8").split("\n")...

// Read initial seeds
seeds = [...] // whatever's in the file (likely just root URL at this point)
queue = [...seeds];

// Start seed-polling timer (every 4s)
setInterval(() => { read SEED, push new lines into queue }, 4000);

// Start dir-mirror timer (every 1.5s)
setInterval(() => { rsync temp_static_assets/ → static_assets/current/js_and_html/ }, 1500);
```

The dir-mirror is the jxscout-rename-fix safety net — explained in TROUBLESHOOTING.md.

## 10. CF probe + browser launch

```js
const probe = await probeCloudflare(DOMAIN);   // HEAD request, ~150ms
const CF_DOMAIN = probe.isCf;                  // true for bitstarz

if (CF_DOMAIN) {
    puppeteer.use(StealthPlugin());            // load stealth ONLY if needed
} else {
    cfDetectEnabled = false;                   // skip per-page CF checks
}

const effectiveTabs = CF_DOMAIN ? min(TABS, 15) : min(TABS, 30);
// → 15 tabs for bitstarz (CF site)

const browser = await puppeteer.launch({
    executablePath: "/usr/bin/chromium-browser",
    userDataDir: CACHE_DIR,                    // /tmp/chrome-cache-recon-all-<pid>
    args: [
        "--proxy-server=http://127.0.0.1:8080",   // jxscout MITM
        "--ignore-certificate-errors",            // trust jxscout's self-signed cert
        "--no-sandbox",
        "--disable-blink-features=AutomationControlled",
        // ... etc
    ],
});
```

Stealth plugin is loaded conditionally — saves ~100ms/page overhead on clean sites. The `--proxy-server` arg routes every Chrome request through jxscout.

## 11. Main loop

```js
while (true) {
    if (visited.size >= MAX_PAGES) break;

    // FAST-mode drop check after 30 pages
    if (FAST && !dropChecked && visited.size >= 30) {
        const got = jsCount() - jsAtStart;
        if (got < 20) {
            console.log("[drop] aborting — only 12 JS after 30 pages");
            break;
        }
    }

    // Grab a batch
    const batch = [];
    for (let i = 0; i < effectiveTabs && queue.length > 0 && ...; i++) {
        batch.push(queue.shift());
    }

    if (batch.length) {
        await Promise.all(batch.map(visit));     // 15 tabs in parallel
        continue;
    }

    // Queue empty — check if we should exit
    if (Date.now() - lastSeedGrowMs > 45000) break;
    await sleep(4000);                            // give gather time to add more
}
```

## 12. visit() per page

```js
async function visit(url) {
    visited.add(url);

    // 12a. Pre-create jxscout dest dir (the 7bitcasino fix, again)
    mkdirSync(`${ASSETS_DIR}/current/js_and_html/${u.hostname}${u.pathname}`, { recursive: true });

    const page = await browser.newPage();

    // 12b. Block images/fonts/media (faster, smaller, doesn't affect JS capture)
    page.on("request", req => {
        if (["image","font","media"].includes(req.resourceType())) req.abort();
        else req.continue();
    });

    // 12c. Navigate
    const response = await page.goto(url, {
        waitUntil: FAST ? "domcontentloaded" : "networkidle2",
        timeout: PAGE_TIMEOUT_MS,
    });

    // 12d. Brief settle window for late chunks
    await sleep(POST_LOAD_WAIT_MS);   // 1500ms in FAST

    // 12e. CF wall check (if enabled)
    if (cfDetectEnabled) {
        const status = response?.status();
        let isCf = status === 403 || status === 503 || status === 429;
        if (!isCf && (!FAST || CF_DOMAIN)) {
            const html = await page.content();
            isCf = isCfChallenge(html);
        }
        if (isCf) {
            // Fire Firecrawl fallback ASYNC — never blocks
            firecrawlFetch(url).then(fcHtml => {
                if (fcHtml && !isCfChallenge(fcHtml)) {
                    saveHtmlToJxscout(url, fcHtml);
                    pushJsThroughJxscout(url, fcHtml);   // re-fetch JS via jxscout
                    cfFallbacks++;
                }
            });
        }
    }

    // 12f. DEEP-only: scroll + hover + BFS
    if (!FAST) {
        await page.evaluate(() => window.scrollTo(0, document.body.scrollHeight/2));
        await sleep(600);
        await page.evaluate(() => window.scrollTo(0, document.body.scrollHeight));
        await sleep(800);
        // hover nav items, extract <a href> links, push to queue
    }

    await page.close();
}
```

## 13. What jxscout does meanwhile

Every Chrome request flows through jxscout (`--proxy-server`). jxscout:
1. Captures the response body.
2. If JS — parses for `import("./X.js")`, `modulepreload`, sourcemap refs.
3. For each chunk URL found — fetches through itself (same proxy chain).
4. Writes file to `~/.jxscout-pro/projects/recon-all/temp_static_assets/<host>/<path>/<file>`.
5. Renames into `~/jxscout-pro/recon-all/static_assets/current/js_and_html/<host>/<path>/<file>`.

The rename step is where things historically broke (7bitcasino) — fixed by the pre-creation of dest dirs at step 12a AND the 1.5s rsync mirror at step 9.

## 14. End of crawl

```js
console.log(`  DONE: visited=${visited.size} ok=${ok} err=${err} cf_fallbacks=${cfFallbacks}`);
await browser.close();
process.exit(0);   // defensive — kill any lingering timers
```

The `process.exit(0)` is defensive. Without it, the `setInterval` timers (seed poll + dir mirror) would prevent node from exiting cleanly. See TROUBLESHOOTING.md.

## 15. Back in Go-land

The ssh call returns. The goroutine continues:

```go
js, html := countFilesForDomain("recon-all", domain)
// ssh "find ~/jxscout-pro/recon-all/static_assets -path '*bitstarz.com*' -name '*.js' | wc -l"
job.JSFiles = js
job.HTMLFiles = html

enrichJobFromLog(job, domain)
// ssh "cat /tmp/visit-bitstarz.com.log"
// parses lines for "[probe] cloudflare=true", "[config] MODE=FAST",
// "[drop]", "DONE: visited=N ... cf_fallbacks=M"
// → populates job.CFDetected, ProbeMs, Mode, Dropped, CFFallbacks

job.Status = "done"
job.DoneAt = time.Now()
job.Duration = job.DoneAt.Sub(job.StartedAt).Round(time.Second).String()
```

## 16. Client polls and gets the final state

```bash
curl -H "$AUTH" 'http://localhost:7778/api/status/7'
```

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

Files are on the droplet at `~/jxscout-pro/recon-all/static_assets/current/js_and_html/bitstarz.com/.../`. The client can read individual files via `GET /api/js-content/bitstarz.com/<path>`, or rsync the directory back.

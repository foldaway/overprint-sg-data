# Overprint SG — Public Data (`overprint-sg-data`)

Public metadata records and derived analytical outputs for **Overprint SG**, tracking themes, overused phrases, and media attention across Singapore news outlets over time.

- **Code repository:** `overprint-sg` (`@overprint/scraping-worker`, `@overprint/pipeline`, `@overprint/schema`, `@overprint/web`)
- **Data repository:** `overprint-sg-data` (seeded from `infra/data-repo/` in the code repository)
- **What is collected (v1):** Normalized article metadata — headlines (`title`), one-line summaries (`standfirst`), canonical URLs, timestamps, outlet identifiers, section tags, and editorial format classifications. **No full article bodies are stored.**

---

## 1. Salience Framing and Scope

> **Salience, not intent:** Overprint SG measures **how much media attention topics, words, and phrases receive over time**, overall and per outlet — **not** what any editor, journalist, or policymaker intended.

Key methodological caveats for v1:
- **Metadata only:** All counts and rankings operate on headlines and one-line standfirsts. Full article text is not collected in v1 (for outlets such as *The Independent Singapore* and *AsiaOne* whose RSS feeds carry full text, collection truncates descriptions to the first sentence).
- **Editorial format separation:** Commentary, explainers, columns, and lifestyle items are retained and tagged via `format` so default per-outlet phrase rankings can isolate `format = "news"` while still allowing separate analysis of commentary trends. Live blogs are excluded at collection time.
- **Wire copy in business feeds:** Without article bodies, v1 cannot reliably separate syndicated agency copy (such as Reuters, AFP, or Bloomberg) inside Business feeds. Asia and World feeds are excluded to minimise agency spillover.

---

## 2. Repository Layout

```text
overprint-sg-data/
  meta/
    {source}/
      {YYYY}/
        {MM}.jsonl          # Monthly deduplicated metadata records (SGT year/month)
  processed/                # Future pipeline outputs (Phase 4+)
    {period}/
      {all|source}/
        phrases.json        # N-gram counts and log-odds keyness rankings
        topics.json         # Topic clusters and monthly trend series
        stories.json        # Cross-outlet story clusters
        cards.json          # Precomputed Wrapped summary card payloads
  .github/
    workflows/
      daily.yml             # Scheduled daily ingestion (01:15 SGT) + manual backfill
  LICENSE                   # CC BY 4.0 for derived datasets; publisher IP notice
  README.md                 # Data dictionary, methodology, and setup runbook
```

---

## 3. Data Dictionary (`schema_version = 1`)

Every line in `meta/{source}/{YYYY}/{MM}.jsonl` is a UTF-8 JSON object validated against `packages/schema/record.schema.json` (`additionalProperties: false`). All **12 fields** are required keys on every record (nullable fields use JSON `null` rather than key omission):

| Field | JSON Type | Nullable | Constraints / Enum | Description |
|---|---|---|---|---|
| `id` | `string` | No | `^[0-9a-f]{40}$` | Lowercase 40-character hexadecimal SHA-1 digest of the canonical `url`. Primary deduplication key across feeds, D1 staging, and monthly JSONL files. |
| `native_id` | `string \| null` | Yes | — | Outlet-native article identifier extracted from feed GUID or URL when available (e.g. `"6638896"` on CNA), or `null` when unavailable. |
| `source` | `string` | No | `"cna"` \| `"st"` \| `"asiaone"` \| `"independent"` \| `"mothership"` | Canonical outlet identifier: Channel NewsAsia (`cna`), The Straits Times (`st`), AsiaOne (`asiaone`), The Independent Singapore (`independent`), or Mothership (`mothership`). |
| `sections` | `string[]` | No | `minItems: 1`, `uniqueItems: true`, items `minLength: 1` | Distinct section feeds where the article was observed (e.g. `["singapore"]` or `["singapore", "business"]`), union-merged in order of discovery. |
| `subsection` | `string \| null` | Yes | — | Fine-grained outlet subsection when derivable (e.g. `"courts-crime"` from Straits Times URL paths `/singapore/<subsection>/`), or `null`. |
| `format` | `string` | No | `"news"` \| `"commentary"` \| `"explainer"` \| `"column"` \| `"lifestyle"` | Editorial format assigned from outlet-specific URL and headline rules (defaults to `"news"`). |
| `url` | `string` | No | `^https?://` | Canonical HTTP(S) article URL with scheme and hostname lowercased and query string (`?...`) and fragment (`#...`) removed. |
| `title` | `string` | No | `minLength: 1` | Single-line plain-text headline (HTML tags stripped, HTML entities decoded, whitespace collapsed and trimmed). |
| `standfirst` | `string` | No | — | Single-line plain-text summary/excerpt (`""` when the outlet provides none; truncated to the first sentence for full-text feeds). |
| `published_at` | `string \| null` | Yes | `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?Z$` | Publication timestamp normalized to UTC ISO-8601 (`Z`), or `null` when missing or unparseable in the upstream feed/page. |
| `fetched_at` | `string` | No | `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?Z$` | Earliest UTC ISO-8601 (`Z`) timestamp at which the scraping Worker collected the record. |
| `schema_version` | `integer` | No | `const: 1` | Schema version integer (`1`). |

### Example JSONL Record

```json
{"id":"8b14e0a0e1d7a2b57f3d58989b413918fb6629f1","native_id":"6638896","source":"cna","sections":["singapore","business"],"subsection":null,"format":"news","url":"https://www.channelnewsasia.com/singapore/example-story-6638896","title":"Example headline from Singapore feed","standfirst":"One-line summary cleaned of HTML entities and extra whitespace.","published_at":"2026-12-15T13:11:55Z","fetched_at":"2026-12-15T14:00:03Z","schema_version":1}
```

---

## 4. Collection, SGT Bucketing, and Deduplication Methodology

### 4.1 Canonical URL and `id` Generation
1. Trim whitespace and parse the raw link as an `http:` or `https:` URL.
2. Strip any query parameters (`url.search = ""`) and fragment (`url.hash = ""`), producing the canonical `url`.
3. Compute `id = sha1(canonical_url)` as a 40-character lowercase hexadecimal digest.

### 4.2 Timezone Handling and Singapore Time (`UTC+8`) Bucketing
- **Storage in UTC:** `published_at` and `fetched_at` are always stored in UTC (`...Z`).
- **Daily export window (`UTC+8`):** `GET /export?date=YYYY-MM-DD` on the Cloudflare Worker returns all staged D1 rows whose `updated_at` falls in the half-open Singapore Time (`UTC+8`) day `[YYYY-MM-DDT00:00:00+08:00, next-day 00:00:00+08:00)` (i.e. `16:00:00Z` on the prior UTC day through `16:00:00Z` on `YYYY-MM-DD`).
- **Monthly file bucketing (`UTC+8`):** `overprint_pipeline.ingest.record_bucket_path` converts `published_at` (falling back to `fetched_at` if `published_at` is `null`) to Singapore Time (`UTC+8`) and writes the record into `meta/{source}/{YYYY}/{MM}.jsonl`. For example, a record published at `2026-12-31T17:05:00Z` (`2027-01-01T01:05:00+08:00`) is stored in `meta/{source}/2027/01.jsonl`.

### 4.3 Two-Stage Deduplication and Partial-Failure Recovery
1. **Worker D1 Staging (hourly):** The Cloudflare Worker polls all configured feeds hourly (`0 * * * *`). New articles are inserted with `updated_at = fetched_at`. When an incoming article matches an existing `id` in D1, all first-seen fields (including `fetched_at`) are kept; only when the article appears in a new section is `sections` union-merged and `updated_at` bumped, so the cross-section update is re-exported on that day's run.
2. **Pipeline JSONL Upsert (daily):** At `01:15` SGT (`17:15` UTC), `.github/workflows/daily.yml` fetches the previous SGT day's records and upserts them by `id` into `meta/{source}/{YYYY}/{MM}.jsonl`. Existing `sections` are union-merged with incoming `sections`, records are sorted deterministically by `(published_at ?? fetched_at, id)` ascending, and files are replaced atomically.
3. **Missing-source exit code (`2`):** `overprint_pipeline.daily` checks that all 5 expected sources (`cna,st,asiaone,independent,mothership`) yielded at least one record. If one or more outlets return zero records, `daily.py` writes all healthy outlets' JSONL updates and exits with code `2`. `daily.yml` commits and pushes `meta/` changes whenever the exit code is `0` or `2`, then exits with `2` so GitHub Actions alerts the repository owner without discarding healthy outlets' data. Fatal configuration, auth, network, or schema errors exit `1` without committing.

---

## 5. Setup Runbook

### Step A — Create the GitHub Repositories
1. Create two repositories under the **same GitHub user or organisation** (`<owner>`):
   - `<owner>/overprint-sg` (monorepo code)
   - `<owner>/overprint-sg-data` (JSONL data and daily workflow)
   > Both repositories must share the same owner because `daily.yml` checks out `${{ github.repository_owner }}/overprint-sg` alongside `overprint-sg-data`. It pushes data using the built-in `GITHUB_TOKEN` (no Personal Access Token required).
   >
   > If `overprint-sg` is **private**, `GITHUB_TOKEN` cannot read it from the data repository. Add a read-only deploy key (Step C.3). If `overprint-sg` is public, skip the deploy key.
2. Push the monorepo to `<owner>/overprint-sg` (`main` branch).
3. Initialize `<owner>/overprint-sg-data` by copying everything inside `infra/data-repo/` (including the hidden `.github/` directory) into the root of the data repository:
   ```bash
   git clone https://github.com/<owner>/overprint-sg-data.git
   cp -R /path/to/overprint-sg/infra/data-repo/. overprint-sg-data/
   cd overprint-sg-data
   git add .github/workflows/daily.yml LICENSE README.md
   git commit -m "chore: initialize data repository template"
   git push -u origin main
   ```

### Step B — Provision Cloudflare D1 and Scraping Worker Secrets
Run these commands from the `overprint-sg` monorepo root after authenticating Wrangler (`pnpm --filter @overprint/scraping-worker exec wrangler login`):

1. **Create the D1 staging database (`overprint-staging`):**
   ```bash
   pnpm --filter @overprint/scraping-worker exec wrangler d1 create overprint-staging
   ```
2. **Update `database_id` in `apps/scraping-worker/wrangler.toml`:**
   Replace the local placeholder `database_id = "00000000-0000-0000-0000-000000000000"` in `apps/scraping-worker/wrangler.toml` with the UUID printed by `wrangler d1 create`, then commit and push that change to `overprint-sg`.
3. **Apply `apps/scraping-worker/schema.sql` to remote D1** (and optionally `--local` for local testing):
   ```bash
   pnpm --filter @overprint/scraping-worker exec wrangler d1 execute overprint-staging --remote --file=./schema.sql
   ```
4. **Configure Worker secrets:**
   - **Required — `EXPORT_TOKEN`** (shared bearer token authenticating `GET /export?date=YYYY-MM-DD`):
     ```bash
     # Generate a strong random token and paste it when prompted (save the same value for Step C):
     openssl rand -hex 32
     pnpm --filter @overprint/scraping-worker exec wrangler secret put EXPORT_TOKEN
     ```
   - **Optional — `ALERT_WEBHOOK_URL`** (HTTP webhook notified by the hourly cron check when any source records zero items over its alert window: 6 hours, or 12 hours for The Independent Singapore):
     ```bash
     pnpm --filter @overprint/scraping-worker exec wrangler secret put ALERT_WEBHOOK_URL
     ```
   - **Optional — `USER_AGENT_CONTACT`** (contact email or URL appended to the Worker's `User-Agent` header):
     ```bash
     pnpm --filter @overprint/scraping-worker exec wrangler secret put USER_AGENT_CONTACT
     ```
5. **Deploy the Worker** (either manually once via `pnpm --filter @overprint/scraping-worker exec wrangler deploy` or automatically via GitHub Actions after Step C) and note its deployed URL (e.g. `https://overprint-sg-scraper.<subdomain>.workers.dev`).

### Step C — Configure GitHub Secrets and Variables

#### 1. On `<owner>/overprint-sg` (Code Repository)
Navigate to **Settings → Secrets and variables → Actions → Secrets** and add:

| Name | Kind | Purpose |
|---|---|---|
| `CLOUDFLARE_API_TOKEN` | Repository Secret | Cloudflare API token with **Workers Scripts: Edit** and **D1: Edit** permissions. |
| `CLOUDFLARE_ACCOUNT_ID` | Repository Secret | Your 32-character Cloudflare Account ID. |

*(If either secret is not yet configured, `.github/workflows/deploy-scraping-worker.yml` still runs lint, test, and dry-run build checks and emits a `::notice::` skipping the live `wrangler deploy` step.)*

#### 2. On `<owner>/overprint-sg-data` (Data Repository)
Navigate to **Settings → Secrets and variables → Actions** and configure:

| Name | Kind | Purpose |
|---|---|---|
| `EXPORT_TOKEN` | **Repository Secret** (*Secrets* tab) | Bearer token matching the Worker's `EXPORT_TOKEN` secret. |
| `OVERPRINT_EXPORT_URL` | **Repository Variable** (*Variables* tab; also falls back to *Secrets* if stored there) | Deployed Worker base URL (e.g. `https://overprint-sg-scraper.<subdomain>.workers.dev`) or `/export` URL (`https://.../export`). |

#### 3. Deploy key for a private code repository (skip if `overprint-sg` is public)
Generate a key pair with no passphrase, add the public key to the code repository as a **read-only** deploy key, store the private key as a data repository secret, then delete both local files:
```bash
ssh-keygen -t ed25519 -N "" -C "overprint-sg-data daily checkout" -f ./overprint-deploy-key
gh repo deploy-key add ./overprint-deploy-key.pub -R <owner>/overprint-sg --title "overprint-sg-data daily checkout"
gh secret set CODE_REPO_DEPLOY_KEY -R <owner>/overprint-sg-data < ./overprint-deploy-key
rm ./overprint-deploy-key ./overprint-deploy-key.pub
```

| Name | Kind | Purpose |
|---|---|---|
| `CODE_REPO_DEPLOY_KEY` | Repository Secret on `<owner>/overprint-sg-data` | Private SSH key that `daily.yml` uses to check out the private `overprint-sg` repository (read-only). |

### Step D — Smoke Test and Manual Backfill
1. Verify the Worker health check and export endpoint:
   ```bash
   curl -fsS "https://overprint-sg-scraper.<subdomain>.workers.dev/health"
   curl -fsS -H "Authorization: Bearer <EXPORT_TOKEN>" \
     "https://overprint-sg-scraper.<subdomain>.workers.dev/export?date=2026-12-16"
   ```
2. Trigger a manual daily workflow run (optionally passing a `YYYY-MM-DD` SGT date for backfill):
   ```bash
   gh workflow run daily.yml -R <owner>/overprint-sg-data -f date=2026-12-16
   ```

---

## 6. License

Derived datasets and metadata compilations are licensed under **CC BY 4.0**; original article headlines, standfirsts, and URLs remain the intellectual property of their respective publishers. See [`LICENSE`](./LICENSE) for full terms.

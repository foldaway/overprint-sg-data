# Overprint SG — Public Data (`overprint-sg-data`)

Public metadata records and derived analytical outputs for **Overprint SG**, tracking themes, overused phrases, and media attention across Singapore news outlets over time.

- **Code repository:** [`foldaway/overprint-sg`](https://github.com/foldaway/overprint-sg) (`@overprint/scraping-worker`, `@overprint/pipeline`, `@overprint/schema`)
- **Data repository:** `foldaway/overprint-sg-data` (this repository: the data, the daily workflow, and these docs)
- **Collected since:** 2026-12-30 01:00 SGT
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
| `url` | `string` | No | `^https?://` | Canonical article URL: `https` scheme (`http` links are upgraded), hostname lowercased, and query string (`?...`) and fragment (`#...`) removed. |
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
2. Upgrade `http:` to `https:`. Feeds can give the same article under both schemes (AsiaOne does), and every outlet serves HTTPS.
3. Strip any query parameters (`url.search = ""`) and fragment (`url.hash = ""`), producing the canonical `url`.
4. Compute `id = sha1(canonical_url)` as a 40-character lowercase hexadecimal digest.

### 4.2 Timezone Handling and Singapore Time (`UTC+8`) Bucketing
- **Storage in UTC:** `published_at` and `fetched_at` are always stored in UTC (`...Z`).
- **Daily export window (`UTC+8`):** `GET /export?date=YYYY-MM-DD` on the Cloudflare Worker returns all staged D1 rows whose `updated_at` falls in the half-open Singapore Time (`UTC+8`) day `[YYYY-MM-DDT00:00:00+08:00, next-day 00:00:00+08:00)` (i.e. `16:00:00Z` on the prior UTC day through `16:00:00Z` on `YYYY-MM-DD`).
- **Monthly file bucketing (`UTC+8`):** `overprint_pipeline.ingest.record_bucket_path` converts `published_at` (falling back to `fetched_at` if `published_at` is `null`) to Singapore Time (`UTC+8`) and writes the record into `meta/{source}/{YYYY}/{MM}.jsonl`. For example, a record published at `2026-12-31T17:05:00Z` (`2027-01-01T01:05:00+08:00`) is stored in `meta/{source}/2027/01.jsonl`.

### 4.3 Two-Stage Deduplication and Partial-Failure Recovery
1. **Worker D1 Staging (hourly):** The Cloudflare Worker polls all configured feeds hourly (`0 * * * *`). New articles are inserted with `updated_at = fetched_at`. When an incoming article matches an existing `id` in D1, all first-seen fields (including `fetched_at`) are kept; only when the article appears in a new section is `sections` union-merged and `updated_at` bumped, so the cross-section update is re-exported on that day's run.
2. **Pipeline JSONL Upsert (daily):** Scheduled for `01:15` SGT (`17:15` UTC). GitHub often starts scheduled runs several hours late; this does not change the data, because each run fetches a whole SGT day. `.github/workflows/daily.yml` fetches the previous SGT day's records and upserts them by `id` into `meta/{source}/{YYYY}/{MM}.jsonl`. Existing `sections` are union-merged with incoming `sections`, records are sorted deterministically by `(published_at ?? fetched_at, id)` ascending, and files are replaced atomically.
3. **Missing-source exit code (`2`):** `overprint_pipeline.daily` checks that all 5 expected sources (`cna,st,asiaone,independent,mothership`) yielded at least one record. If one or more outlets return zero records, `daily.py` writes all healthy outlets' JSONL updates and exits with code `2`. `daily.yml` commits and pushes `meta/` changes whenever the exit code is `0` or `2`, then exits with `2` so GitHub Actions alerts the repository owner without discarding healthy outlets' data. Fatal configuration, auth, network, or schema errors exit `1` without committing.

---

## 5. Setup Runbook

This is the order that works from nothing to the first daily commit. Run `wrangler` commands from `apps/scraping-worker` in a checkout of `overprint-sg` (after `pnpm install`).

### Step A — Repositories
1. Create two public repositories under the **same owner** (`<owner>`): `<owner>/overprint-sg` (code) and `<owner>/overprint-sg-data` (this repository).
   > `daily.yml` checks out `${{ github.repository_owner }}/overprint-sg` and pushes data with the built-in `GITHUB_TOKEN`, so no personal access token is needed. This only works when both repositories have the same owner and `overprint-sg` is public.
2. Push the code to `<owner>/overprint-sg`. This repository already contains `daily.yml`, `README.md` and `LICENSE`.

### Step B — Cloudflare D1
1. Log in and note your account ID:
   ```bash
   pnpm exec wrangler login
   pnpm exec wrangler whoami
   ```
   If the account has never used Workers, open **Workers & Pages** in the dashboard once and choose a `workers.dev` subdomain.
2. Create the database:
   ```bash
   pnpm exec wrangler d1 create overprint-staging
   ```
3. Put the printed `database_id` into `apps/scraping-worker/wrangler.toml`, in place of the placeholder. Do this **before** step 4: `wrangler d1 execute` finds the database through this file. Commit it on a branch, but do not merge it yet (Step D deploys it).
4. Create the table and check it:
   ```bash
   pnpm exec wrangler d1 execute overprint-staging --remote --file=./schema.sql
   pnpm exec wrangler d1 execute overprint-staging --remote --command "SELECT name FROM sqlite_master WHERE type='table'"
   ```
   The output lists `records` (and `_cf_KV`, which Cloudflare uses internally).

### Step C — GitHub secrets for the deploy (on `<owner>/overprint-sg`)
1. Create a Cloudflare API token from the **Edit Cloudflare Workers** template, and add **Account → D1 → Edit**.
2. Add the repository secrets:
   ```bash
   gh secret set CLOUDFLARE_API_TOKEN  -R <owner>/overprint-sg
   gh secret set CLOUDFLARE_ACCOUNT_ID -R <owner>/overprint-sg
   ```
   Without them, `deploy-scraping-worker.yml` still runs lint, test and build, but skips the deploy with a `::notice::`.

### Step D — Deploy the Worker
Merge the `database_id` change from Step B.3 into `main`. The **Deploy Scraping Worker** workflow deploys `overprint-sg-scraper`, connects the D1 database and sets the hourly cron. Its log shows the URL, for example `https://overprint-sg-scraper.<subdomain>.workers.dev`, and `schedule: 0 * * * *`.

The first scrape runs at the next full hour (UTC). It does not need any of the secrets below.

### Step E — Worker secrets
```bash
openssl rand -hex 32                              # prints a random string: this is the EXPORT_TOKEN
pnpm exec wrangler secret put EXPORT_TOKEN        # paste that string
pnpm exec wrangler secret put USER_AGENT_CONTACT  # recommended: a contact email for news sites
pnpm exec wrangler secret put ALERT_WEBHOOK_URL   # optional: called when a source has no new records
                                                  # for 6 hours (12 for The Independent Singapore)
```
`/export` returns 500 until `EXPORT_TOKEN` is set, and 401 for requests without the token after that.

### Step F — Settings on this repository
```bash
gh secret   set EXPORT_TOKEN         -R <owner>/overprint-sg-data   # the same string as Step E
gh variable set OVERPRINT_EXPORT_URL -R <owner>/overprint-sg-data --body "https://overprint-sg-scraper.<subdomain>.workers.dev"
```
`OVERPRINT_EXPORT_URL` can be the Worker base URL or its `/export` URL. It is read from *Variables* first and from *Secrets* if not set there.

### Step G — Check, and backfill
1. After the first full hour:
   ```bash
   curl -fsS "https://overprint-sg-scraper.<subdomain>.workers.dev/health"   # {"ok":true}
   pnpm exec wrangler d1 execute overprint-staging --remote \
     --command "SELECT source, COUNT(*) FROM records GROUP BY source"
   ```
   `pnpm exec wrangler tail` shows each hourly run (`ingest.done`).
2. Run the daily job by hand for a `YYYY-MM-DD` SGT date. Use this for the first check, and to backfill a day whose scheduled run failed or was skipped:
   ```bash
   gh workflow run daily.yml -R <owner>/overprint-sg-data -f date=YYYY-MM-DD
   gh run watch -R <owner>/overprint-sg-data
   ```
   The first scheduled run fails with exit code `2` when the previous SGT day is before the first scrape: there are no records for that day yet.

---

## 6. License

Derived datasets and metadata compilations are licensed under **CC BY 4.0**; original article headlines, standfirsts, and URLs remain the intellectual property of their respective publishers. See [`LICENSE`](./LICENSE) for full terms.

# Changelog

All notable changes to this repository. Versions follow [Semantic Versioning](https://semver.org/); the client files carry their own version (`VERSION` in each file).

## 0.4.4 - 2026-12-19

- Use case 04: expected results recorded again. The hosted `paddleocr-vl` now uses the PP-DocLayoutV4 layout model: the footer line of the sample pages comes back as one block instead of two (so fewer blocks are dropped as repeated headers and footers, 57 instead of 85, with the same text removed), the text error on the 30 pages goes from 0.0009 to 0.0003 and the reading order matches on every page. Each layout block of the API response now also carries an optional `quad`, the four corners of the block's outline; the recipe keeps using `bbox`.

## 0.4.3 - 2026-12-19

- Use case 04: the comparison that finds repeated headers and footers now ignores separator characters at the edges of the text (`·`, `|`, dashes, `:`, `,`, `.` and their full-width forms), because the recognizer may or may not read a separator that sits at the edge of a block ("Public-domain sample text" on one page, "Public-domain sample text ·" on the next). The hosted `paddleocr-vl` now serves the PaddleOCR-VL 1.8 weights, and the expected results were recorded again.

## 0.4.2 - 2026-11-21

- Client files 1.2.1 (Python, TypeScript, Go): a reservation against `FOLDBUN_MAX_CREDITS` now becomes spend in one critical section (and is released on failure), so concurrent paid calls can no longer slip past the cap between the two steps. Without a key the list price stays in the ledger but no longer counts against the cap, so a small cap no longer refuses the second free call. The client files in every use case are synced.
- Use case 05: a batch item with an unknown outcome (the stream ended before its event) is recovered by re-sending the same batch under the same idempotency key; only items the server reported as failed or expired go to a new batch, and items still unknown end as `outcome_unknown`. The fake API gets a `disconnectBeforeItem` rule to test this.
- Use case 01: items that still have no result after the same-key reconnects end as `outcome_unknown` instead of being sent under a new key in the next round.

## 0.4.1 - 2026-11-19

- Use case 08: the English README had a stray closing `</details>` that broke the site build; 0.4.0 has no site release.

## 0.4.0 - 2026-11-19

- Client files 1.2.0 (Python, TypeScript, Go): asynchronous jobs. `create_job` (`POST /v1/jobs`, with an idempotency key and metadata), `get_job`, `cancel_job`, `job_results` (all finished items by cursor, each charged at a tenth of the list price); the client files in every use case are synced. The vendored API description `harness/vendor/openapi.yaml` and the fake API cover jobs (embedding models only, items that expire after 24 hours, results kept 7 days, no free tier).
- Use case 05: `--async` (Python `main.py` and `imgsearch.py index`, Go `main.go`) embeds the library with one async job per model instead of batches: the 500 images of the full set cost about 5 credits instead of 50, with no promise of when the jobs finish. Items that expire or fail stay missing and the next run embeds them. The README (English and Chinese) has a section on when to use it. Needs a key (exit code 2 without).
- Use case 08: the monitoring layer counts async job items at their own cost under `async_<unit>` in `stack_credits_total`, adds `stack_async_jobs_total{model,status}`, and the spend guard covers `create_job` and `job_results`.

## 0.3.3 - 2026-11-18

- Site: the footer carries the legal links (terms of service, privacy policy, acceptable use policy, refund policy, contact), pointing to the pages of record on foldbun.com in the page language and opening in a new tab; the copyright line names Foldbun Technologies Limited.
- Site: every link that leaves the Cookbook (Stack site pages, console, Playground, foldbun.com including the footer legal links, other Foldbun hosts, GitHub and third-party URLs) opens in a new tab with an external-link icon and a visually hidden "(opens in a new tab)" note, in English and Chinese; Cookbook pages and in-page anchors stay in the same tab. One helper `isCrossApp()` serves the `ExtLink` component (header, footer) and a Markdown plugin (use-case content), so the READMEs are unchanged. `pnpm test` checks it on the built pages.
- Docs: where the Cookbook documents its datasets and image attributions (the READMEs, `ATTRIBUTION.md`, `datasets/README.md`, the dataset sections of the use cases, here and on the site), rights holders are told they can request removal through the contact page on foldbun.com.

## 0.3.2 - 2026-11-18

- Site: search and link-preview metadata. Unique page titles (`<page> | Stack Cookbook`; the home page title is no longer repeated), a default Open Graph / Twitter image per language, `hreflang="zh"` next to `zh-CN`, TechArticle and BreadcrumbList JSON-LD, and a `<lastmod>` in the sitemap taken from git history. `usecase.toml` gets an optional `seo_title`.
- Site: `pnpm test` runs real checks on the built pages (it failed on Node 24 before: the directory had no test files).

## 0.3.1 - 2026-11-17

- Site: the language filter row above the use-case matrix is aligned again; every button except "All" sat 8px below the label.

## 0.3.0 - 2026-11-17

The recipes run on the Foldbun Stack free tier by default: no key and no sign-up.

- Free tier by default. With no `FOLDBUN_API_KEY` the clients send only `X-Foldbun-Project` with the Cookbook's public project ID and inline base64 images (no uploads, handles, batches or idempotency keys). `FOLDBUN_PROJECT_ID` is optional and replaces it with the reader's own project and its limits.
- The API key is optional. When set, calls are charged at list price and the project header records the project as the source. `FOLDBUN_MAX_CREDITS` still caps what a keyed run may spend; on the free tier the recipes print the list price of what ran, labelled "free tier, not charged".
- Every smoke run works with no key. A full run needs `FOLDBUN_API_KEY` once it goes beyond 10 items (use case 05: 25 images), and uploads, image handles and batches are refused locally; the run prints one line (`FOLDBUN_API_KEY is not set, and this needs a key: <reason>.`) and exits with code 2.
- Throttling follows the server: a `429` (`rate_limited`, `free_busy`) and server-marked retryable errors are retried up to 5 times after `max(retryAfterMs, Retry-After, 1 s)` plus jitter (at most 60 s); `daily_limit_reached` and `free_tier_unavailable` are final; when a success reports `X-RateLimit-Remaining: 0` the next call for that model waits `X-RateLimit-Reset` seconds. The client-side per-pool pacing is gone.
- `GET /v1/models` works with a project ID alone, so the clients no longer refuse it without a key; each model lists its free-tier limits.
- Client files 1.1.0 (Python, TypeScript, Go). Exit code 3 means a model locked for the key (`403 model_locked`); a `403 free_tier_unavailable` is a failed call whose message points to `FOLDBUN_API_KEY`.
- The vendored API description `harness/vendor/openapi.yaml` is now 1.3.0 (free tier by project ID, `GET /v1/whoami` for a project, per-model `free` limits, `tier` and `sourceProject` in billing; the daily allowances are retired). The fake API answers as 1.3.0 describes, with no exceptions in its response validation.
- Use case 08: `--guard-max` defaults to 1.0 credit per hour; on the free tier the monitoring layer exports `stack_free_used_today` and `stack_free_daily_limit` per weight class.
- The use-case table says what runs without a key ("Smoke run" or "Everything"), here and on the site.
- The wording of the retired daily allowances ("public pool", "free pool", included calls, tiers by account balance) is removed from the READMEs, `CONTRIBUTING.md`, `clients/README.md` and the site. Cost tables keep the measured list prices, now framed as what a keyed run costs.
- The root README has a section on how the recipes authenticate (free tier, own project, API key).

## 0.2.0 - 2026-11-14

Three more use cases, each measured on its own dataset.

- `04-documents-to-rag-chunks`: scanned and photographed document pages to Markdown chunks for a search index with `paddleocr-vl` (Python): one `/v1/documents/parse` call per page, repeated headers and footers removed across pages, chunks that keep tables whole and carry page, box and heading path, `chunks.jsonl` and one Markdown file per document. An optional `--pdf` input renders pages with `pypdfium2`. Dataset: 30 synthetic pages (15 clean, 15 photographed) with block, table-cell and Markdown ground truth (CC0, public-domain text). `evaluate.py` reports text NED, table cell F1, reading-order tau, the clean/photographed gap, chunk statistics and cost per 1,000 pages; no latency.
- `08-cost-and-latency-monitoring` (Python): `monitoring.py` wraps the client file and exports Prometheus metrics from the billing, cache and timing of every answer and from each batch `item` event, with a sliding-hour spend guard (alert or refuse); a 21-call replay, `evaluate.py` (books agree, cache hits, guard trigger, middleware overhead), an alert-rules file and a Grafana dashboard.
- The vendored API description `harness/vendor/openapi.yaml` is now 1.1.0 (adds `GET /v1/whoami`, `account_disabled`, `forbidden` and `moved` error codes, upload limits, batch result cap; one phrase naming a retired host is generalised). The fake API serves `GET /v1/whoami`.
- Root test dependencies: `prometheus-client` (tests of use case 08).
- `harness scan` checks an image embedded in a recorded answer as an image (metadata) instead of matching the word list against its base64 text.
- `06-product-photo-pipeline`: marketplace photos to catalogue images with `birefnet` and four local quality rules (Python; the dataset of 40 Open Images photos with mask truth is in `datasets/`). `evaluate.py` reports the IoU against the masks, the share of photos the rules stop, by kind of photo, and cost per 1,000 photos; no latency.

## 0.1.0 - 2026-11-12

First public release.

- Use cases, each with an English and a Chinese README, measured results on a real dataset, and one self-contained implementation directory per language:
  - `00-quickstart`: a first call with `ppocr-v6` (curl, Python, TypeScript, Go).
  - `01-dataset-prelabelling`: pre-label an image dataset from text prompts with `sam3`, or from boxes with `sam-lite` (Python, Go).
  - `02-click-to-segment`: a click-to-segment component with a key-holding backend and a web front end (Python, TypeScript, Go).
  - `03-receipts-to-json`: receipts and invoices to validated JSON with `ppocr-v6` and a `paddleocr-vl` fallback (Python, TypeScript, Go).
  - `05-image-library-search`: search an image library by image, by text and for near-duplicates with `dinov3` and `siglip2` (Python, Go).
- Client files `clients/python/stack_client.py`, `clients/typescript/stackClient.ts` and `clients/go/stackclient` 1.0.0: retries, per-pool throttling, a credit cap (`FOLDBUN_MAX_CREDITS`), batch streaming and a ledger of every call. They are copied into each implementation and are not published as packages.
- Contract: `contract/usecase.schema.json`, `manifest.schema.json`, `result.schema.json` and the backend contract of use case 02.
- Harness: `check`, `live`, `refresh`, `snippets`, `i18n`, `scan`, `sync-clients` and `fakeapi`; `harness check` runs everything offline against a local fake of the API, without a key.
- Datasets: smoke sets committed under `datasets/smoke/`, full sets built by `datasets/build/` and published as a release asset, with a per-file attribution table and `datasets/LICENSES.md`.
- Site: the Astro Starlight source of the Cookbook pages (English and Chinese), built under `/cookbook/`.
- Licences: code under MIT; images and datasets under their own licences, see `ATTRIBUTION.md`.

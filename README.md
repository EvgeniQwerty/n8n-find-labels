# n8n Label Finder

An importable, resumable n8n automation for discovering active record labels related to artists on a Bandcamp seed label, evaluating lightweight support signals, and finding a public demo or contact email.

The installation is genre-neutral. Set `GENRE` to `techno`, `house`, `ambient`, `drum and bass`, or another genre before running it. `techno` remains the default so existing installations keep their current search behavior.

## Public Files

| File | Purpose |
| --- | --- |
| `setup-data-tables.json` | Creates missing n8n Data Tables and validates existing columns without deleting rows. |
| `telegram-label-control.json` | Receives `/scan` and `/run`, queues seed labels, and sends immediate Telegram confirmations. |
| `daily-label-worker.json` | Runs once per day, resumes local Data Table queues, performs provider checks, and sends a digest. |

## Architecture

```text
Telegram /scan -----> watched Seed Label
                          |
Daily Bandcamp refresh ---+-----> incremental release cursor
                                     |
                                     v
                           Data Tables Artists queue
                                      |
Daily Schedule / Telegram /run        |
      |                               v
      +----------------------> resumable Artists queue
                                      |
                         Discogs artist releases
                                      |
                       Candidate Labels durable queue
                                      |
             Discogs activity -> Bandcamp activity fallback
                                      |
                      active candidates only
                         /                    \
              support scoring          contact cascade
                         \                    /
                       n8n Data Tables + Telegram
```

n8n Data Tables are the source of truth. Execution memory is never the only cursor. Every artist and candidate is claimed by changing its persisted `status`, and checkpoints are written before the worker moves to the next unit.

## Prerequisites

- A self-hosted n8n `2.27.5` or newer with Data Tables, Code, Telegram Trigger, Schedule Trigger, and Manual Trigger nodes.
- An HTTPS origin for the n8n instance, reachable by n8n itself.
- An n8n Public API key created under **Settings > n8n API**. The key is passed as `X-N8N-API-KEY`.
- A Telegram bot token and an n8n Telegram credential.
- Optional Discogs token. Public Discogs endpoints work without it, but authenticated limits may be steadier.
- Optional Gemini API key for structured founder/contact extraction.
- Optional Tavily API key for search fallbacks and support evidence.

## Installation

1. Create an n8n Public API key.
2. Import `setup-data-tables.json`.
3. Open `Create or Validate Data Tables` and set `N8N_BASE_URL` and `N8N_API_KEY`.
4. Run setup manually. It creates missing tables and validates existing column names/types.
5. Import `telegram-label-control.json`.
6. Reconnect `Telegram /scan Trigger` to your Telegram credential.
7. Set the runtime config in `Seed Label Control Engine` and bot token in its send node.
8. Import `daily-label-worker.json`.
9. Set identical storage/provider/genre values in `Label Daily Worker`.
10. Set `TELEGRAM_CHAT_ID` in the worker and the bot token in its send node.
11. Activate Telegram control and exactly one scheduled worker.
12. Send `/scan https://your-label.bandcamp.com`, then `/run` once to verify the queue.

The default schedule is once per day at 10:00 in the workflow/n8n timezone. Change the Schedule Trigger UI if another time is preferred.

## Telegram Commands

- `/scan <bandcamp-label-url>` creates or reuses the seed, makes it the only daily-watched seed, and returns immediately. Catalog releases are opened incrementally by the worker so exact years can be validated without a Telegram-trigger timeout.
- `/run` executes the same queue engine manually. It is useful for testing, but scheduled execution is the intended normal operation.
- Invalid input returns a short usage message.

The daily digest includes the workflow build, effective Gemini model, queue snapshots, phase/catalog progress, configured genre, useful labels, retry counters, and provider-stop indicators. It also shows up to five highest-priority provider failures observed in that execution. A completed seed asks for the next Bandcamp URL once; its daily head refresh remains enabled until another `/scan` selects a replacement.

## Runtime Configuration

The two runtime workflows share one engine but have different trigger defaults. Keep all provider values and `GENRE` identical in both files.

| Constant | Default | Required | Meaning |
| --- | --- | --- | --- |
| `N8N_BASE_URL` | HTTPS placeholder | Yes | Origin of the same n8n installation, without an API path. |
| `N8N_API_KEY` | placeholder | Yes | Public API key used with `X-N8N-API-KEY` for Data Tables. |
| `DISCOGS_TOKEN` | placeholder | No | Added as `Authorization: Discogs token=...` only when filled. |
| `GEMINI_API_KEY` | placeholder | No | Enables structured contact/founder extraction; deterministic regex remains available without it. |
| `GEMINI_MODEL` | `gemini-3.1-flash-lite` | No | Stable low-cost model used by both Gemini extraction paths; empty/placeholders fall back to the default. |
| `TAVILY_API_KEY` | placeholder | No | Enables Bandcamp discovery, support evidence, and contact search fallbacks. |
| `GENRE` | `techno` | Yes | Global search genre. Multiword values are supported. Changing it does not reclassify completed rows automatically. |
| `TELEGRAM_BOT_TOKEN` | placeholder | Send node | Bot token used by each `Send Telegram Summary` Code node. |
| `TELEGRAM_CHAT_ID` | placeholder | Daily worker | Destination for scheduled messages; Telegram-triggered runs can use the incoming chat ID. |
| `PROCESS_QUEUE` | workflow-specific | Internal | `false` for Telegram control and `true` for the daily worker. |
| `TRIGGER_TYPE` | workflow-specific | Internal | Audit value stored in `Runs`. |
| `SEND_EMPTY_HEARTBEAT` | workflow-specific | Internal | Daily worker sends a no-work heartbeat; Telegram control stays silent unless invoked. |
| `WORKFLOW_BUILD` | `2026-07-23.1` | Internal | Visible build marker stored in Runs and Telegram so an old active import can be identified. |
| `MIN_RELEASE_YEAR` | `2020` | No | Oldest Bandcamp/Discogs release year used for artist and label discovery. |
| `ACTIVE_WINDOW_DAYS` | `183` | No | Maximum age of the latest release for an active label. |
| `MAX_ARTISTS_PER_RUN` | `5` | No | Maximum artist chunks processed in one execution. |
| `MAX_LABELS_PER_RUN` | `25` | No | Overall candidate-label processing ceiling used by the engine. |
| `MAX_NEW_LABELS_PER_RUN` | `20` | No | Maximum newly queued candidate labels from artist discovery in one run. |
| `MAX_CANDIDATE_RETRIES_PER_RUN` | `5` | No | Candidate queue items processed after the guaranteed first artist chunk. |
| `MAX_CONTACT_RECHECKS_PER_RUN` | `3` | No | Old active `no_email` candidates rechecked against the current contact pipeline version. |
| `MAX_SUPPORT_RETRIES_PER_RUN` | `3` | No | Nonfatal support-only retries processed without repeating activity/contact checks. |
| `MAX_VERSIONED_ACTIVITY_RECHECKS_PER_RUN` | `3` | No | Old activity rows restored to the candidate queue per run after a pipeline version change. |
| `MAX_SEED_RELEASE_DETAILS_PER_RUN` | `5` | No | Exact Bandcamp release pages inspected per watched seed refresh. |
| `MIN_GUARANTEED_ARTIST_CHUNKS` | `1` | Internal | Artist chunks reserved before candidate/contact/support maintenance. |
| `STALE_PROCESSING_MINUTES` | `90` | No | Age after which interrupted artist claims return to `queued`. |
| `MAX_ATTEMPTS` | `6` | No | Total durable attempts before an item is exhausted. |
| `DISCOGS_REQUEST_INTERVAL_MS` | `3000` | No | Minimum delay between every Discogs request, with or without a token. |
| `DISCOGS_RELEASES_PER_CHUNK` | `10` | No | Number of Discogs artist releases inspected per durable page. |
| `MAX_DISCOGS_ACTIVITY_RELEASE_DETAILS` | `3` | No | Maximum exact-date release details fetched per candidate before using Bandcamp fallback. |
| `RUN_WORK_BUDGET_MS` | `210000` | No | Stops new provider work at 210 seconds, leaving time to checkpoint before a 300-second runner timeout. |
| `SEARCH_CACHE_TTL_DAYS` | `30` | No | Lifetime for successful and not-found Tavily responses. |
| `CONTACT_SEARCH_VERSION` | `2` | Internal | Invalidates old `no_email` contact results when the pipeline changes. |
| `ACTIVITY_CHECK_VERSION` | `2` | Internal | Requeues rows produced by an older activity/date pipeline. |
| `SUPPORT_CHECK_VERSION` | `2` | Internal | Rechecks active rows produced by an older support/Gemini pipeline. |
| `SEED_CATALOG_VERSION` | `2` | Internal | Resets old unsafe Bandcamp catalog cursors without deleting queue data. |
| `MAX_TELEGRAM_ERROR_DETAILS` | `5` | No | Maximum current-run provider errors included in one Telegram digest. |
| `MAX_TELEGRAM_ERROR_CHARS` | `300` | No | Maximum provider-response characters shown for each Telegram error. |

## Discovery And Processing Flow

### 1. Seed And Artist Discovery

`/scan` validates a Bandcamp URL, normalizes its domain, upserts the seed, and disables refresh on previously watched seeds. It does not parse the full catalog.

The scheduled worker reads Bandcamp `data-client-items` in catalog order and keeps independent head and backfill URL anchors. It opens at most five release pages per run, parses an exact release date, and queues only artists whose release year is at least `MIN_RELEASE_YEAR`. The backfill traverses the complete catalog rather than assuming owners never reorder releases. The head anchor detects releases added after a completed backfill.

Bandcamp grid item IDs, image IDs, and unrelated four-digit fragments are never interpreted as years. Existing artist rows with incorrect old years receive corrected release metadata when their catalog item is revisited, without resetting an already completed Discogs discovery row.

Compilation aliases `Various Artists`, `Various`, `V/A`, `VA`, and `V.A.` are skipped. If one artist has several releases on the seed label, only one `Artists` row is queued. External IDs win when available; otherwise normalized names and source domains form stable keys.

### 2. Discogs Artist Resolution

The worker resolves each artist through Discogs and reads releases in resumable ten-release chunks. `discogs_release_page` is saved after every chunk. Candidate labels are written immediately, so a timeout cannot erase already discovered labels.

Discogs labels such as `Not On Label`, `Self-Released`, `White Label`, and unknown pseudo-labels are ignored. Numeric Discogs suffixes are removed from display names, for example `Incense (4)` becomes `Incense`, while the Discogs label ID remains the authoritative deduplication key.

If Discogs has no usable labels for an artist, an economical Tavily/Bandcamp fallback searches for verifiable artist release pages. Unverified self-release pages are skipped.

### 3. Label Activity

Discogs is primary. Year-only release summaries are stored as evidence but never converted into an invented December date. The worker fetches up to three release details from the newest non-future year and accepts only exact `released` dates no later than today. If exact current activity is not confirmed, Bandcamp is checked.

- Recent exact Discogs release: `activity_status = active_discogs`, no Bandcamp activity call is needed.
- Stale Discogs release: resolve the known or searched Bandcamp label page and inspect its latest release.
- Recent Bandcamp release: `activity_status = active_bandcamp`.
- Discogs and Bandcamp both stale: `activity_status = inactive_confirmed`, `rejection_reason = inactive`.
- Bandcamp missing: `activity_status = inconclusive_bandcamp_not_found`.
- Bandcamp request or parse failure: `activity_status = inconclusive_bandcamp_error`, saved for retry rather than falsely declaring the label dead.
- Label absent from Discogs: Bandcamp can still establish activity when a verified Bandcamp candidate exists.

Sparse Discogs sublabels inherit parent-label profile, contact information, official URLs, and a parent search alias. Bandcamp search is genre-aware, restricted to `bandcamp.com`, and accepts only relevant dedicated `<label>.bandcamp.com` subdomains. Generic pages such as `bandcamp.com/labels` are rejected.

Only active labels proceed to support scoring and contact discovery.

## Support Scoring

Support is informational and never a hard rejection. A useful result remains an active label with an email.

1. One genre-aware Tavily query searches 1001tracklists and MixesDB evidence.
2. Results are classified separately by domain.
3. Founder/curator text is collected from Discogs, parent-label metadata, and known pages.
4. Regex first checks phrases such as `founded by`, `run by`, `curated by`, `operated by`, and `owned by`.
5. Gemini is used only when configured and deterministic extraction is insufficient.
6. When a founder is known, another genre-aware query searches for founder DJ sets on SoundCloud.

Scoring: 1001tracklists evidence `+2`, MixesDB evidence `+1`, founder SoundCloud evidence `+1`, maximum `4`. Domain hits are stored as `found_unverified`; the workflow does not claim that a human verified each set or track.

Gemini/Tavily support errors are nonfatal. They populate support retry fields and contact discovery continues. Support retries do not repeat Discogs activity or contact work.

## Contact Discovery Fallbacks

The active-label contact cascade is intentionally ordered from free/deterministic sources to paid search:

1. Regex over Discogs `profile` and `contact_info`.
2. Known Bandcamp, SoundCloud, official, contact, demo, or Linktree pages.
3. Gemini over short known-page text when regex does not find an email.
4. Direct read of known Facebook URLs; both `mailto:` markup and visible email text are accepted. HTTP 403, login walls, and page failures are nonfatal.
5. Cached Facebook-only Tavily query containing the exact label name, configured genre, `site:facebook.com`, and `include_domains: ["facebook.com"]`.
6. Cached general Tavily contact query only after Facebook search successfully returns no acceptable email.

Facebook search results must be on `facebook.com`, expose an email in the snippet, and contain meaningful label-name evidence in URL, title, or content. Generic words such as records, music, label, official, and the configured genre cannot establish relevance by themselves.

A Facebook Tavily API error does not immediately spend a second credit on general search. The candidate is saved as failed and retried according to the normal schedule. Contacts are upserted by `candidate_label_key`, so the same management email can safely belong to several labels.

## Search Cache

Successful and not-found Tavily responses are cached for 30 days. API errors are not cached. Genre-sensitive cache keys include a normalized genre segment:

- `support:<genre>:<candidate-key>`
- `founder_soundcloud:<genre>:<candidate-key>:<founder>`
- `contact_facebook:<genre>:<candidate-key>`
- `contact_general:<genre>:<candidate-key>`
- `bandcamp_label:v2:<genre>:<candidate-key>`

The `v2` Bandcamp key invalidates older cached generic or irrelevant search results without deleting the existing Search Cache rows.

## Failure, Retry, And Resume Semantics

Queue states are `queued`, `processing`, `done`, and `failed`. Work is claimed in Data Tables before provider calls. A later run selects `queued` items first and eligible `failed` items afterward.

The six-attempt backoff is:

1. 1 hour
2. 6 hours
3. 24 hours
4. 3 days
5. 7 days
6. exhausted after the final attempt

HTTP 408, 429, 5xx, missing-status network failures, and provider interruptions are treated as transient. Detailed HTTP status/body information is written to error fields. A Discogs 429 stops further Discogs work for the current run. The three-second pacing still applies when `DISCOGS_TOKEN` is configured.

Activity and support pipeline versions provide one-time recovery after logic/model changes. Up to three old `done` or exhausted `failed` candidates are returned to `queued` per run. Derived activity/contact/support fields are cleared, identity/source evidence remains, and the new version is persisted after processing.

Each run restores stale artist claims globally before selecting a seed. A `processing` artist with an expired or missing `processing_started_at` returns to `queued`. Candidate claims with an old or missing `updated_at` are also restored. Claiming work does not increment `attempt_count`; only an actual provider failure spends one of the six attempts.

Work then runs in a fairness order: stale recovery, watched-seed refresh, one guaranteed artist chunk, candidate/contact/support maintenance, and remaining artist capacity. Reaching `RUN_WORK_BUDGET_MS` is a planned checkpoint, not a failure: the original claim/attempt is restored and work continues next day.

## n8n Data Tables Data Model

Setup preserves all seven logical table names and field names. Text, URL, email, select, and multiline fields are stored as Data Table `string`; counters and years as `number`; flags as `boolean`; and dates/timestamps as `date`. Runtime validation still rejects malformed URL, email, and date values before writes, while explicit `null` clears a field.

### Seed Labels

One row per Bandcamp seed label.

| Field | Purpose |
| --- | --- |
| `label_name` | Display name parsed from Bandcamp. |
| `seed_url` | Original Bandcamp label URL supplied to `/scan`. |
| `normalized_domain` | Stable seed key and normalized Bandcamp hostname. |
| `status` | Seed lifecycle: `queued`, `processing`, `done`, or `failed`. |
| `discovered_artist_count` | Number of eligible unique artists found on the seed. |
| `completed_artist_count` | Artists whose discovery queue reached `done`. |
| `refresh_enabled` | Marks the single seed whose Bandcamp catalog is checked each day. A new `/scan` disables this flag on previous seeds. |
| `catalog_head_release_url` | Durable head anchor used to find releases added since the previous refresh. |
| `catalog_backfill_after_url` | Last catalog release durably inspected by the historical backfill. |
| `catalog_backfill_complete` | Checked after the complete current catalog has been traversed. |
| `catalog_check_version` | Version of the Bandcamp catalog parser/cursor contract. |
| `last_catalog_refresh_at` | UTC timestamp of the latest catalog checkpoint. |
| `catalog_last_error` | Latest Bandcamp catalog/release error without losing cursor position. |
| `created_at` | Seed creation timestamp in UTC. |
| `updated_at` | Last seed mutation timestamp in UTC. |
| `retry_after` | Earliest time an eligible failed seed may resume. |
| `attempt_count` | Durable seed failure count. |
| `last_error` | Latest detailed seed error. |

### Artists

Durable artist discovery queue scoped to a seed.

| Field | Purpose |
| --- | --- |
| `name` | Clean artist display name. |
| `discogs_artist_id` | Resolved Discogs artist ID when available. |
| `seed_label_key` | Parent `Seed Labels.normalized_domain`. |
| `source_release_url` | Bandcamp release that introduced the artist. |
| `release_year` | Seed release year used by the minimum-year filter. |
| `discogs_release_page` | Next resumable Discogs release chunk/page. |
| `discovery_status` | Discovery outcome such as Discogs labels found, no labels, or Bandcamp fallback. |
| `dedupe_key` | Stable artist key, preferring an external ID. |
| `status` | Queue state: `queued`, `processing`, `done`, or `failed`. |
| `retry_after` | Earliest retry timestamp. |
| `attempt_count` | Current durable attempt count, capped by `MAX_ATTEMPTS`. |
| `last_error` | Latest formatted artist/provider failure. |
| `processing_started_at` | Claim timestamp used to release stale work. |
| `updated_at` | Last artist mutation timestamp. |

### Candidate Labels

Discovered labels, including useful, rejected, inconclusive, and retryable candidates.

| Field | Purpose |
| --- | --- |
| `name` | Clean label display name. |
| `discogs_label_id` | Discogs label ID when available. |
| `dedupe_key` | Authoritative ID-based key, or normalized source/domain fallback. |
| `source_artist` | Artist whose discography introduced the label. |
| `source_release` | Discogs/Bandcamp release evidence. |
| `seed_label_key` | Original seed domain for completion tracking. |
| `latest_release_date` | Newest exact, non-future release date confirmed from Discogs details. Never inferred from a year. |
| `latest_release_year` | Newest non-future Discogs summary year retained when exact day/month is unavailable. |
| `activity_status` | Detailed activity decision: active, inactive, or inconclusive. |
| `activity_source` | Provider combination used for the decision, for example `discogs` or `discogs+bandcamp`. |
| `activity_check_version` | Activity/date pipeline version that last processed the row. Older rows are automatically requeued. |
| `bandcamp_url` | Known or resolved Bandcamp label URL. |
| `bandcamp_latest_release_date` | Newest release date parsed from Bandcamp. |
| `bandcamp_check_status` | `not_needed`, `done`, `not_found`, or `api_error`. |
| `bandcamp_last_error` | Bandcamp resolution/request/parse details. |
| `active` | Checked when current activity is confirmed by Discogs or Bandcamp. |
| `status` | Candidate queue state: `queued`, `processing`, `done`, or `failed`. |
| `rejection_reason` | `inactive`, `activity_inconclusive`, `no_email`, `duplicate`, `api_error`, or `parse_error`. |
| `demo_ready` | Checked when the candidate is active and has a stored email. |
| `dj_support_status` | Legacy/general MVP2 placeholder retained for schema compatibility. |
| `dj_support_sources` | Legacy/general support evidence placeholder. |
| `founder_dj_status` | Founder SoundCloud state such as `found_unverified`, `not_found`, `api_error`, or founder unknown. |
| `support_1001_status` | 1001tracklists search status. |
| `support_1001_sources` | Matching 1001tracklists titles and URLs. |
| `support_1001_count` | Number of matching 1001tracklists hits. |
| `support_mixesdb_status` | MixesDB search status. |
| `support_mixesdb_sources` | Matching MixesDB titles and URLs. |
| `support_mixesdb_count` | Number of matching MixesDB hits. |
| `founder_name` | Extracted founder, owner, operator, or curator. |
| `founder_source` | Extraction source, such as regex or Gemini evidence. |
| `founder_confidence` | Numeric extraction confidence from 0 to 1. |
| `founder_dj_sources` | Matching founder SoundCloud result URLs. |
| `founder_dj_count` | Number of founder SoundCloud hits. |
| `support_score` | Additive score from 0 to 4. |
| `support_summary` | Human-readable status summary and nonfatal error context. |
| `support_retry_after` | Earliest independent support retry time. |
| `support_attempt_count` | Number of support-only attempts. |
| `support_last_error` | Detailed latest support provider error. |
| `support_check_version` | Support/Gemini pipeline version that last processed the row. |
| `discogs_profile` | Stored Discogs profile text for rechecks without another activity request. |
| `discogs_contact_info` | Stored Discogs contact information. |
| `known_urls` | Newline-separated official/social URLs from provider metadata. |
| `contact_search_version` | Version of the completed contact cascade. Old `no_email` rows can be rechecked. |
| `error_provider` | Provider responsible for the candidate failure. |
| `error_http_status` | Numeric HTTP status when available. |
| `error_stage` | Pipeline stage used for targeted retry, such as activity or contact search. |
| `retry_after` | Earliest candidate retry timestamp. |
| `attempt_count` | Durable candidate attempt count. |
| `last_error` | Rich candidate error including response body when available. |
| `updated_at` | Last candidate mutation timestamp. |

### Contacts

One current contact association per candidate label key.

| Field | Purpose |
| --- | --- |
| `candidate_label_key` | Label-scoped upsert key linking to `Candidate Labels.dedupe_key`. |
| `email` | Normalized public contact or demo email. |
| `contact_url` | Best URL for the contact. |
| `source_page` | Page or search result where the email was found. |
| `source_type` | `discogs_profile`, `known_page`, `facebook_direct`, `facebook_tavily`, or `tavily_general`. |
| `gemini_confidence` | Extraction confidence; regex sources use fixed conservative values. |
| `extraction_notes` | How the email was extracted and any Gemini notes. |
| `created_at` | Contact creation/update timestamp written by the pipeline. |
| `status` | Contact lifecycle state. Current successful upserts use `done`. |
| `retry_after` | Reserved contact retry timestamp. Candidate rows currently drive contact retries. |
| `attempt_count` | Reserved contact attempt count. |
| `last_error` | Reserved contact-specific error details. |

### Search Cache

Tavily budget protection and reproducible search evidence.

| Field | Purpose |
| --- | --- |
| `cache_key` | Stable provider/entity/genre key used for upsert and lookup. |
| `query` | Exact search query sent to Tavily. |
| `provider` | Search provider, currently `tavily`. |
| `status` | Cached outcome such as found or not found. API errors are not cached. |
| `response_json` | Truncated structured provider response used by later runs. |
| `result_count` | Number of returned results. |
| `created_at` | Initial cache creation timestamp. |
| `updated_at` | Last cache refresh timestamp. |
| `expires_at` | UTC expiration used by cache lookup. |

### Runs

One operational audit row per Telegram or scheduled execution.

| Field | Purpose |
| --- | --- |
| `run_id` | Timestamp-based unique run key. |
| `trigger_type` | `telegram_control` or `daily_worker`. |
| `started_at` | UTC run start. |
| `finished_at` | UTC completion/failure time. |
| `counters_json` | Structured run diagnostics: build/model, counters, queue before/after, phase timings, watched seed, catalog anchors/progress, and stop reason. |
| `fatal_errors` | Error that aborted the complete run. |
| `nonfatal_errors` | Joined support/page/provider warnings that allowed processing to continue. |
| `status` | Run state: `processing`, `done`, or `failed`. |
| `retry_after` | Reserved run-level retry timestamp. Entity queues normally drive retry. |
| `attempt_count` | Reserved run-level attempt counter. |
| `last_error` | Latest fatal run error. |

### Events

Append-only operational and resume audit log.

| Field | Purpose |
| --- | --- |
| `run_id` | Run that emitted the event. |
| `event_type` | Machine-readable event category. |
| `message` | Human-readable event detail. |
| `entity_type` | Related entity class, for example artist or candidate. |
| `entity_key` | Stable related entity identifier. |
| `created_at` | Event timestamp in UTC. |
| `status` | Event processing state; created audit events use `done`. |
| `retry_after` | Reserved event retry timestamp. |
| `attempt_count` | Reserved event attempt count. |
| `last_error` | Reserved event processing error. |

## Migration And Reimport

`setup-data-tables.json` creates missing tables but never deletes or recreates an existing table. The Public API cannot safely add or change arbitrary columns in place, so missing columns and type mismatches produce an actionable setup error. Correct those columns manually in the Data Tables UI and rerun setup.

Existing Airtable data is not migrated automatically. Transfer only field values into the matching Data Tables; do not copy Airtable record IDs. Stable keys such as `normalized_domain`, `dedupe_key`, `candidate_label_key`, `run_id`, and `cache_key` preserve deduplication. It is also valid to start with empty tables and submit the seed again.

Always reimport complete runtime workflow JSON files. Copying only a new config line into an old Code node does not install queue, retry, diagnostics, timeout, naming, or fallback changes. After import, reconnect the Telegram credential and restore local placeholder values.

The generic filenames replace the old `telegram-techno-label-control.json` and `daily-techno-label-worker.json`. Deactivate or remove old imported n8n workflows to avoid duplicate triggers.

## Troubleshooting

### Reading `Errors this run`

The digest reports only failures actually encountered in the current execution; it does not scan historical failed rows. Exhausted candidate/contact errors are shown before deferred support errors, duplicate entity/provider/stage failures collapse into one entry, and at most five entries are rendered:

```text
Errors this run:
1. Candidate: Example Label
   provider: discogs | stage: candidate_processing | HTTP: 500
   attempt: 6/6 | result: exhausted | retry: none
   error: HTTP 500 / response.data: {"message":"provider unavailable"}
```

`deferred` means the Data Table row remains eligible after `retry_after` or on a later scheduled run. `exhausted` means it reached `MAX_ATTEMPTS`. Detailed row errors remain in `last_error` or `support_last_error`; credentials are redacted before diagnostic text is persisted or sent.

### Data Tables API errors

`401/403` means the Public API key is invalid or lacks access. `404` means a required table is missing or renamed. `400` normally indicates a column/type mismatch. Run `setup-data-tables.json` and use its exact missing/type-mismatch report. `429`, `5xx`, network, and timeout failures abort the run without consuming artist, candidate, seed, contact, or support attempts.

### Gemini HTTP 404

Reimport the current runtime workflows and verify `GEMINI_MODEL`. Missing/placeholders fall back to `gemini-3.1-flash-lite`. The key is sent through `x-goog-api-key`, not a query string, and the detailed Google response is stored in Data Table error fields.

Founder extraction is nonfatal: a Gemini failure can exhaust the support retry counter, but activity and contact discovery continue. If an old Axios dump exposed a Gemini key through a `?key=` URL, revoke that key immediately, create a replacement, and update both runtime workflows.

### Generic Bandcamp result or misleading Discogs 404

Current workflows reject root `bandcamp.com` pages and require a relevant dedicated subdomain. Bandcamp request failures are stored as `provider=bandcamp`, `stage=bandcamp_activity`; they no longer inherit an older Discogs provider label. Old cached lookups are bypassed by the `bandcamp_label:v2` key.

### Future `YYYY-12-31` activity dates

These values were inferred by an older workflow from year-only Discogs summaries. After setup and runtime reimport, versioned recovery clears and re-evaluates up to three old candidates per scheduled run. Do not manually delete the rows.

### Task execution timed out after 300 seconds

Use the current workflow with `RUN_WORK_BUDGET_MS = 210000`. It stops provider work early and checkpoints. Do not increase per-run artist/label limits until several scheduled runs complete below the timeout.

### Discogs HTTP 429

The worker halts Discogs work for the run, preserves queued items, and resumes later. Keep `DISCOGS_REQUEST_INTERVAL_MS = 3000`; adding a token does not disable pacing.

### Tavily quota or temporary API failure

Successful/not-found responses use the 30-day cache. API errors are not cached and candidates retry up to six attempts. Facebook search errors do not immediately trigger the general search credit.

### n8n still behaves like an older version

The digest must show `Build: 2026-07-23.1 | Gemini: gemini-3.1-flash-lite` and `Storage: n8n_data_tables`. If it does not, a different old Schedule workflow is active. Deactivate every duplicate `Daily Label Worker`, reimport the current workflow, reconnect configuration, and activate exactly one Schedule Trigger.

### Artist remains processing for several days

Current workers report the stale count in `Queue before` and the restored count in `Phases`. Claims older than 90 minutes, or claims missing `processing_started_at`, return to `queued` before seed selection. If the digest lacks build and queue lines, the active scheduled workflow is outdated.

## Security And Publication

Generated files intentionally contain `PASTE_*` values and a placeholder Telegram credential ID. Never export or commit filled tokens, table exports containing private data, n8n credentials, `.env` files, or execution payloads. The API key, `X-N8N-API-KEY` header, provider credentials, and Telegram bot-token URLs are redacted from diagnostics.

## Limits, Retention, And Backups

Data Tables live inside the n8n database, so their capacity and durability follow the n8n installation. The default total Data Tables allowance is commonly 50 MB; self-hosted installations can tune `N8N_DATA_TABLES_MAX_SIZE_BYTES`. Watch database growth before increasing per-run limits.

After successful queue work, the worker deletes only technical history: `Events` older than 180 days, `Runs` older than 365 days, and `Search Cache` rows whose `expires_at` is more than 30 days old. Cleanup failure is nonfatal. Seeds, artists, candidate labels, and contacts are never automatically deleted.

Back up the n8n database or persistent Docker volume on the server. A workflow export contains logic, not the local Data Table rows.

## Local Development Validation

The generator is the local source of truth for maintainers:

```bash
npm run generate
npm test
git diff --check
```

Public users need only the three workflow JSON files and this README.

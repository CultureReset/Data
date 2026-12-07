# Data

**What it is:** a read-only export (data dump) of the Gulf Coast Radar / CyberCheck Supabase database (project named `cyber check`), with one text file per business slug, plus a few hand-written analysis documents about which tables are used and which are empty.
**What it does:** a GitHub Actions workflow runs `dump.js`, which reads every table that has an `entity_slug` column through the Supabase REST API, groups the rows by slug and writes them out as plain text. It commits the result back to this repo.
**Status:** snapshot. The data files are from the dump run of 2026-07-31 / 2026-08-01 and have not been refreshed since. The only changes in the last month are a README and a redaction of leaked Google API keys inside image URLs. The current `dump.js` and the workflow do not agree on the output folder (see Gaps), so a re-run would not update `data-by-slug/`.

## Where it fits

This is evidence/data for the **Quantum Warehouse** side of A NEXT GENT: a full picture of what the GCR (Gulf Coast Radar, the public visitor guide) and CyberCheck business database holds for each of about 4,500 businesses. It does not run anything on the box. It is a reference used to decide which tables to keep, finish or redesign (see `GAP-ANALYSIS.md`). The workflow's fallback reads a key out of the `gcr-unified` repo, so it depends on that repo.

## How it works

1. `.github/workflows/dump.yml` ("Full Database Dump") runs on manual dispatch, or on a push that changes `dump.js` or the workflow itself.
2. Step "Resolve Supabase credentials": uses the repo secret `SUPABASE_SERVICE_KEY`. If the secret is missing, it downloads `dump-entire-db.mjs` from the public `CultureReset/gcr-unified` repo and greps a hard-coded service key out of it.
3. `node dump.js` (Node 22):
   - `getJSON(URL_ + '/rest/v1/')` reads the PostgREST OpenAPI spec and lists every table/view.
   - Keeps those with an `entity_slug` column (and `entity.slug`).
   - `fetchAll(table)` pages through each table 1,000 rows at a time with `Range` headers. GET only; nothing is written to the database.
   - Groups rows by slug. For each slug it writes a text file with a header (slug, name, industry, subtype, parent, table index) and then every non-empty column of every row, with JSON fields in full.
   - Writes `INDEX-all-businesses.csv`, `BATCH-MANIFEST.csv`, `table-stats.csv` and `FAILED-tables.txt`.
   - The current version writes per-slug files into `data-by-slug-batches/batch-NN/` (at most 1,000 slugs per folder).
4. The workflow then commits `data-by-slug`, the index, the stats and the failures list as `github-actions[bot]`, pushes to `main`, and uploads a zip artifact `gcr-data-dump` (kept 90 days).

`scripts/build-must-have-inventory.mjs` is a separate script. It reads the `entity` table, ranks every active business by geography (Core Coast = Orange Beach, Gulf Shores, Fort Morgan, Bon Secour, Perdido; Nearby Baldwin; Regional Destination; Expansion), industry, reviews, rating and booking links, and assigns priorities P0–P4. It writes `MUST-HAVE-BUSINESS-SCRAPE-LIST.csv/.json`, `MISSING-WEBSITE-RESEARCH-LIST.csv` and `MUST-HAVE-BUSINESS-SCRAPE-SUMMARY.md`. None of those output files are committed here.

## What's inside

| Path | What it contains |
|---|---|
| `data-by-slug/` | 4,476 `.txt` files, one per business slug, with every row of every slug-linked table for that business. From the 2026-07-31/08-01 dump. |
| `INDEX-all-businesses.csv` | 4,475 rows: slug, name, industry, subtype, parent, batch, folder, table count, row count and the list of tables. The name, industry and subtype columns are empty because the `entity` table failed to read in that run. |
| `table-stats.csv` | 309 tables/views: total rows, slug-attached rows and distinct slugs. The largest is `entity_tags` with 83,480 rows. |
| `FAILED-tables.txt` | Tables the dump could not read. `entity` failed with a statement timeout. |
| `GAP-ANALYSIS.md` | Hand analysis: 295 slug tables, of which 175 have data and 120 are completely empty. Lists the empty feature areas (booking/availability, customer/loyalty, marina, lodging, golf, artist, civic, TripSwipe itineraries, and others) and the categories with no table at all. |
| `INDUSTRY-TABLE-REQUIREMENTS.md` | For each industry: which tables are in use, with coverage %, and which tables are missing. |
| `industry-table-matrix.csv` | Industry × table coverage (about 1,577 rows). |
| `subtype-table-matrix.csv` | Industry/subtype × table coverage (about 9,722 rows). |
| `dump.js` | The export script described above. |
| `scripts/build-must-have-inventory.mjs` | Script that builds the priority scrape list. |
| `.github/workflows/dump.yml` | The "Full Database Dump" workflow. |

## Run / deploy

- From GitHub: Actions → **Full Database Dump** → **Run workflow**.
- Locally: `SUPABASE_SERVICE_KEY=... node dump.js` (Node 18+ for the global `fetch`).
- Priority list: `node scripts/build-must-have-inventory.mjs`.
- Env vars: `SUPABASE_URL` (defaults to the hard-coded project URL), `SUPABASE_SERVICE_KEY`, and `SUPABASE_ANON_KEY` (inventory script only).
- There is no server and no port. Nothing is deployed.

## Last month

- 2026-11-11: README rewritten to explain the repo.
- 2026-11-17: "Redact leaked Google API keys from data dump URLs" (PR #2, from branch `chore/redact-leaked-credentials`). Replaced the `key=` parameter in Google Maps/Places URLs in 107 `data-by-slug` files with `REDACTED`.

Other branches: `chatgpt/slug-export-20260731` (PR #1) and `claude/repo-code-analysis-y4n1k7`.

## Gaps and risks

- **Output folder mismatch.** `dump.js` now writes to `data-by-slug-batches/` and also writes `BATCH-MANIFEST.csv`. The workflow still `git add`s `data-by-slug` and does not add the manifest, so a new run would commit nothing new for businesses. The workflow summary also counts files in `data-by-slug`.
- **Stale data.** The dump is from 2026-07-31/08-01. The `entity` read failed, so the index has no names or industries.
- **Credential fallback.** If the repo secret is missing, the workflow pulls a service-role key out of `dump-entire-db.mjs` in the public `gcr-unified` repo. That file appears to contain a hard-coded Supabase service key; it should be rotated and the fallback removed, as the old README already said.
- **Hard-coded Supabase project URL** in `dump.js`, `scripts/build-must-have-inventory.mjs` and the workflow.
- **Redaction status.** After the 2026-11-17 redaction, a scan of `data-by-slug/` found no `key=` parameters left unredacted. The only key-shaped match, in `data-by-slug/doc-holliday-s.txt`, sits inside a Google Places photo resource name and looks like a false positive. The `eyJ...` strings that remain are Facebook CDN `efg=` URL parameters and image data, not JWTs. The old values are still in git history before `e1c407f`.
- **Business contact data.** The files contain business phone numbers, emails and addresses scraped from public listings, and the repo is public.

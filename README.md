# A2B Accounting

> Last updated: 2026-11-05

A self-hosted, single-user web application for tracking and planning personal finances. Table-first UI, local SQLite database, focused on development speed and manual entry / bank-statement imports. Ships as a Docker image; the project started as a Tauri desktop app — the entire Rust backend was kept, and the Tauri layer was replaced with an HTTP server (axum).

## Quick Start (Docker, production use)

Every push to `main` builds a multi-arch image (`linux/amd64` + `linux/arm64`) and publishes it to Docker Hub (workflow [.github/workflows/docker-image.yml](.github/workflows/docker-image.yml)). Tags:

- `vvpreo/a2b-accounting:dev` — rolling build of the newest `main` commit;
- `vvpreo/a2b-accounting:sha-<commit>` — immutable per-commit tag;
- `vvpreo/a2b-accounting:latest` — the last **stable** build; promoted by a separate process, never pushed by this workflow.

On your machine, save this standalone compose file (the repo's own `docker-compose.yml` is different — it *builds* from sources, see below):

```yaml
services:
  app:
    image: "${FINANCES_IMAGE:-vvpreo/a2b-accounting:dev}"
    pull_policy: always
    container_name: a2b-accounting
    ports:
      - "127.0.0.1:${FINANCES_PORT:-3700}:8080"
    volumes:
      - "${FINANCES_DATA_DIR:-$HOME/finances-data}:/data"
    restart: unless-stopped
```

```bash
# Run with your own data; pull_policy: always keeps the image fresh on every `up`
FINANCES_DATA_DIR="$HOME/finances-data" docker compose up -d

# Open http://127.0.0.1:3700
```

The Docker Hub repo is public, so no `docker login` is needed to pull. To run the *stable* channel instead of the rolling one, set `FINANCES_IMAGE=vvpreo/a2b-accounting:latest`.

The port is published on loopback only (`127.0.0.1:${FINANCES_PORT:-3700}`) — nothing is exposed to the network. The image contains no data and no keys: the DB lives in the mounted directory, and the AI-provider key is stored in the DB itself (`app_settings`; an `env:VAR` reference is supported too).

**Where the data lives:** `$FINANCES_DATA_DIR/finances.db` (plus WAL files) on the host. Migrations are applied automatically on startup (see `db.rs` and the idempotent `schema_migrations` table), so upgrading is just `docker compose up -d` (with `pull_policy: always` it fetches the newest image by itself). To migrate data from the old desktop build, simply copy `~/Library/Application Support/net.vvpreo.finances/finances.db` into `$FINANCES_DATA_DIR/`.

## Desktop app (macOS, Windows)

The same server and frontend also ship as a standalone desktop app for macOS (Apple Silicon) and Windows (x64), built by [.github/workflows/desktop.yml](.github/workflows/desktop.yml). It is a thin Tauri shell ([desktop/](desktop/)) that runs the axum server in-process on `127.0.0.1:47390` and shows it in a native window — no Docker, no browser. The DEV stand and development stay on the DevBox as before.

**Install** from GitHub Releases — the [`desktop-dev`](https://github.com/vvpreo/a2b-accounting/releases/tag/desktop-dev) prerelease (dev channel) or the latest `vX.Y.Z` release (stable):

- **macOS** — the `…-arm64.dmg`; drag the app to Applications. The build is ad-hoc signed (no Apple Developer ID), so macOS blocks the first launch of a downloaded copy; clear the quarantine flag once:

  ```bash
  xattr -dr com.apple.quarantine "/Applications/A2B Accounting.app"
  ```

- **Windows** — the `…-x64-setup.exe`; it installs for the current user, without administrator rights. The installer has no code-signing certificate, so SmartScreen warns about an unknown publisher on the first run: *More info → Run anyway*. On Windows 10 without the WebView2 runtime the installer downloads it.

Later updates install from inside the app and need no such step (on Windows the update runs the new installer in passive mode — a progress window, no questions).

**Updates.** App menu (macOS) or the *Updates* menu of the window (Windows) → *Check for Updates…* and *Update Channel ▸ Stable / Development (dev)*; the app also checks quietly shortly after launch and every 6 hours, and asks before installing. Channels:

| Channel | Built on | Version | Release |
|---|---|---|---|
| dev | every push to `main` | `X.Y.(Z+1)-dev.<run>` after the last stable tag `vX.Y.Z` | rolling prerelease `desktop-dev` |
| stable | push of a tag `vX.Y.Z` | `X.Y.Z` | release `vX.Y.Z` (GitHub "latest") |

Only newer versions are offered, so switching channels never installs an older app over a DB that a newer one has already migrated (a dev user switching to stable waits for the next stable tag above their version). To cut a stable release: `git tag v0.2.0 && git push origin v0.2.0`.

**Data** lives in `~/Library/Application Support/net.vvpreo.a2b-accounting/` on macOS and `%APPDATA%\net.vvpreo.a2b-accounting\` on Windows (`finances.db`, documents, `desktop-settings.json` with the chosen channel). Before a new version first opens the DB (migrations run on start), the shell copies it to `finances.db.pre-update-<old version>-<unix time>` next to it; the last 10 copies are kept. To move data from the Docker setup: *Settings → Backup* in the Docker app, then *Restore* in the desktop app.

**Notes:**
- The server is reachable only with a per-launch token: the window opens `/?access_token=…`, which is exchanged for an HttpOnly cookie; other local programs and web pages get `403` (`FINANCES_ACCESS_TOKEN`, desktop mode only).
- Zoom works like in Chrome: ⌘+ / ⌘=, ⌘− / ⌘⇧− and the keypad scale the whole app, ⌘0 returns to 100% (Ctrl instead of ⌘ on Windows), same steps from 25% to 500%, same *View* menu items (native webview zoom; the level is kept in `desktop-zoom` in the data dir). In a browser these keys are the browser's own zoom.
- On macOS an app started from the Dock does not see shell environment variables, so `env:VAR` API-key references do not resolve — store the key itself in the AI settings.
- The updater signing key is kept outside the repo (`~/.tauri/a2b-accounting-updater.key` + its password); CI reads it from the `TAURI_SIGNING_PRIVATE_KEY` / `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` secrets. Losing it means installed apps can no longer verify updates and must be reinstalled from a DMG / installer once.
- Windows: the only prebuilt ONNX Runtime that `ort` offers for Windows is the DirectML one, so the exe imports `DirectML.dll`; the installer ships it next to the exe ([desktop/tauri.windows.conf.json](desktop/tauri.windows.conf.json) → `desktop/redist/DirectML.dll`, fetched by CI from the `ort-sys` download). A local Windows build needs the same file there first (see the *DirectML runtime* step in the workflow).
- Local compile check of the shell on Linux (no Mac needed, no host packages): build a throwaway image `FROM rust:1-trixie` with `libwebkit2gtk-4.1-dev libgtk-3-dev libxdo-dev libssl-dev librsvg2-dev`, generate icons (`npx @tauri-apps/cli@2 icon public/favicon.svg -o desktop/icons`), create an empty `ocr-models/` if missing, and run `cargo build` in `desktop/` inside it.

## Quick Start (development)

```bash
# 1. Prerequisites: Node.js ≥ 20, Rust stable (rustup.rs)

# 2. Install dependencies
npm install

# 3. Run in dev mode: axum backend (cargo run, :3701) + Vite (:3700, hot reload)
export FINANCES_DATA_DIR="$HOME/.a2b-accounting"
./scripts/dev.sh
```

If the project root has an `.envrc` with `FINANCES_DATA_DIR`, direnv picks it up automatically.

## Architecture

Two layers talking over HTTP (a JSON-RPC-like contract, 1:1 with the former Tauri `invoke`):

```
┌──────────────────────────────────────────────┐
│  Browser (React 19 + TS + Vite)              │
│    src/pages/      — screens                 │
│    src/components/ — reusable blocks         │
│    src/lib/api.ts  — typed RPC wrappers      │
│    src/lib/events.ts — SSE subscription      │
│    src/lib/csv.ts  — CSV parsing (papaparse) │
│    src/lib/colors.ts       — palette + shades │
│    src/lib/distribution.ts — cascading shares │
│    src/lib/category-tree.ts — tree building   │
└───────────────────┬──────────────────────────┘
                    │  POST /api/rpc/<cmd>  (+ GET /api/events — SSE,
                    │  GET /api/backup, POST /api/restore,
                    │  POST /api/attachments/upload/<id>,
                    │  GET /api/attachments/<id>/file)
┌───────────────────▼──────────────────────────┐
│  Rust backend (axum)                         │
│    server/src/http.rs — router + RPC dispatch │
│    server/src/host.rs — AppHandle/State/events│
│    server/src/accounts.rs, transactions.rs,  │
│    categories.rs, transaction_categories.rs… │
│    server/src/db.rs    — migrations          │
│    server/src/money.rs — minor units ⇄ "123.45" │
└───────────────────┬──────────────────────────┘
                    │  rusqlite (Mutex<Connection>)
┌───────────────────▼──────────────────────────┐
│  SQLite                                      │
│    $FINANCES_DATA_DIR/finances.db            │
└──────────────────────────────────────────────┘
```

Principles:
- The HTTP contract mirrors the former Tauri `invoke`: every command is `POST /api/rpc/<name>` with camelCase JSON arguments; errors come back as a string (often a stable code the UI localises) with status 400. The dispatcher is a single macro-powered `match` in [server/src/http.rs](server/src/http.rs).
- Backend events (exchange-rate download progress) reach the browser via SSE `GET /api/events`; [src/lib/events.ts](src/lib/events.ts) provides a `listen()` interface identical to Tauri's.
- All SQL lives on the Rust side; TypeScript knows nothing about the schema.
- Money is `INTEGER` in minor currency units (cents/kopecks), scale = 2. Conversion via `rust_decimal` in Rust and strings on the frontend; the frontend has `parseMoneyToMinor` / `formatMinorAsMoney` for minor-unit operations (shares, sliders).
- Dates: every transaction stores `occurred_at_utc` (ISO-8601 UTC for comparison and storage), plus a `timezone_offset` (`+03:00`) at the import-batch level. The UI renders dates in the OS-local timezone, with the original UTC timestamp shown in the cell's hover tooltip.
- Transaction imports are grouped into batches (`import_batches`); deleting a batch cascades to all its transactions.
- Migrations are a `(version, name, sql)` array in `db.rs`, applied incrementally through the `schema_migrations` table.
- User settings live in the `app_settings (key, value)` table + `get_setting` / `set_setting` commands. Currently a single key — `locale`.
- Categories are a separate table with arbitrary nesting (`parent_id`); the `kind ∈ {income, expense}` field is stored on every row and inherited by descendants; the UI caps the tree at six levels.
- Transaction-to-category links: `transaction_categories(transaction_id, category_id, share_minor, position)`. The sum of shares is `≤` the transaction amount; the remainder is a virtual "Uncategorized" computed on the fly. Atomic replacement via `set_transaction_categories`.
- Transfer links between own accounts: `transaction_links(txn_a_id, txn_b_id)`. Stored as the canonical pair `txn_a_id < txn_b_id`; each transaction participates in at most one link. The backend (`link_transactions`) validates: different accounts, opposite directions (one credit, one debit), no other existing links. The linked transaction's categories stay as they are. The report excludes transactions from aggregation only when *both sides* of a link fall into its account selection and date range — otherwise the visible side is counted normally.
- Import is built on top of a **universal CSV** (`occurred_at,credit,debit,balance,peer,bank_description,comment`). Each bank preset registers a plugin in [src/lib/import-formats/](src/lib/import-formats/) that converts its export (CSV/XLS/PDF) into the universal CSV — from there the shared validation/preview pipeline takes over. This keeps all duplicate detection and balance-chain checking in one place and makes parser tests a trivial string comparison.
- A correcting transaction is derived state: it stands in for operations missing from the history. `plan_import` in [server/src/transactions.rs](server/src/transactions.rs) merges the import into the account's chain, removes every correction whose gap received real rows, and synthesizes new ones only for breaks that remain. Rows on the same instant are ordered by which one continues the balance; a stored row can move forward by a few ms to sit after a new one. The preview runs the same plan and requires confirmation if a replaced correction carries categories, a comment, a transfer link or slips. Deleting the batch afterwards does not bring the old correction back.
- Cash accounts can import a Telegram channel's HTML export (Records → *Import from Telegram…*): [src/lib/telegram-export.ts](src/lib/telegram-export.ts) parses and sorts the messages by the notation `[+]amount[ ]comment`, the owner checks every group before anything is written, and [server/src/telegram_import.rs](server/src/telegram_import.rs) remembers each decision by account + message id. See [docs/plans/telegram-cash-import.md](docs/plans/telegram-cash-import.md).
- The ⓘ tab left of Accounts is a static guide to the monthly routine: steps live in [src/lib/guide-steps.ts](src/lib/guide-steps.ts), texts in the locales. Keep it in step with the screens it names.
- i18n: a custom React Context + JSON files in [src/i18n/locales/](src/i18n/locales/). Initial languages: `ru`, `en`. Default = system language via `navigator.language`, fallback — `en`. A new language = a new JSON file + an entry in `LANGUAGES`.

## Data Model

```sql
accounts                 (id, name, kind ∈ {bank, cash}, bank, currency, account_number,
                          owner_name, created_at, sort_order)
                          UNIQUE(bank, account_number) for bank accounts; sort_order — the
                          user's order (drag & drop on Accounts), followed by every account list
import_batches           (id, account_id → accounts, imported_at, source_filename, row_count,
                          timezone_offset)
                          ON DELETE CASCADE
transactions             (id, account_id → accounts, import_batch_id → import_batches,
                          occurred_at_utc, peer, credit, debit, balance,
                          bank_description, comment, is_correcting)
                          CHECK (credit = 0 OR debit = 0)
                          ON DELETE CASCADE (both FKs)
categories               (id, name, color, kind, parent_id → categories, description, created_at, system_key)
                          CHECK (kind IN ('income','expense'))
                          UNIQUE(parent_id, name)
                          ON DELETE CASCADE (parent_id)
transaction_categories   (transaction_id → transactions, category_id → categories,
                          share_minor, position)
                          PRIMARY KEY (transaction_id, category_id)
                          CHECK (share_minor > 0)
                          ON DELETE CASCADE (both FKs)
transaction_suggestions  (id, transaction_id → transactions, kind ∈ {category, transfer,
                          cash_withdrawal}, source ∈ {llm, rule, history}, category_id,
                          partner_txn_id, cash_account_id, confidence 0..10, rationale,
                          reasoning, prompt, model, input_hash, status ∈ {pending, accepted,
                          dismissed}, created_at)
                          UNIQUE (transaction_id, kind); a transfer pair is stored on both
                          sides with one input_hash. Applied only by the user.
ai_connections           (id, name, preset, protocol ∈ {openai, anthropic}, base_url, model,
                          api_key — literal or env:VAR, temperature, created_at); the agent's
                          one is app_settings.agent.connection_id
category_examples        (transaction_id PK → transactions, created_at) — starred examples
                          for the category agent; the category is read live
agent_log                (id, created_at, event ∈ {llm_call, suggestion_applied,
                          suggestion_dismissed, category_set_manually, example_marked,
                          example_unmarked}, transaction_id, suggestion_id,
                          suggested/chosen_category_id, connection, model, prompt_hash,
                          request, response, result, error, tokens, duration_ms, details)
                          — no FKs on purpose: the log outlives what it mentions
telegram_channels        (account_id PK → accounts, title, timezone_offset) — the channel
                          bound to a cash account; prefills the Telegram import wizard
telegram_messages        (account_id → accounts, message_id, status ∈ {imported, skipped},
                          text, batch_id → import_batches)
                          PRIMARY KEY (account_id, message_id) — every decision on a
                          message, so it is not offered again; forgotten on rollback
telegram_pending         (account_id → accounts, message_id, text, date, time, rows_json)
                          PRIMARY KEY (account_id, message_id) — messages left for review,
                          with the wizard's draft, to be sorted out later without the file
transaction_links        (id, txn_a_id → transactions, txn_b_id → transactions,
                          created_at)
                          CHECK (txn_a_id < txn_b_id)
                          UNIQUE (txn_a_id), UNIQUE (txn_b_id)
                          ON DELETE CASCADE (both FKs)
currencies               (code PK, name, symbol, rate_source)
app_settings             (key, value)
attachment_uploads       (id, uploaded_at, source_name, files_total, added, duplicates, skipped)
attachments              (id, upload_id → attachment_uploads, sha256 UNIQUE, original_name,
                          mime_type, size_bytes, extract_status, extraction (JSON), ocr_text,
                          transaction_id → transactions ON DELETE SET NULL, match_status)
                          files on disk: $FINANCES_DATA_DIR/attachments/<sha256>.<ext>
                          trigger: losing the transaction (unlink, or the transaction / its
                          batch / account deleted) resets match_status to 'unmatched'.
                          Deleting a document never touches its transaction.
life_contexts            (id, title, starts_on, ends_on, color, note, created_at)
                          days YYYY-MM-DD, both inclusive, CHECK (ends_on >= starts_on);
                          intervals may overlap
schema_migrations        (version, name, applied_at)
```

## Repository Structure

```
a2b-accounting/
├── src/                              React + TS frontend
│   ├── App.tsx                       tabs; on startup auto-selects Transactions if any exist, Accounts otherwise
│   ├── App.css                       styles (no Tailwind)
│   ├── main.tsx                      bootstrap: load locale from the DB + I18nProvider
│   ├── components/
│   │   ├── Tabs.tsx                  top navigation (Accounts/Transactions left, Categories/Settings right)
│   │   ├── MultiSelectDropdown.tsx   generic multi-select
│   │   ├── CategoryPickerPopover.tsx anchored category-picker popover with search and kind filter
│   │   ├── CategoryDistributionModal.tsx share-distribution modal with cascading sliders
│   │   ├── BulkAnalyzeDocumentsModal.tsx bulk "analyze documents" over selected transactions (progress + outcome counts)
│   │   ├── BulkDetectSuggestionsModal.tsx bulk "find cash withdrawals" / "find transfers between accounts" (one backend run, found + skip reasons)
│   │   ├── BulkSuggestCategoriesModal.tsx bulk "suggest categories" (the agent, one transaction at a time, progress / stop, tokens)
│   │   ├── CashDictationModal.tsx    cash account → Records → "Entries from a description": text → agent plan → editable preview → create
│   │   ├── RegularPaymentsModal.tsx  cash account → Records → "Regular payments": target month → source month → preview of what stays and what appears → create
│   │   ├── DocumentModal.tsx         document viewer (file + recognition result + link state), shared by Documents and Transactions
│   │   └── TransactionDocuments.tsx  "Document" block of the transaction modal: linked slips + picker by time window
│   ├── i18n/
│   │   ├── index.ts                  Context, Provider, useT/useTPlural hooks, LANGUAGES registry
│   │   └── locales/
│   │       ├── ru.json               Russian translations
│   │       └── en.json               English translations
│   ├── lib/
│   │   ├── api.ts                    typed RPC wrappers (fetch → /api/rpc/<cmd>)
│   │   ├── account-presets.ts        bank presets (default currency, default TZ offset, supported statement formats)
│   │   ├── colors.ts                 category palette + shade derivation from the parent hue
│   │   ├── category-tree.ts          buildTree/flattenTree (shared by Categories.tsx and the picker)
│   │   ├── import-formats/           statement-parser registry (format plugins)
│   │   │   ├── index.ts                    registry + parseByFormat(formatId, text, t)
│   │   │   ├── types.ts                    shared types (CsvParseResult, ImportFormatPlugin, Translate)
│   │   │   ├── universal-csv.ts            generic-csv-v1: universal CSV via papaparse
│   │   │   ├── kasikorn-csv-v1.ts          Kasikorn (KBank): bank CSV → universal CSV → universal-csv
│   │   │   ├── kasikorn-pdf-v1.ts          Kasikorn PDF: positional text → universal CSV (pdfjs-dist, balance delta)
│   │   │   ├── krungsri-pdf-v1.ts          Krungsri PDF: positional text → universal CSV (column by X, checked against totals)
│   │   │   └── bangkok-bank-csv-v1.ts      Bangkok Bank (BBL): bank CSV → universal CSV → universal-csv
│   │   ├── pdf-extract.ts                  pdfjs-dist wrapper: ArrayBuffer + password → PdfLine[] (dynamic import, worker via ?url)
│   │   ├── distribution.ts           equalSplit/addEqualToCategorized/setShareAt etc. — pure share math in minor units
│   │   └── money.ts                  formatMoney + parseMoneyToMinor + formatMinorAsMoney
│   └── pages/
│       ├── Accounts.tsx              account list, form, detail sub-view with the "Uploads" panel and validation
│       ├── Transactions.tsx          transaction table with filters, sticky header, month grouping and the category column
│       ├── transactions/
│       │   ├── CategoriesCell.tsx    category cell: proportional bars, hover tooltip, inline picker, pencil button
│       │   └── SuggestionCell.tsx    "Suggestion" column chip + dialog (rationale, model reasoning, apply / dismiss / recompute)
│       ├── Context.tsx               life context: date intervals of what was going on (trips, illness…), may overlap
│       ├── Documents.tsx             documents (bank slips etc.): upload files/ZIPs, upload history, list grouped by upload, document viewer
│       ├── Categories.tsx            category CRUD: two sections (Income/Expenses), tree up to 6 levels, hover + and ✎ buttons, merge into another category
│       ├── Settings.tsx              language, theme and start screen (stored in the DB), backup/restore, data dir info
│       └── ImportDialog.tsx          two-step CSV import wizard (preview + import)
├── server/                           Rust backend (axum HTTP server)
│   ├── Cargo.toml                    dependencies: axum, tower-http, tokio, rusqlite, rust_decimal, chrono, reqwest, zip, sha2, regex, image, rqrr, oar-ocr + ort (ONNX Runtime, binaries via rustls), base64
│   ├── ocr/                          character dictionaries of the PaddleOCR recognition models
│   ├── migrations/
│   │   ├── 001_init.sql              accounts, import_batches, transactions
│   │   ├── 002_add_account_name.sql  accounts.name
│   │   ├── 003_add_transaction_peer.sql  transactions.peer
│   │   ├── 004_move_timezone_to_import_batch.sql  import_batches.timezone_offset, drop transactions.occurred_at_tz
│   │   ├── 005_add_app_settings.sql  app_settings (key, value) table
│   │   ├── 006_replace_description_columns.sql  transactions.bank_description + transactions.comment
│   │   ├── 007_add_transaction_is_correcting.sql  transactions.is_correcting
│   │   ├── 008_add_categories.sql    categories table (kind, parent_id, color)
│   │   ├── 009_add_transaction_categories.sql  transaction_categories table
│   │   └── 013_add_currencies.sql    currency dictionary + Frankfurter snapshot seed (rate_source)
│   └── src/
│       ├── main.rs                   entry point (a2b-accounting-server)
│       ├── lib.rs                    resolve_data_dir + open_and_init + tokio/axum bootstrap
│       ├── http.rs                   axum router: /api/rpc/<cmd>, /api/events (SSE), /api/backup, /api/restore, static files
│       ├── host.rs                   AppHandle/State/emit — replacement for the Tauri primitives
│       ├── db.rs                     DB opening, migrations, tests
│       ├── money.rs                  parse_minor / format_minor + unit tests
│       ├── accounts.rs               create/list/update/delete + commands
│       ├── transactions.rs           import/list (filtered by account_ids)/delete_batch/validate/preview
│       ├── categories.rs             create/list/update/delete/merge + kind inheritance + tests
│       ├── category_colors.rs        automatic subcategory colours: shades of the parent, recomputed after every tree change
│       ├── transaction_categories.rs set/list with kind checks, sum invariant and cascades + tests
│       ├── transfer_categories.rs    the system `<<--->>` transfer categories: created at startup / after a wipe, set on a new link, cleared on unlink
│       ├── currencies.rs             list_currencies (currency dictionary + rate_source) + tests
│       ├── settings.rs               get_setting / set_setting (UPSERT into app_settings)
│       ├── attachments.rs            document storage: content-addressed files, ZIP unpacking, upload batches, ingest-time extraction (time from file name / EXIF / slip QR, ranked by trust), linking to transactions
│       ├── ocr.rs                    local OCR: PaddleOCR PP-OCRv5 on ONNX Runtime (oar-ocr) — detect once, Latin+Cyrillic recognisers on every fragment, Thai where unsure, layout text with " | " column gaps; QR via rqrr
│       ├── llm_ocr.rs                alternative recognition through a vision LLM (OpenAI-compatible endpoint) — Settings → Recognition
│       ├── slip_extract.rs           layout-agnostic field extractors over OCR text: date-time, amount(s), direction, account mask, memo
│       ├── document_analysis.rs      recognition of one document; automatic linking from the document side (outgoing only, unique both ways) and the per-transaction "analyze documents" step
│       ├── suggestions.rs            suggestions: cash withdrawals (ATM/counter → new cash transaction) and transfers between own bank accounts (±5 min, same amount/currency, best-first pairing) by rules; apply/dismiss; reference-set export; model context without the balance
│       ├── life_contexts.rs          life context (the Life context screen): the life description for the agent + event intervals — CRUD and the events of a day for the model
│       ├── ai.rs                     LLM connections (OpenAI-compatible / Anthropic Messages), one chat call with reasoning + token usage, connection check
│       ├── category_agent.rs         category agent: examples balanced by category (✨ + automatic), prompt, answer parsing, suggestions, agent_log (calls, decisions, tokens), log export
│       ├── cash_dictation.rs         cash entries from a text description: the model returns a plan (repeating rules + one-off entries), the app expands it into dated rows; bulk create with categories + tests
│       ├── cash_regular.rs           the "Regular payments" wizard's write: confirmed entries with their category shares in one SQL transaction, balance recomputed once
│       ├── recognition_queue.rs      background recognition queue: OCR right after upload, link a batch once it is fully recognised, status via the `recognition-status` event
│       └── backup.rs                 backup_zip_bytes / restore_from_zip_bytes / data_dir_info + tests
├── desktop/                          macOS/Windows app: Tauri shell running server/ in-process (see "Desktop app")
│   ├── src/main.rs                   paths/env for the server, access token, pre-update DB copy, window
│   ├── src/updater.rs                update channels (stable/dev), app-menu items, check & install
│   └── tauri.conf.json               bundle (resources: dist/, OCR models + dicts), updater public key
├── Dockerfile                        multi-arch image: frontend (Vite) + cross-compiled Rust + slim runtime
├── docker-compose.yml                local run of the Docker Hub image (loopback port, data volume)
├── scripts/
│   ├── badge-icons.mjs               favicon per stand (APP_ENV) from src/assets/app-icon.svg
│   ├── fetch-ocr-models.sh           downloads the PaddleOCR ONNX models (SHA-256 checked); used by the Dockerfile and dev runs
│   ├── dev.sh                        dev run (axum on :3701 + Vite on :3700)
│   └── build.sh                      release build without Docker (dist/ + release binary)
├── samples/                          synthetic example statements (for manual import testing)
├── _localonly/                       git-ignored development files; real statements go to
│                                     _localonly/samples/<preset-id>/<format-id>/<filename> (PII)
├── docs/plans/                       plans for major features
├── TODO.md                           task queue
└── .envrc                            FINANCES_DATA_DIR="$(pwd)/data" (direnv)
```

## Usage

### Development mode
```bash
./scripts/dev.sh
```
The script validates `FINANCES_DATA_DIR`, converts a relative path to an absolute one, puts Rust on PATH and starts two processes: `cargo run` (axum backend on `127.0.0.1:3701`) and the Vite dev server on `http://localhost:3700`, which proxies `/api` to the backend.

### Building the Docker image
```bash
# The repo's docker-compose.yml builds from the local sources:
docker compose up -d --build
# ...or manually:
docker build -t a2b-accounting:local .
docker run -d -p 127.0.0.1:3700:8080 -v "$HOME/finances-data:/data" a2b-accounting:local
```
CI does the same for `linux/amd64` + `linux/arm64` and pushes to Docker Hub ([.github/workflows/docker-image.yml](.github/workflows/docker-image.yml)). The Rust stage cross-compiles on the builder's native platform (no QEMU-emulated compiler).

### Release build without Docker
```bash
./scripts/build.sh
```
Produces `dist/` (frontend) and `server/target/release/a2b-accounting-server`.

### Tests
```bash
cd server && cargo test --lib
```
196 unit tests cover: money parsing/formatting, migration idempotency, FK cascades, CHECK constraints, balance-chain validation, category behaviour (kind CHECK, sibling UNIQUE, cascading deletes) and transaction-category links (kind matching, sum invariant, atomic replacement, both cascades).

Frontend — `npm test` (Vitest) + a tsc check via `npm run build`. Bank-statement parser tests keep their fixtures **inline** in the test code: real statements are never committed, so tests must not depend on files in `_localonly/`.

### Manual import testing
The `samples/` folder holds synthetic examples — a valid chain / a balance gap for the generic format. Real bank statements are **never committed** to the repository (they contain PII): keep yours in the git-ignored `_localonly/samples/<preset-id>/<format-id>/`.

### Supported statement formats

| Preset | Format ID | Source |
|---|---|---|
| Generic | `generic-csv-v1` | Any CSV in our universal format |
| Bangkok Bank | `bangkok-bank-csv-v1` | `MyDownLoad*.csv` export from BBL iBanking / Bualuang mBanking |
| Kasikorn Bank | `kasikorn-csv-v1` | K-DEPOSIT `resultFile_*.csv` export from K PLUS / KBank web |
| Kasikorn Bank | `kasikorn-pdf-v1` | `STM_*.pdf` statement from K PLUS / Statement Request (encrypted; the password is usually the account owner's birth date as DDMMYYYY) |
| Krungsri | `krungsri-pdf-v1` | `STM_SA_*.pdf` "Statement of Savings Account" (encrypted, opened with a password) |

For **Kasikorn** the parser automatically:
- skips the 12 header lines (account details, period, totals) and the `Beginning Balance` row;
- normalises numbers `"12,345.00"` → `12345.00`;
- expands `DD-MM-YY` dates to `YYYY-MM-DD` (21st century);
- assembles `bank_description` from `Description · Channel · Details`;
- extracts `peer` from `Details` (`From <…>` / `To <…>` / `Paid for Ref X#### <…>`); for system `Ref Code …` rows `peer` stays empty.

For **Kasikorn PDF** the parser (`kasikorn-pdf-v1`) additionally:
- decrypts the PDF with a password entered in the import wizard (for KBank this is usually the account owner's birth date as `DDMMYYYY`); the password is not stored in the DB;
- works off the positional text layer via `pdfjs-dist` (dynamically loaded as a separate ~1.6 MB chunk);
- resolves each text fragment's column by its X coordinate (fixed thresholds matching the bank's PDF template), which lets it correctly glue line wraps both in `Details` (`Paid for Ref X0001 DEMO FUEL STATION (A/C` + `Name: DEMO FUEL PART.,LTD.)`) and in `Channel` (`ATM Sample Beach` + `Resort & Spa (Demo ++`);
- determines the operation direction (credit/debit) from the sign of the `Outstanding Balance` change between rows (the bank collapses Withdrawal and Deposit into one visual band, so X alone can't tell them apart);
- validates balance-chain integrity across page boundaries via each page's `Beginning Balance`.

For **Bangkok Bank** the parser automatically:
- skips the header (Account/Card numbers, Ledger/Available Balance), the `Total` row and the Disclaimer;
- normalises numbers `"12,345.00"` → `12345.00`;
- parses `"DD MMM YYYY HH:MM"` (English months, e.g. `14 May 2026 09:40`) → `YYYY-MM-DDTHH:MM:00`;
- also accepts date-only cells (`18-Mar-26`, `18 Mar 2026`) that the bank uses for `AUTO` rows such as Interest Credit / Withholding Tax: such a row takes the time of the previous same-day row (00:00 if none), so it keeps its place in the balance chain; an unrecognised non-empty date is reported as a parse error instead of being silently dropped;
- reverses the row order (BBL exports newest-first) — the resulting universal CSV is chronological;
- assembles `bank_description` from `Description · Channel` (e.g. `Payment for Goods /Services · MOB`);
- leaves `peer` empty — the export carries no counterparty.

For **Krungsri PDF** the parser (`krungsri-pdf-v1`):
- decrypts the PDF with a password entered in the import wizard (not stored in the DB) and works off the positional text layer via `pdfjs-dist`, like Kasikorn PDF;
- takes the direction from the Withdrawal / Deposit column, identified by the right edge of the right-aligned amount: the statement has no opening balance, so a balance delta can't classify the first row, and the transaction type can't either (a card refund is a `Spending` row in the Deposit column);
- verifies the result against the balance chain and the statement's `Total Withdrawal` / `Total Deposit` summary (item count and sum); any mismatch, or a missing summary, is a parse error;
- keeps seconds in `occurred_at`; a `00:00:00` interest/tax row listed after other rows of the same day takes the previous row's time, so it keeps its place in the balance chain;
- builds `peer` from the Description lines (name and/or account, e.g. `KBANK MR. JOHN DO X123456`); the own card and e-wallet lines give no peer;
- leaves the bank's `...` truncation in `bank_description` (`Transfer Withd...`): the full text isn't in the PDF.

The exports carry no time-zone offset; ImportDialog fills in the preset default (`+07:00` for Kasikorn/Bangkok Bank/Krungsri).

### Import CSV format
```
occurred_at,credit,debit,balance,peer,bank_description,comment
2026-04-01T10:15:00+03:00,,150.00,12340.50,Coffee shop,Morning coffee,
2026-04-02T09:00:00+03:00,50000.00,,62340.50,Employer,Salary,
```
- `occurred_at` — ISO-8601 (offset required; if omitted, the wizard's default is applied)
- `credit` / `debit` — exactly one of the two is filled (empty = 0)
- `balance` — the balance AFTER the operation
- `peer` — counterparty (source / recipient)
- `bank_description` / `comment` — two independent text fields

## Configuration

### Environment variables (server)
- **`FINANCES_OCR_MODELS`** — directory with the PaddleOCR PP-OCRv5 ONNX models (`/app/ocr-models` in the image; for dev runs `./scripts/fetch-ocr-models.sh ocr-models` downloads them, SHA-256 checked). Without them, document analysis returns `ocr.unavailable`; uploading and manual linking still work.
- **`FINANCES_OCR_DICTS`** — directory with the matching character dictionaries (`/app/ocr-dicts` in the image; `server/ocr/` in a checkout, found automatically).
- **`FINANCES_DATA_DIR`** — absolute path to the data directory (`finances.db` + WAL). Set to `/data` in the Docker image (where the volume mounts); set via `.envrc` in dev. When unset — falls back to `~/.local/share/net.vvpreo.finances/`. The path is created if missing.
- **`FINANCES_BIND`** — address:port for the HTTP server. Default `127.0.0.1:3701` (dev); in the image — `0.0.0.0:8080` (Docker decides what to publish, loopback-only on the host by default).
- **`FINANCES_STATIC_DIR`** — directory with the built frontend. `/app/static` in the image; not needed in dev (Vite serves the frontend).
- **`FINANCES_ACCESS_TOKEN`** — set only by the desktop shell: every request must carry it (exchanged for the `a2b_access` cookie at `/?access_token=…`), otherwise `403`. Unset in Docker and dev.

### Build-time: stand marker (`APP_ENV`)
- **`APP_ENV`** — `prod` (default) | `dev` | `test` | `uat`. Before every Vite dev/build run, [scripts/badge-icons.mjs](scripts/badge-icons.mjs) derives `public/favicon.svg` (git-ignored) from the production icon [src/assets/app-icon.svg](src/assets/app-icon.svg): prod gets the icon unchanged, other stands get a thick frame (dev — red `#E53935`, test — blue `#1E88E5`, uat — green `#43A047`). `scripts/dev.sh` defaults to `dev`; the Dockerfile takes `--build-arg APP_ENV=…` and defaults to `prod`, so CI images on Docker Hub carry no marker. The DEV stand on the DevBox is built with `APP_ENV=dev` (see CLAUDE.md).

### docker-compose variables
- **`FINANCES_PORT`** — port on the host loopback (default `3700`).
- **`FINANCES_DATA_DIR`** — host directory with the data (default `./data`).

### Dev-mode notes
- SQLite WAL mode is on (`PRAGMA journal_mode=WAL`) — `-wal` and `-shm` files appear next to the `.db`.
- The Vite dev server ignores changes under `server/**` (see [vite.config.ts](vite.config.ts)); Rust changes require restarting `./scripts/dev.sh` (or a separate `cargo run`).

## Development

- **Node.js** ≥ 20, **Rust** stable via `rustup`.
- Rust tests: `cd server && cargo test --lib`. Frontend tests: `npm test` (Vitest) + a tsc check via `npm run build`.
- Screen state survives switching tabs: screens are unmounted when left, so filters and panel state that must persist use `useViewState` ([src/lib/view-state.ts](src/lib/view-state.ts)) — a module cache mirrored to `sessionStorage` (also survives a reload of the browser tab; never stored in the DB). Transactions: accounts, period, Filter, collapsed filter bar. Reports: collapsed filter bar and folded rows/sections per report; a report's pending debounced autosave is flushed when the screen is left instead of being dropped.
- Desktop-app behaviour: a two-finger horizontal trackpad swipe never navigates the browser back/forward on any screen — `overscroll-behavior-x: none` on the root plus a global wheel guard ([src/lib/no-swipe-navigation.ts](src/lib/no-swipe-navigation.ts)) that cancels a horizontal swipe unless something under the pointer can still scroll that way.
- Native JS dialogs (`window.confirm`, `window.alert`, `window.prompt`) are not used — inline confirmations in the UI only (a rule inherited from the Tauri webview days that also keeps the UX consistent).
- Money never travels through floating-point `number` — only `"123.45"` strings at the boundary and `i64` minor units inside.
- Actions (create an account, import transactions) live in the header of their screen — there is no global toolbar.
- On startup the app performs a single `listTransactions()` and switches to the Transactions tab when any exist; otherwise it stays on Accounts.

## Current Status

Done:
- Data model and migration schema (accounts, transactions, import batches, settings, categories, transaction-category links).
- Account CRUD with bank presets and balance-chain validation on the detail page. The account order is the user's own: drag a row by its ⠿ handle on the Accounts screen (stored in `accounts.sort_order`, new accounts go last); every account list in the app follows it.
- Accounts screen: left of a bank account's first month the strip shows the balance before its first transaction. Zero means the history is loaded from the very beginning; cash accounts don't show it, and neither does an account whose first month is outside the chosen depth.
- Two-step CSV import wizard: preview with issue highlighting (duplicates, gaps), automatic creation of correcting transactions. Loading real history into a gap replaces the correcting transaction that covered it; anything still missing gets a new one for the remainder only.
- Transactions tab: multi-select account filter, sticky header, month grouping in local time, content-driven widths for the first 5 columns, an elastic comment column, local date display with the UTC timestamp in the title tooltip.
- Transactions Filter has five groups combined with AND (options inside a group with OR): row kinds, note (with / without), link (linked pairs / not linked), **suggestions** — with / without a pending suggestion of any kind (category, transfer pair, cash withdrawal; an "agent not sure" mark does not count) — and **category** (with / without). The separate **Categories** filter keeps only the transactions in the chosen categories (a parent takes its subcategories); "All categories" means no filtering.
- Amount filter on the Transactions screen: the transaction amount (credit or debit, in its own currency) against a value — >, ≥, <, ≤, =, ≠ — or "from–to" (both inclusive); an empty value means no filtering. Combines with the other filters.
- Cash accounts are kept by hand, so their rows can be deleted: one at a time from the transaction card (click the date), or in bulk via Actions ▾ → Manual → "Delete cash transactions…" (bank rows in the selection are skipped). The cash balance is recomputed; if the row was the other side of a cash withdrawal / transfer, the bank side stays, unlinked, and loses `<<--->>`.
- Cash entries from a description: cash account card → Records → **Entries from a description…**. The owner writes in free text which entries they need ("January to October, on the 5th: gym 2 000, a language course 6 000"); the agent's model (Settings → AI, the same connection as the category agent) gets the account, today's date, the category list, the life description and the account's 40 newest entries, and returns a plan — repeating rules (amount, category, day of month or `last`, month range, every N months) and one-off entries — plus its assumptions. The app expands the rules into dated rows itself (a day missing in a month moves to its last day, at most 1000 rows): date arithmetic is code, not the model. The preview is editable row by row (date, kind, amount, category, counterparty, comment); a row matching an existing entry (date, amount, kind) is marked "possible duplicate" and unchecked. "Create N entries" writes them in one SQL transaction at 12:00 local time, each with its category on the whole amount. The call and the decision (proposed / created / edited) go to `agent_log` (`cash_dictation_call`, `cash_dictation_created`); calls count in the token usage. See [docs/plans/cash-dictation.md](docs/plans/cash-dictation.md).
- Regular cash payments: cash account card → Records → **Regular payments…**. An entry is regular when its comment starts with 🔄. The wizard asks for the target month and shows what it already has, then for a source month (by default the nearest earlier one with 🔄 entries; a month select shows the count of 🔄 entries), then previews both lists. The comment's text is the payment's identity (case and extra spaces do not matter): a month gets one payment per text, and a text already in the target month adds nothing, even with a different amount (the preview shows the source's amount next to it). New rows default to the 1st of the month; one date field sets all of them, and each row's date, amount and checkbox can be changed. The amount, direction, comment, peer and category shares come from the source (shares scale with a corrected amount; `<<--->>` categories, slips and links are not copied). No model is involved. A cash entry's forms (the transaction card and the Records edit window) have a button under the comment that puts 🔄 and a space in front of the text or takes them off; the form's Save writes it.
- Accounts list: a bank account's row has the **Import** button, the only way into the statement import dialog, with that account preselected. A cash account's row has the same-looking **Entries** button, which opens the account card on its Entries tab.
- Default cash account: Settings → General shows one select per currency with several cash accounts (stored as `default_cash_account.<currency>` in `app_settings`). "Find cash withdrawals" suggests that account, and the manual "Withdraw to cash" window preselects it. Without a choice, withdrawals keep going to the account used most often, and the manual window preselects the first cash account in the source's currency. Suggestions already pending keep their account until "Find cash withdrawals" runs again.
- A dismissed suggestion is not offered again until its input changes; the run dialogs (find cash withdrawals, find transfers, suggest categories) offer "Also run the ones dismissed earlier (N)" when the selection has dismissed ones of that kind.
- Category column in the transaction table: proportional coloured bars, a grey "Uncategorized" bar for the unallocated remainder, hover tooltip with exact amounts and percentages, an inline category picker with search and kind filter, a pencil icon opening the modal with cascading sliders for fine-tuning the distribution.
- Category dictionary: income/expense hierarchy up to six levels in the UI; the colour is picked for top-level categories, a subcategory by default takes an automatic shade of its parent (same hue family, a little lighter, nudged per sibling) and follows it when the parent's colour changes — on any level, so recolouring a node in the middle repaints every automatic descendant; a subcategory can be given its own colour and switched back to Auto (`color_auto`, recomputed server-side in `category_colors.rs`). Root palette, compact + and ✎ icons on row hover. **Merge…** in the edit dialog folds a category into another one picked from the list: its transaction shares move to the target (a transaction carrying both keeps one share with the sum), pending suggestions and its place in saved report views go to the target, subcategories move under the target (a same-named one is merged into the target's, recursively), then the category is deleted. A dry run shows the counts before confirming; merges that would cross kinds, target the category's own subtree or make the tree deeper than six levels are refused.
- Transfer links between own accounts: a 🔗 column on the Transactions tab, two-click linking with validation (different accounts, opposite directions, not already linked), unlinking behind a confirmation. Mutually covering pairs are excluded from the report automatically.
- i18n (ru/en), the selected language stored in the DB.
- Start screen (Settings → General, `app_settings.start_screen`): Auto (Transactions if any exist, otherwise Accounts), Accounts, Transactions or a specific report (`report:<id>`); a deleted report falls back to Auto. Logic in [src/lib/start-screen.ts](src/lib/start-screen.ts).
- Web delivery: an axum server with an RPC contract 1:1 with the former Tauri `invoke`, SSE events, a multi-arch Docker image, CI publishing to Docker Hub, docker-compose for a local run with your own data.
- DB backup and restore via the UI (Settings): browser ZIP download (preceded by `wal_checkpoint(TRUNCATE)`), restore by uploading an archive with validation (valid SQLite + a `schema_migrations` table present) and automatic renaming of the current `finances.db` to `finances.db.bak-<UTC-timestamp>`. After a restore the server reopens the DB in place and the page reloads.
- Documents tab (next to Categories): upload bank slips / receipts as files or whole ZIP archives (e.g. a Google Drive download — unpacked on the server; type detected by content, not extension), deduplication by content hash, every upload recorded with its counters (history + "last upload N days ago"), list grouped by upload, document viewer with a recognition-result panel. Documents are included in the backup ZIP. Documents are linked to transactions by hand from the transaction modal (documents within ±5 min / ±30 min / ±1 day of the transaction, by the time taken from the file name), and the Transactions table shows a single "Note" column (it replaced the 📎, AI and Comment columns): an icon — a sticker when the user wrote a comment (it outranks a slip), a paperclip when a document is linked — and the text, i.e. the comment or else the slip's note. A click anywhere in the cell opens the "Document & comment" dialog: slip preview, the transaction's facts, the user's own comment and the document picker. Bulk action "Match documents" (Actions ▾ on the Transactions screen) runs local OCR — PaddleOCR PP-OCRv5 models on ONNX Runtime inside the server, chosen over Tesseract after a side-by-side test on real slips (notes found on 59/60 vs 34/60); Settings → Recognition can switch it to a vision LLM behind any OpenAI-compatible endpoint (the image is then sent there) — and auto-links a slip when exactly one document within ±5 min carries the transaction's amount with a compatible direction; the note from the slip is shown in the Note column. The Filter dropdown has three AND-combined groups — row kinds, note presence ("With a note" = the user wrote a comment or a document is linked, even one without recognised text — the same rule as the Note column icon) and links ("Linked pairs 🔗" / "Not linked": untick the first to hide both sides of every transfer and cash withdrawal). The Period filter offers presets for the last 1/3/6/12/36 months and "All time" (no lower bound), a month grid (click a month; a second click extends to that month as a continuous range, also across years; whole months are labelled "Jan – Mar 2026") and, last, a custom date range. Suggestions — see the next item.
- Suggestions (the "Suggestion" column between Note and Category, toggleable): three separate bulk actions under Actions ▾ run on the selection — **Find cash withdrawals** (ATM / bank counter debits on a bank account → a new linked credit on the cash account in the same currency; ATM fees and ATM transfers are excluded), **Find transfers between accounts** (the other side on another own bank account: same amount and currency, opposite direction, within ±5 minutes; masked account numbers in the description such as `To X4455`, the owner's name and transfer wording raise the confidence; pairs are assigned best-first across the whole selection, so two identical transfers minutes apart are not paired crosswise), and **Suggest categories** (the category agent — see the next item). Each suggestion carries a 0–10 confidence and a rationale; the dialog shows them (plus the model's reasoning and what was sent to it, for LLM suggestions) and applies or dismisses. Nothing is applied automatically, existing categories and links are never changed; a dismissed suggestion is not offered again. **Export reference set** downloads the selected transactions as JSON (model context without the balance, the user's categories/links, transfer-window neighbours) for evaluating models and rules. The old per-transaction dialog agent was removed. See [docs/plans/transaction-suggestions.md](docs/plans/transaction-suggestions.md).
- Document pipeline: at upload the document time is read from the file name, the image EXIF and the slip QR code (K PLUS references embed the exact time) — the most trusted source wins (QR > date printed on the slip > EXIF > file name) and is shown in the document viewer. Full recognition then runs in the background right after the upload (progress on the Documents screen); once a batch is fully recognised its slips are linked automatically to **outgoing** transactions when the match (±5 min, amount, direction) is unique both ways — otherwise they are flagged "Several candidates" for manual linking. The sender account printed on a slip must agree with the transaction's account (its number, or the mask its already linked slips carry), so a payment from another own account right after a transfer to it is not mistaken for the transfer. Manual links, documents the user unlinked and transaction comments are never touched by automatic linking. Documents can be multi-selected (Shift+click for a range) and deleted together; a deleted document takes its link and slip note with it.
- Transfers between own accounts: two system categories `<<--->>` (income and expense, `categories.system_key`) are created by the app, cannot be deleted or moved and are always listed first. Every new link — a transfer or a cash withdrawal — gives each side without a category the one of its direction; unlinking takes it off where it is still the only category; the user may reassign. The category agent never sees them. See [docs/plans/transfer-categories.md](docs/plans/transfer-categories.md).
- Category agent: **Suggest categories** (Actions ▾) asks an LLM, transaction by transaction (progress, Stop), for one category — any node of the tree — with a 0–10 confidence and a rationale — only for obvious cases: the model may answer "not sure" (`categoryId: null`), and answers below the confidence threshold (Settings → AI, default 8) show as an "agent not sure" mark with the reason (nothing to apply, only dismiss) — the guess is kept, and lowering the threshold turns the guesses that reach it into suggestions without asking the model again; an unsure transaction is not asked again until its input changes; categorised and linked transactions are skipped, nothing is applied. The model gets text only (`SuggestionContext`: no balance, no slip images — their notes were extracted at recognition), the category list of the right kind, the user's own instructions (Settings → AI, editable; the answer format and lists are the app's) and examples **balanced by category**: per category every transaction the user marked as an example (the hideable ✨ column next to the row checkboxes, ✨ on Categories → Examples for the agent, or Actions ▾), however many, and — when fewer than N (default 3) are starred — recent categorised ones topping up to N — plus a few earlier transactions with the same counterparty. Categories screen → tab "Examples for the agent" is a per-category report on whether the examples are enough: how many transactions are categorised and with how many counterparties, which examples the model sees, and notes — nothing categorised, fewer than N, the agent's mistakes (its suggestion vs. the category the transaction is in now) and counterparties whose transactions sit in several categories; a note goes away once a corrected / typical transaction is starred. Every row there has ✨. LLM connections are the user's own, created from presets — OpenAI, Anthropic (native Messages API), OpenRouter, Custom (any OpenAI-compatible endpoint, e.g. Ollama on a local box); one of them is the agent's. Every model call (exact request and response, tokens, time) and every user decision (applied, dismissed, categorised differently, example starred) goes to `agent_log`; Settings → AI shows token usage per model and exports the log as JSON for evals. See [docs/plans/category-agent.md](docs/plans/category-agent.md).
- Every column is resized on its own: drag the right edge of its header (a guide line shows the new edge, the width applies on release; the columns to the right just shift, and the table scrolls sideways if it no longer fits), or double-click it to fit the widest row and the header. Until the first resize the table uses its automatic layout; from then on all column widths are frozen and saved in `app_settings` (`transactions.column_widths`). A `transactions.suggestion_width` saved by earlier versions applies only until then.
- Month separators fill up as you scroll: the fill shows where the row at the bottom of the screen falls in the calendar month. A month closes completely once its last row is passed, even if its transactions stop mid-month; the current month stays at its last transaction's date.
- Actions ▾ on the Transactions screen is split into two columns: **Automated** — anything with a probabilistic outcome (match documents / slip recognition, find cash withdrawals, find transfers, suggest categories, **accept suggestions** — the selection's pending suggestions broken down by confidence and kind, accepted from "confidence ≥ N" for the chosen kinds; a transfer counts once per pair, "agent not sure" marks are never applied) — and **Manual** — done exactly as told (assign a category, mark / unmark agent examples, export a reference set). A connection whose key cannot be used (an unset `env:` variable) is flagged in Settings → AI and in the run dialog, which then cannot start; a newly added connection takes over the agent when its current one is unusable. The old app-seeded OpenRouter default (`env:OPENROUTER_API_KEY`, variable not set) is no longer migrated into a connection.
- Context screen (right, before Documents): date intervals of what was going on in life — a holiday, an illness… — with a colour and a note; intervals may overlap. The Transactions screen has a Context column at the far left, before the checkbox (toggleable), with the contexts of each transaction's local day (hover: title, dates and note of each, two blank lines between events), and the model context of suggestions (`SuggestionContext.lifeContexts`, also in the reference-set export) carries them — see [docs/plans/life-context.md](docs/plans/life-context.md).
- The screen is called **Life context** and has two tabs: **Context** — one free text about the user's life (where they live, family and names, hobbies, what names in notes mean; `app_settings.life.description`), which the category agent gets in its system prompt and the reference set carries as `meta.lifeDescription` — and **Events** — the date intervals above.
- Events can be added and edited right from the Transactions screen: a click on an empty spot of the Context cell opens the event dialog with start and end set to that transaction's day; a click on an event chip opens it for editing (dates, title, colour, note, delete). The dialog is the one of the Life context screen.
- Report opening / closing balance metrics: a click on a cell shows the sum by account with the day of each account's last transaction (`BalanceMetrics.byAccount`), to see what the number rests on. Before an account's first transaction its balance is what that transaction's balance says it already held, corrected for the transaction itself, not zero.
- Report cash metrics (Metrics section), one pair of rows per currency of the selected cash accounts (`ReportResponse.cash`): **Cash received** — every credit on the selected cash accounts in the period, withdrawals from own accounts included; **Cash remaining** — that minus every debit on those accounts (spending with or without a category, deposits back to own accounts, moves to another cash account). Cash isn't kept, so a positive value is spending still to be entered as transactions; negative when older cash was spent. Uncategorised cash spending is not part of it — it shows in the expense section's Uncategorized row. Metrics added later show up in existing reports until hidden (`knownMetrics` in the report config).
- Report → Display → **Unentered cash in expenses** (per report, off by default): shows the Cash remaining sum as one more row of the expense section, under Uncategorized, one row per currency, so the expense total and the net result count that cash as spent. It only changes this view: nothing is written, the metric stays as it was, the row has no drill-down, and negative periods (older cash spent) are kept so the periods add up.
- **Waterfall** report (Водопад, a tab next to Cash Flow; `report_views` row with `kind: "waterfall"` in its config, which a save can never change): one column chart for the whole period, in one currency of the user's accounts, with no breakdown by time, drawn with vertical columns or horizontal bars (a setting of the report). Another setting hides the columns that hold exactly zero, on the screen and in both exports; the two balances always stay, and a category added as a column stays in the side panel while hidden. An expense group can be shown with a brace (the `}` button in the side panel): the brace runs from the first of the group's columns to the last, right after their values when they lie horizontally and right above them when they stand, with the group's full name and whole total at its nose. Pointing at a brace lights up its columns and fades the rest. The user picks which subcategories get a column of their own; the group's column holds the rest, so the total is always the whole group. These columns stand side by side, the arrows move them only among themselves or the group as a whole, and braces don't nest. Both exports carry the groups: the picture draws the braces, the spreadsheet gets a column with the group's name. The handle between the chart and the side panel changes their widths, saved with the report (a double click returns to the default). Columns: opening balance → income, as one column or split into the categories the user added plus **Other income** → the expense categories the user added, in the user's order → **Other expenses** (always there, uncategorised money included) → closing balance. A category column includes its subcategories, except those added as columns of their own: a subcategory can get a column only before its group does and always stands to the left of it, so the group's column shows the rest. The chart's income and expense parts are tinted and captioned with their totals; columns that hold money the chosen categories don't describe (Income while it is one column, Other income, Other expenses) are hatched. When non-zero, one more column between the two parts, **Rates and adjustments**, holds what is neither income nor spending: rate moves and balance changes beyond the operations (correcting rows, statement gaps), so the chart always closes. An account whose history starts within the period opens with what its first row's balance says it already held; the Cash Flow report's balance metrics count it the same way. A button copies the chart to the clipboard as a PNG, or saves the file where the browser doesn't allow that; another exports the chart's numbers to XLSX, one row per column, with the period, currency and rates above them. A line above the chart gives the balance change over the period. Operations are converted at the last rate known on their day, balances at the last one known on the period's edges (stored quotes are one per ISO week; rates ending more than 14 days before the period's end, or before today when the period runs into the future, raise a notice with an **Update rates** button that fetches only the weeks after the latest stored quotes, `refresh_rates`; with fixed rates the notice stands next to the rate it concerns); transfers between selected accounts are excluded, as in Cash Flow. A setting switches to one fixed rate per currency for the whole period: the last rate known on the period's end is suggested and can be corrected, and only the corrections are stored, per report currency; rate movement then disappears from the chart, leaving only the spread of exchanges between own accounts. Accounts in a currency without any rate are left out, with a notice, unless a fixed rate is given for it. A click on a column opens what it consists of: by account for a balance, by category for income and the two "other" columns (with a button to add a category as a column), then the transactions. Server: [server/src/report_waterfall.rs](server/src/report_waterfall.rs); columns and drill-downs: [src/lib/report-waterfall.ts](src/lib/report-waterfall.ts); screen: [src/pages/report/WaterfallPage.tsx](src/pages/report/WaterfallPage.tsx).
- Exchange rates keep themselves current: at startup and every 6 hours the server checks the currencies of the user's accounts (`spawn_rate_refresh`) and, once a new ISO week has begun after a currency's latest quote, fetches from that quote on. A failed fetch (no network, the service is down) is only logged and retried at the next check.
- A page reload keeps the current screen and its filters (`useViewState`, per browser tab); a fresh start opens the start screen. `index.html` is served with `Cache-Control: no-cache`, so a reload always picks up a new build.
- Report period uses the same dropdown as the Transactions screen: last 1/3/6/12/36 months and all time (stored as rolling presets), a month grid and a custom range (stored as fixed dates).
- The report's tab is called ДДС (tooltip «Движение денежных средств»), Cash Flow in English: names the app gave the report are stored in the DB but shown translated ([src/lib/report-name.ts](src/lib/report-name.ts)); a name the user typed is shown as is.
- Report cell drill-down (click a value in the report): the list of transactions behind the cell has a Categories column — a click on the categories picks one category for the whole amount (or clears them), ✎ opens the split editor; a click elsewhere on the row opens the full transaction dialog. Category edits stay pending (row highlighted) until the explicit Save (closing with unsaved edits asks to save or discard); after Save the list and the report behind it are recomputed at once. Its Comment column follows the same rule as the Transactions Note column: the user's comment, otherwise the note recognised on a linked slip. The list sorts by a click on the Date, Amount or Peer header (again to reverse; rows without a peer stay last). The cash account's Records table does the same; CSV export keeps only the user's comment, so the two stay distinguishable.
- Documents screen: four filter groups combined with AND — time extracted / not, recognition done / not, linked / not, several candidates — each option with its count under the other filters. The background recognition queue has Pause / Resume: Pause finishes the document in flight and stops (linking too); the flag is stored in `app_settings` and survives a restart.
- The data directory is fixed at server startup (`FINANCES_DATA_DIR` / Docker volume); Settings displays the current path. Runtime directory switching from the UI was removed together with the desktop build.

In the queue (`TO REVIEW` in [TODO.md](TODO.md)):
- Acceptance of the desktop → web migration (Docker image, registry publishing, compose).
- Acceptance of the category dictionary.
- Acceptance of the data model and import.

Not in the MVP:
- Auto-categorisation (rules that assign categories to imported transactions automatically).
- Tags, reports, budgets.
- Multi-currency transfers between accounts.
- Bank-specific parsers for every bank (currently the universal CSV plus the presets listed above).
- Editing a single transaction — currently only bulk import + comment + categories + batch deletion.
- Currencies with scale ≠ 2 (JPY, KWD).
- DB encryption.

# docs/ROADMAP.md — plan card

Source: `docs/ROADMAP.md`. Translated 2026-11-26 into the uniform card shape; no new work is invented. The source document remains authoritative.

## Exact file paths

| 11 | CLI and TUI | CLOSED | exit_codes 1 passed (0..5 plus scripted TUI); 404->1 mutant reddened it; tui-session.sh added; capabilities now reports tui=true |
| 13 | gate, CI, OpenAPI diff | CLOSED | `bash scripts/gate.sh all` -> GATE_ALL_EXIT=0 across 12 stages; CI workflow runs the same gate; OpenAPI contract mutant reddened the check |
- Row 1 REUSE Cargo workspace pattern from darkhold; ADAPT gate.sh single-command pattern; BUILD nothing new.
- Row 9 REUSE loom-core `ramp`/`score`, live tag votes and search results; ADAPT per-surface ceilings from `config.toml`; BUILD the recommendations route, `docs/ROUTE_TABLE.md` and the two gates. The secrecy gate ignores publisher-written `name`/`description`, since user copy is not our mechanism.
- Row 11 REUSE clap/ratatui/crossterm already in the workspace and the estate exit-code convention (0/1/2/3/4/5); ADAPT the typed API into JSON stdout; BUILD loomctl, scripted TUI and tui-session.sh.
- Row 12 REUSE estate `ui/dist/tokens.css` via `scripts/sync-chrome.sh` and the estate nginx chrome injection (deploy row); ADAPT the typed API into Svelte pages; BUILD an adapter-static SvelteKit PWA with prerendered first paint, SPA fallback, service worker and exact-marker canary.

## Copy-pasteable code / commands

No fenced command block was recorded in the source document.

## Verification command and expected output

One row per task. A row closes on its own gate output, pasted in the commit message.
| 1 | repo skeleton, gates, state notes | CLOSED | fc8f780: cargo check green, gate repo ok |
| 12 | SvelteKit PWA with real HTML | CLOSED | blank-canary PASS (3039 bytes, exact marker, heading, recommendation strip); service worker + manifest wired; exact-marker mutant reddened the canary |
| 13 | gate, CI, OpenAPI diff | CLOSED | `bash scripts/gate.sh all` -> GATE_ALL_EXIT=0 across 12 stages; CI workflow runs the same gate; OpenAPI contract mutant reddened the check |
| 14 | deploy on thinkcentre | CLOSED locally | backup PASS, 26 feeds ingested, app on 8079, nginx 8082, live HTML/API/share/PWA verified; public tunnel hostname still needs a Cloudflare dashboard change |
- Row 1 REUSE Cargo workspace pattern from darkhold; ADAPT gate.sh single-command pattern; BUILD nothing new.
- Row 2 REUSE the existing lh-pg-test Postgres cluster (new dedicated database); ADAPT scratch-schema test pattern; BUILD the nine-table schema.
- Row 9 REUSE loom-core `ramp`/`score`, live tag votes and search results; ADAPT per-surface ceilings from `config.toml`; BUILD the recommendations route, `docs/ROUTE_TABLE.md` and the two gates. The secrecy gate ignores publisher-written `name`/`description`, since user copy is not our mechanism.
- Row 11 REUSE clap/ratatui/crossterm already in the workspace and the estate exit-code convention (0/1/2/3/4/5); ADAPT the typed API into JSON stdout; BUILD loomctl, scripted TUI and tui-session.sh.
- Row 13 REUSE cargo fmt/clippy/test and the estate probe/gate convention; ADAPT a single gate dispatcher for all rows; BUILD OpenAPI artifact/version drift check and GitHub Actions workflow.

## RED/GREEN evidence

| 1 | repo skeleton, gates, state notes | CLOSED | fc8f780: cargo check green, gate repo ok |
| 2 | database schema and store tests | CLOSED | 3 tests green: 9 tables, idempotent, duplicate position rejected |
| 3 | pure domain rules (loom-core) | CLOSED | fc8f780: 4 tests green (RED observed first) |
| 4 | bundle store + anonymous create + edit token | CLOSED | 2 tests green: order kept, wrong/rotated token refused; API routes still row 5 |
| 5 | typed API, OpenAPI, bundle routes | CLOSED | bundle_share 1 passed; openapi 1 passed; /b/{id} renders one Bluesky link per feed; generated paths 2, schemas 5 |
| 6 | tag votes and confidence floor | CLOSED | tag_aggregate 1 passed; RED was 404; mutant floor=4 reddened it, restored |
| 8 | read-only ingest from both generators | CLOSED | ingest 2 passed; recorded 14+12 live feeds, 26 indexed; PK conflict idempotent; 1 retired on removal; 0 PDS write verbs |
| 10 | sunset rule and capability document | CLOSED | sunset 1 passed; 19 reports -> 201, 20 -> 401 auth_required, old token PATCH -> 200; `>=` mutant reddened it |
| 11 | CLI and TUI | CLOSED | exit_codes 1 passed (0..5 plus scripted TUI); 404->1 mutant reddened it; tui-session.sh added; capabilities now reports tui=true |
| 12 | SvelteKit PWA with real HTML | CLOSED | blank-canary PASS (3039 bytes, exact marker, heading, recommendation strip); service worker + manifest wired; exact-marker mutant reddened the canary |
| 13 | gate, CI, OpenAPI diff | CLOSED | `bash scripts/gate.sh all` -> GATE_ALL_EXIT=0 across 12 stages; CI workflow runs the same gate; OpenAPI contract mutant reddened the check |

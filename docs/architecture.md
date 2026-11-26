# Loom — architecture

Measured 2026-11-26 from this repository and from `estate.toml` (`[[site]] name = "loom"`). Where the two disagree, the declaration is quoted with its source rather than silently reconciled. Repo-specific docs stay authoritative; this is the uniform map.

## Runtime processes and ports

| fact | declared value | source |
|---|---|---|
| hostname | `loom.polarisocial.xyz` | `estate.toml` |
| app port | `8079` | `estate.toml` |
| nginx port | `8082` | `estate.toml` |
| unit | `loom.service` (scope `user`) | `estate.toml` |
| health | `/healthz` | `estate.toml` |
| vhost | `own`; probe `true`, assert_version `false` | `estate.toml` |

Site status in the manifest: `live`. Additional declarations: `identity = "off"`, `inbox = "off"`, `search = "local"`, `taste = "off"`, `recs = "local"`, `loops = "off"`, `media = "off"`, `comments = "off"`, `preservation = "off"`, `federation = []`, `feeds = false`, `export = "off"`.

## Data stores

One Postgres database (`docs/SPEC.md` line 13; `README.md`); sqlx with runtime-tokio/postgres in `Cargo.toml`.

Counted from the tree: 0 SQL migration files; sources are listed in `docs/FEATURES.csv`.

## Module boundaries

Workspace/declared modules from `Cargo.toml`: `crates/loom-core`, `crates/loom-store`, `crates/loom-api`, `crates/loom-cli`.

Top-level directories in this checkout: `.github`, `crates`, `docs`, `frontend`, `scripts`.

Routes declared in the estate manifest: `capabilities = "/api/v1/capabilities"`, `search = "/api/v1/search"`.

## Deploy chain

- `build`: `"CARGO_TARGET_DIR=~/.cargo-target/loom cargo build --release -p loom-api --bin loom-server"` — `estate.toml:[site.deploy]`
- `restart`: `"systemctl --user restart loom.service"` — `estate.toml:[site.deploy]`
- `verify`: `"loom.polarisocial.xyz"` — `estate.toml:[site.deploy]`

## Verification and docs map

- `README.md: cargo check --workspace --locked`
- `README.md: bash scripts/gate.sh repo`
- `docs/SPEC.md: cargo check --workspace --locked`
- `docs/SPEC.md: bash scripts/gate.sh repo`
- `docs/STATE.md: | workspace | cargo check --workspace | Finished dev profile |`

- Feature ledger: `docs/FEATURE-LEDGER.md` (21 rows, statuses measured 2026-11-26).
- Plan cards: `docs/plans/README.md`.
- Refusals: `docs/DECISIONS.md`.
- Current state: `docs/STATUS.md`.
- Document inventory: 7 docs files at depth ≤ 3 from this pass's count; 0 plan documents and 0 ADR records.

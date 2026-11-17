# Loom — specification

Status: implementation gate, 2026-11-17. This file is the repository-facing summary; the full specification and plan
live in the estate vault as `~/secondbrain/10-Projects/loom-spec.md` and `loom-plan.md`.

## Product

A bundle-first, user-driven directory for ATProto custom feeds. A reader groups feeds into a named bundle and shares one
link. A bundle is the primary object because it is shareable by a reader with no special permission (D01).

## Shape

- One Rust workspace, one Postgres database, one SvelteKit PWA.
- Anonymous edit tokens travel in share links so the first contribution costs nothing (D02).
- No feed generator, no post ranking and no accounts before the declared sunset trigger.
- Runtime-typed SQL with `query_as` until sqlx-cli and the crate agree on a major version (D03).
- Migrations are idempotent; the first GREEN run proved one-shot DDL fails on a second run (D04).

## Non-goals

- Publishing feeds the reader does not own or have permission to name.
- Ranking posts or readers; loom orders directories, not content.
- Becoming an identity provider or a media host.

## Gates

    cargo check --workspace --locked
    bash scripts/gate.sh repo

## Decisions

See `docs/DECISIONS.md`. Decisions are recorded where they are made; this file does not duplicate them.

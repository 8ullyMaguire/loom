# loom — execution-ready plan cards

Generated 2026-11-26 from plan documents that exist in this checkout. These cards translate existing files; they create no new work. The source document remains authoritative for detail. Cards carry exact file paths, verbatim commands from the source, and RED/GREEN evidence only where the source actually records it.

## Index

-
 
`
d
o
c
s
/
R
O
A
D
M
A
P
.
m
d
`



## Cards


### Card 1 — Loom — roadmap

Source: `docs/ROADMAP.md` (unmodified).

Files named in the source: `/feeds.json`, `docs/ROUTE_TABLE.md`, `ui/dist/tokens.css`, `scripts/sync-chrome.sh`.

No command block in the source. Verification: `cargo check --workspace --locked` (the repository's own gate; the plan records no command).

Evidence recorded in the source:

- | 3 | pure domain rules (loom-core) | CLOSED | fc8f780: 4 tests green (RED observed first) |
- | 6 | tag votes and confidence floor | CLOSED | tag_aggregate 1 passed; RED was 404; mutant floor=4 reddened it, restored |
- | 12 | SvelteKit PWA with real HTML | CLOSED | blank-canary PASS (3039 bytes, exact marker, heading, recommendation strip); service worker + manifest wired; exact-marker mutant reddened the canary |
- | 14 | deploy on thinkcentre | CLOSED locally | backup PASS, 26 feeds ingested, app on 8079, nginx 8082, live HTML/API/share/PWA verified; public tunnel hostname still needs a Cloudflare dashboard change |


# Loom feature ledger

Generated 2026-11-26 from `docs/FEATURES.csv` (21 rows). Each row translates an existing declaration in this repository or in `estate.toml`; no feature is invented. A `declared` row means the estate or repo declares it, not that it was live-probed; `observed` means the path or command was read from the tree; `off` is a refusal carried by the manifest. The CSV is the source; edit it, then regenerate this file.

| status | rows |
|---|---:|
| declared | 12 |
| documented | 3 |
| observed | 4 |
| off | 2 |

| area | rows |
|---|---:|
| capability | 12 |
| gate | 3 |
| module | 4 |
| route | 2 |

Regenerate the count tables from the CSV with:

```sh
python3 - <<'PY'
import csv, collections
rows=list(csv.DictReader(open('docs/FEATURES.csv',newline='',encoding='utf-8')))
print(len(rows), dict(collections.Counter(r['status'] for r in rows)), dict(collections.Counter(r['area'] for r in rows)))
PY
```

Expected on 2026-11-26: `21 {'declared': 12, 'off': 2, 'observed': 4, 'documented': 3} {'capability': 12, 'route': 2, 'module': 4, 'gate': 3}`.

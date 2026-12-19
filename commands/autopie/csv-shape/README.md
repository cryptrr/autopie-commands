### Check CSV Structure

Check a UTF-8 CSV for uneven records and duplicate or empty headings without printing cell values.

#### Command

- Path: `default`
- Command slug: ``
- Type: `SHARE`

```sh
#@PYTHON
import json
import os
from pathlib import Path

source = Path(os.environ.get("INPUT_FILE", ""))
if not source.is_file():
    raise SystemExit("Share a readable file")

import csv

with source.open(encoding="utf-8-sig", newline="") as stream:
    rows = csv.reader(stream, strict=True)
    header = next(rows, None)
    if not header:
        raise SystemExit("Expected a CSV header")
    labels = [name.strip() for name in header]
    named = [name for name in labels if name]
    count = bad = 0
    first_bad = None
    for row in rows:
        if not row:
            continue
        count += 1
        if len(row) != len(header):
            bad += 1
            if first_bad is None:
                first_bad = rows.line_num
result = {
    "columns": len(header),
    "data_rows": count,
    "blank_headings": len(labels) - len(named),
    "repeated_headings": len(named) - len(set(named)),
    "uneven_rows": bad,
    "first_uneven_row_end_line": first_bad,
}

print(json.dumps(result, indent=2))
print("#@AUTOPIE " + json.dumps({"type": "output", "value": result}))
```

- Flags: `--show-loading-screen-small`

#### Extras

No extras.

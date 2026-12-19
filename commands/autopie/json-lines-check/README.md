### Check JSON Lines

Validate a UTF-8 JSON Lines file one record at a time and report the first invalid line without logging its contents.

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

def reject_constant(_):
    raise ValueError("Non-standard number")


count = 0
objects = 0
with source.open(encoding="utf-8") as stream:
    for line_number, line in enumerate(stream, 1):
        try:
            record = json.loads(line, parse_constant=reject_constant, parse_int=str)
        except (ValueError, RecursionError):
            raise SystemExit(f"Cannot parse JSON on line {line_number}") from None
        count += 1
        if isinstance(record, dict):
            objects += 1
result = {"records": count, "objects": objects, "other_values": count - objects}

print(json.dumps(result, indent=2))
print("#@AUTOPIE " + json.dumps({"type": "output", "value": result}))
```

- Flags: `--show-loading-screen-small`

#### Extras

No extras.

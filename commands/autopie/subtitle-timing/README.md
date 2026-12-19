### Inspect SRT Timing

Read UTF-8 SubRip cues and report overlaps, nonpositive durations and out-of-order starts without changing the subtitles.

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

import re

stamp = r"(\d{2,}):([0-5]\d):([0-5]\d),(\d{3})"
timing = re.compile(stamp + r"\s*-->\s*" + stamp)


def millis(parts):
    h, m, s, ms = map(int, parts)
    return ((h * 60 + m) * 60 + s) * 1000 + ms


spans = []
invalid = backwards = 0
previous = None
at_header = True
with source.open(encoding="utf-8-sig") as stream:
    for number, line in enumerate(stream, 1):
        text = line.strip()
        if not text:
            at_header = True
            continue
        if not at_header or text.isdecimal():
            continue
        match = timing.fullmatch(text)
        if not match:
            raise SystemExit(f"Expected standard SRT timing at line {number}")
        at_header = False
        start = millis(match.groups()[:4])
        end = millis(match.groups()[4:])
        if previous is not None and start < previous:
            backwards += 1
        previous = start
        if end <= start:
            invalid += 1
        else:
            spans.append((start, end))

if not spans and not invalid:
    raise SystemExit("No subtitle timings found")
latest = overlaps = 0
for start, end in sorted(spans):
    if start < latest:
        overlaps += 1
    latest = max(latest, end)
result = {
    "cues": len(spans) + invalid,
    "nonpositive_durations": invalid,
    "out_of_order_starts": backwards,
    "overlapping_cues_in_time_order": overlaps,
}

print(json.dumps(result, indent=2))
print("#@AUTOPIE " + json.dumps({"type": "output", "value": result}))
```

- Flags: `--show-loading-screen-small`

#### Extras

No extras.

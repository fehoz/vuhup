# wanan

This repository holds wanan, a dependency-free Python helper that makes burst report on log files predictable.

wanan: compact log utility for burst report (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wanan input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Why

The tool exists because trace IDs may be hex, UUIDs or base64 depending on the tracer. A related trap is that log rotation can split one event across two files.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
wanan: line 1: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
wanan: line 2: warn - log rotation can split one event across two files
wanan: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
wanan: line 4: fix - multi-line stack traces break line-oriented tools
wanan: line 5: ok - time zones are often implied rather than written
wanan: line 6: ok - timestamps come in several formats in the same file once ser
wanan: line 7: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

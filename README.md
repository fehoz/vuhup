# xudor

xudor now covers rasuses, sesaful and kukugub, and it is still the one small tool for this job that is easy to read and test.

xudor: compact log utility for level score (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: timestamps come in several formats in the same file once services are mixed, and ANSI colour codes end up in files when a TTY is detected wrongly.

## Usage

```sh
python -m xudor input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written.

## Example report

```
xudor: line 1: fix - timestamps come in several formats in the same file once ser
xudor: line 2: fix - ANSI colour codes end up in files when a TTY is detected wro
xudor: line 3: fix - log rotation can split one event across two files
xudor: line 4: warn - multi-line stack traces break line-oriented tools
xudor: line 5: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
xudor: line 6: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

xudor only handles level score for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

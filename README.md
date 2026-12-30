# hozen

hozen is a small Python tool for vary report on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

hozen: compact http utility for vary report (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Usage

```sh
python -m hozen input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because redirects drop or keep the method depending on the status code. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.
- A 304 response carries no body, so validators matter.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter.

## Example report

```
hozen: request 1: fix - redirects drop or keep the method depending on the status co
hozen: request 2: ok - header names are case-insensitive but some proxies still man
hozen: request 3: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
hozen: request 4: warn - a CORS preflight is only sent for non-simple methods or head
hozen: request 5: fix - Vary: Origin is needed when the allowed origin depends on th
hozen: request 6: fix - a 304 response carries no body, so validators matter
hozen: request 7: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

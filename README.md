# camaw

camaw is a small Python tool for csp scan on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

camaw: compact http utility for csp scan (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

The tool exists because Vary: Origin is needed when the allowed origin depends on the request. A related trap is that Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Usage

```sh
python -m camaw input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.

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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter.

## Example report

```
camaw: request 1: fix - Vary: Origin is needed when the allowed origin depends on th
camaw: request 2: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
camaw: request 3: ok - a CORS preflight is only sent for non-simple methods or head
camaw: request 4: fix - header names are case-insensitive but some proxies still man
camaw: request 5: warn - redirects drop or keep the method depending on the status co
camaw: request 6: ok - a 304 response carries no body, so validators matter
camaw: request 7: warn - Vary: Origin is needed when the allowed origin depends on th
camaw: request 8: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

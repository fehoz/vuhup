# welex

welex checks network identifiers for ipv6 watch problems and prints a short, stable report you can diff in CI.

welex: compact net utility for ipv6 watch (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: 4-byte ASNs can be written as plain integers or in asdot notation, and CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m welex input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
welex: record 1: warn - 4-byte ASNs can be written as plain integers or in asdot not
welex: record 2: fix - CIDR blocks with host bits set are accepted by some tools an
welex: record 3: fix - leading zeros in dotted IPv4 are octal to some libraries
welex: record 4: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
welex: record 5: warn - IPv6 addresses have several valid textual forms for the same
welex: record 6: warn - private and reserved ranges change slowly but do change (RFC
welex: record 7: fix - 4-byte ASNs can be written as plain integers or in asdot not
welex: record 8: fix - CIDR blocks with host bits set are accepted by some tools an
welex: record 9: warn - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

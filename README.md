# gaquh

gaquh now covers ditudiv, gekizif and mobeliz, and it is still the one small tool for this job that is easy to read and test.

gaquh: compact net utility for bogon scan (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Two details cause most bugs here. First, leading zeros in dotted IPv4 are octal to some libraries. Second, zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gaquh input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
gaquh: record 1: ok - leading zeros in dotted IPv4 are octal to some libraries
gaquh: record 2: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
gaquh: record 3: fix - 4-byte ASNs can be written as plain integers or in asdot not
gaquh: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
gaquh: record 5: warn - IPv6 addresses have several valid textual forms for the same
gaquh: record 6: warn - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

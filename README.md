# wewak

wewak grew out of a script I kept copying between projects to handle subnet map in network identifiers.

wewak: compact net utility for subnet map (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Usage

```sh
python -m wewak input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: zone identifiers such as %eth0 are part of link-local IPv6 text, and 4-byte ASNs can be written as plain integers or in asdot notation.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
wewak: record 1: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
wewak: record 2: ok - 4-byte ASNs can be written as plain integers or in asdot not
wewak: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
wewak: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

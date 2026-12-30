# qanur

qanur grew out of a script I kept copying between projects to handle type stats in CSV files.

qanur: compact csv utility for type stats (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qanur input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that mixed line endings appear when files are concatenated.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Header names often differ only in case, spaces or punctuation.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
qanur: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
qanur: row 2: ok - mixed line endings appear when files are concatenated
qanur: row 3: ok - empty trailing columns change the field count per row
qanur: row 4: warn - header names often differ only in case, spaces or punctuatio
qanur: row 5: fix - numeric-looking IDs lose leading zeros when opened in spread
qanur: row 6: ok - Excel adds a BOM and may use semicolons in some locales
qanur: row 7: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
qanur: row 8: warn - mixed line endings appear when files are concatenated
qanur: row 9: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

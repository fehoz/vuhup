# dikac

dikac checks text strings for ngram summary problems and prints a short, stable report you can diff in CI.

dikac: compact text utility for ngram summary (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Usage

```sh
python -m dikac input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because case folding is not the same as lowercasing for some scripts. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
dikac: string 1: fix - case folding is not the same as lowercasing for some scripts
dikac: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
dikac: string 3: fix - the longest common subsequence is quadratic in time without 
dikac: string 4: fix - a similarity ratio needs a stated denominator to be comparab
dikac: string 5: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

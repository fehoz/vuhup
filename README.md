# mugig

mugig now covers sefavag, mubanep and kilelaz, and it is still the one small tool for this job that is easy to read and test.

mugig: compact text utility for sentence trace (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Usage

```sh
python -m mugig input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because Unicode normalization (NFC vs NFD) changes byte-level comparisons. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.
- Whitespace includes more than space and tab in Unicode.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode.

## Example report

```
mugig: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
mugig: string 2: fix - a similarity ratio needs a stated denominator to be comparab
mugig: string 3: warn - case folding is not the same as lowercasing for some scripts
mugig: string 4: ok - the longest common subsequence is quadratic in time without 
mugig: string 5: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

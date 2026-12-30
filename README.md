# xavan

This repository holds xavan, a dependency-free Python helper that makes zero scan on text strings predictable.

xavan: compact text utility for zero scan (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: case folding is not the same as lowercasing for some scripts, and the longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xavan input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
xavan: string 1: fix - case folding is not the same as lowercasing for some scripts
xavan: string 2: fix - the longest common subsequence is quadratic in time without 
xavan: string 3: warn - whitespace includes more than space and tab in Unicode
xavan: string 4: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
xavan: string 5: ok - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

# tiqil

tiqil grew out of a script I kept copying between projects to handle indent summary in text strings.

tiqil: compact text utility for indent summary (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Unicode normalization (NFC vs NFD) changes byte-level comparisons, and whitespace includes more than space and tab in Unicode.

## Usage

```sh
python -m tiqil input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N strings |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning.

## Example report

```
tiqil: string 1: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
tiqil: string 2: fix - whitespace includes more than space and tab in Unicode
tiqil: string 3: fix - case folding is not the same as lowercasing for some scripts
tiqil: string 4: warn - grapheme clusters, not code points, are what users see as ch
tiqil: string 5: fix - a similarity ratio needs a stated denominator to be comparab
tiqil: string 6: warn - the longest common subsequence is quadratic in time without 
tiqil: string 7: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
tiqil: string 8: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

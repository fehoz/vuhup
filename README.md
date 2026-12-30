# kisev

kisev checks text strings for zero guard problems and prints a short, stable report you can diff in CI.

kisev: compact text utility for zero guard (python)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/vuhup
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kisev input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the longest common subsequence is quadratic in time without pruning, and Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts.

## Example report

```
kisev: string 1: fix - the longest common subsequence is quadratic in time without 
kisev: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
kisev: string 3: ok - whitespace includes more than space and tab in Unicode
kisev: string 4: warn - grapheme clusters, not code points, are what users see as ch
kisev: string 5: ok - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

kisev only handles zero guard for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

# luguq

luguq checks JSON documents for ref watch problems and prints a short, stable report you can diff in CI.

luguq: compact json utility for ref watch (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Usage

```sh
npx luguq input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Second, key order is not significant, so canonical output needs an explicit sort.

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- A UTF-8 byte order mark before the first brace breaks many strict parsers.
- NaN and Infinity are not valid JSON even though JavaScript can print them.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. Deeply nested arrays can exhaust a recursive parser's stack. A UTF-8 byte order mark before the first brace breaks many strict parsers. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
luguq: document 1: warn - duplicate object keys are legal per RFC 8259 but most parser
luguq: document 2: warn - key order is not significant, so canonical output needs an e
luguq: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
luguq: document 4: ok - a UTF-8 byte order mark before the first brace breaks many s
luguq: document 5: fix - NaN and Infinity are not valid JSON even though JavaScript c
luguq: document 6: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
luguq: document 7: ok - duplicate object keys are legal per RFC 8259 but most parser
luguq: document 8: warn - key order is not significant, so canonical output needs an e
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

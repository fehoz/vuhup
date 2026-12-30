# fiwor

fiwor grew out of a script I kept copying between projects to handle ref guard in JSON documents.

fiwor: compact json utility for ref guard (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fiwor input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, NaN and Infinity are not valid JSON even though JavaScript can print them. Second, a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Key order is not significant, so canonical output needs an explicit sort.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort.

## Example report

```
fiwor: document 1: warn - NaN and Infinity are not valid JSON even though JavaScript c
fiwor: document 2: warn - a UTF-8 byte order mark before the first brace breaks many s
fiwor: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
fiwor: document 4: fix - duplicate object keys are legal per RFC 8259 but most parser
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

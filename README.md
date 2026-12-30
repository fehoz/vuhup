# corog

corog checks checksums and digests for crc lint problems and prints a short, stable report you can diff in CI.

corog: compact hash utility for crc lint (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx corog input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
corog: digest 1: warn - line-ending conversion changes the hash of a text file
corog: digest 2: warn - truncated digests are common in UIs but weaker
corog: digest 3: fix - SRI strings prefix the algorithm name, which plain digests l
corog: digest 4: fix - the same file hashed in text mode on Windows can differ
corog: digest 5: ok - hex digests may be upper or lower case for the same value
corog: digest 6: ok - base64 and base64url encodings differ in two characters and 
corog: digest 7: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

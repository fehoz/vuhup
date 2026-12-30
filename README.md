# xezaf

xezaf checks checksums and digests for etag scan problems and prints a short, stable report you can diff in CI.

xezaf: compact hash utility for etag scan (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: SRI strings prefix the algorithm name, which plain digests lack, and base64 and base64url encodings differ in two characters and padding.

## Usage

```sh
npx xezaf input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file.

## Example report

```
xezaf: digest 1: warn - SRI strings prefix the algorithm name, which plain digests l
xezaf: digest 2: ok - base64 and base64url encodings differ in two characters and 
xezaf: digest 3: ok - hex digests may be upper or lower case for the same value
xezaf: digest 4: ok - the same file hashed in text mode on Windows can differ
xezaf: digest 5: ok - truncated digests are common in UIs but weaker
xezaf: digest 6: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

xezaf only handles etag scan for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

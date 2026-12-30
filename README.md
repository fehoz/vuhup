# liguj

liguj grew out of a script I kept copying between projects to handle salt report in checksums and digests.

liguj: compact hash utility for salt report (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx liguj input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file.

## Example report

```
liguj: digest 1: ok - hex digests may be upper or lower case for the same value
liguj: digest 2: ok - truncated digests are common in UIs but weaker
liguj: digest 3: fix - base64 and base64url encodings differ in two characters and 
liguj: digest 4: warn - SRI strings prefix the algorithm name, which plain digests l
liguj: digest 5: ok - the same file hashed in text mode on Windows can differ
liguj: digest 6: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

# qosal

This repository holds qosal, a dependency-free TypeScript helper that makes multiline watch on environment files predictable.

qosal: compact env utility for multiline watch (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Why

Two details cause most bugs here. First, export prefixes are accepted by some loaders and not others. Second, .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qosal input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Multi-line values need quotes and are often mishandled.

## Example report

```
qosal: variable 1: warn - export prefixes are accepted by some loaders and not others
qosal: variable 2: ok - .env files have no single standard for quoting or escaping
qosal: variable 3: ok - secrets end up in .env files that get committed
qosal: variable 4: ok - variable expansion like ${VAR} is loader-specific
qosal: variable 5: warn - duplicate keys silently override earlier ones
qosal: variable 6: warn - multi-line values need quotes and are often mishandled
qosal: variable 7: warn - export prefixes are accepted by some loaders and not others
qosal: variable 8: ok - .env files have no single standard for quoting or escaping
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

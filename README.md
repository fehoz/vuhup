# fuweg

fuweg checks environment files for multiline count problems and prints a short, stable report you can diff in CI.

fuweg: compact env utility for multiline count (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fuweg input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, variable expansion like ${VAR} is loader-specific. Second, export prefixes are accepted by some loaders and not others.

## Edge cases it handles

- Secrets end up in .env files that get committed.
- Duplicate keys silently override earlier ones.
- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Variable expansion like ${VAR} is loader-specific. Export prefixes are accepted by some loaders and not others. Secrets end up in .env files that get committed. Duplicate keys silently override earlier ones. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled.

## Example report

```
fuweg: variable 1: warn - variable expansion like ${VAR} is loader-specific
fuweg: variable 2: warn - export prefixes are accepted by some loaders and not others
fuweg: variable 3: ok - secrets end up in .env files that get committed
fuweg: variable 4: fix - duplicate keys silently override earlier ones
fuweg: variable 5: warn - .env files have no single standard for quoting or escaping
fuweg: variable 6: ok - multi-line values need quotes and are often mishandled
fuweg: variable 7: ok - variable expansion like ${VAR} is loader-specific
fuweg: variable 8: ok - export prefixes are accepted by some loaders and not others
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

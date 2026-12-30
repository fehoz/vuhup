# sazun

This repository holds sazun, a dependency-free TypeScript helper that makes unused report on environment files predictable.

sazun: compact env utility for unused report (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Usage

```sh
npx sazun input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because duplicate keys silently override earlier ones. A related trap is that export prefixes are accepted by some loaders and not others.

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- .env files have no single standard for quoting or escaping.
- Secrets end up in .env files that get committed.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed variable; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Duplicate keys silently override earlier ones. Export prefixes are accepted by some loaders and not others. Variable expansion like ${VAR} is loader-specific. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed. Multi-line values need quotes and are often mishandled.

## Example report

```
sazun: variable 1: ok - duplicate keys silently override earlier ones
sazun: variable 2: warn - export prefixes are accepted by some loaders and not others
sazun: variable 3: fix - variable expansion like ${VAR} is loader-specific
sazun: variable 4: ok - .env files have no single standard for quoting or escaping
sazun: variable 5: ok - secrets end up in .env files that get committed
sazun: variable 6: warn - multi-line values need quotes and are often mishandled
sazun: variable 7: warn - duplicate keys silently override earlier ones
sazun: variable 8: fix - export prefixes are accepted by some loaders and not others
sazun: variable 9: ok - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

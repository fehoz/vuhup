# zahag

zahag grew out of a script I kept copying between projects to handle slot guard in cron schedules.

zahag: compact cron utility for slot guard (typescript)


## Links

- [Releases](https://github.com/fehoz/vuhup/releases) and [wiki](https://github.com/fehoz/vuhup/wiki)

## Usage

```sh
npx zahag input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Second, quiet hours spanning midnight need wrap-around logic.

## Install

```sh
npm install github:fehoz/vuhup
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- @reboot and other macros are not portable across schedulers.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N expressions |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Quiet hours spanning midnight need wrap-around logic. Some implementations accept seconds as a sixth field and others reject it. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour. Time zones must be explicit or the host clock decides.

## Example report

```
zahag: expression 1: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
zahag: expression 2: ok - quiet hours spanning midnight need wrap-around logic
zahag: expression 3: ok - some implementations accept seconds as a sixth field and oth
zahag: expression 4: warn - @reboot and other macros are not portable across schedulers
zahag: expression 5: fix - daylight-saving transitions can skip or repeat a scheduled h
zahag: expression 6: fix - time zones must be explicit or the host clock decides
zahag: expression 7: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
zahag: expression 8: warn - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

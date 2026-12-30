# Using paror

This usage guide shows how to run paror on environment files, from a one-off ini guard check to a step in a CI job.

```sh
npx paror input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--fix` | write a corrected copy next to the input |

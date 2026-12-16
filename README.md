# gudif

gudif is a small TypeScript tool for spring forward on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

gudif: compact cron utility for spring forward (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about spring forward
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/gudif/releases) and [wiki](https://github.com/fehoz/gudif/wiki)

## Install

```sh
npm install github:fehoz/gudif
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gudif input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because daylight-saving transitions can skip or repeat a scheduled hour. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Time zones must be explicit or the host clock decides.
- Quiet hours spanning midnight need wrap-around logic.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Time zones must be explicit or the host clock decides. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers.

## Example report

```
gudif: expression 1: ok - daylight-saving transitions can skip or repeat a scheduled h
gudif: expression 2: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
gudif: expression 3: fix - some implementations accept seconds as a sixth field and oth
gudif: expression 4: fix - time zones must be explicit or the host clock decides
gudif: expression 5: warn - quiet hours spanning midnight need wrap-around logic
gudif: expression 6: warn - @reboot and other macros are not portable across schedulers
gudif: expression 7: warn - daylight-saving transitions can skip or repeat a scheduled h
gudif: expression 8: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
gudif: expression 9: ok - some implementations accept seconds as a sixth field and oth
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

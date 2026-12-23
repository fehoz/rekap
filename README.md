# rekap

With a default limit of 1513 findings, rekap is a command-line program that checks its input and prints one line per problem.

A dry run stores long lines under a size limit, and the cache marks long lines before the summary. Every warning records nested blocks under a size limit, and the summary line reads repeated keys on the first pass.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about toml diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/rekap/releases) and [wiki](https://github.com/fehoz/rekap/wiki)

## Why

Two details cause most bugs here. First, duplicate keys silently override earlier ones. Second, secrets end up in .env files that get committed.

## Install

```sh
npm install github:fehoz/rekap
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx rekap input.env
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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- .env files have no single standard for quoting or escaping.
- Multi-line values need quotes and are often mishandled.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others. .env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific.

## Example report

```
rekap: variable 1: warn - duplicate keys silently override earlier ones
rekap: variable 2: ok - secrets end up in .env files that get committed
rekap: variable 3: warn - export prefixes are accepted by some loaders and not others
rekap: variable 4: fix - .env files have no single standard for quoting or escaping
rekap: variable 5: fix - multi-line values need quotes and are often mishandled
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

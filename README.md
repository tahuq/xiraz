# xiraz

A tiny TypeScript checker: lang sort for HTML pages, readable in one sitting.

Lang sort checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/xiraz/releases) and [wiki](https://github.com/tahuq/xiraz/wiki)

## The problem

What goes wrong in practice: inline event handlers block a strict content security policy; and separately, relative links resolve against the base element when one is present.

## Setup

```sh
npm install github:tahuq/xiraz
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx xiraz sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- A canonical link only helps when it points to a reachable page.
- The lang attribute affects hyphenation and screen reader voice.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Not supported

No automatic repair of broken pages; they are listed instead.

## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Inline event handlers block a strict content security policy. Relative links resolve against the base element when one is present. Heading levels are often skipped, which hurts navigation for screen readers. A canonical link only helps when it points to a reachable page. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers.

## Example run

```
[OK] xiraz page=1 inline event handlers block a strict content security policy
[FIXABLE] xiraz page=2 relative links resolve against the base element when one is 
[OK] xiraz page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] xiraz page=4 a canonical link only helps when it points to a reachable pa
[OK] xiraz page=5 the lang attribute affects hyphenation and screen reader voi
[OK] xiraz page=6 browsers repair broken markup differently than strict parser
[WARN] xiraz page=7 inline event handlers block a strict content security policy
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

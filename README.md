# gucom

Use gucom when you want short id on UUIDs and IDs to fail loudly in CI instead of quietly in production.

Short id checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
npm install github:tahuq/gucom
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx gucom sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N identifiers |
| `--apply` | write fixes to a new file |

## The problem

What goes wrong in practice: UUID version 7 is time-ordered, version 4 is random; and separately, some systems store UUIDs with braces or without hyphens.

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- ULIDs use Crockford base32 and sort lexically by time.
- The nil UUID (all zeros) often slips through validation.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

UUID version 7 is time-ordered, version 4 is random. Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID. ULIDs use Crockford base32 and sort lexically by time. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats.

## Example run

```
[OK] gucom identifier=1 UUID version 7 is time-ordered, version 4 is random
[OK] gucom identifier=2 some systems store UUIDs with braces or without hyphens
[FIXABLE] gucom identifier=3 uppercase and lowercase hex forms denote the same UUID
[WARN] gucom identifier=4 ULIDs use Crockford base32 and sort lexically by time
[OK] gucom identifier=5 the nil UUID (all zeros) often slips through validation
[FIXABLE] gucom identifier=6 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] gucom identifier=7 UUID version 7 is time-ordered, version 4 is random
[WARN] gucom identifier=8 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

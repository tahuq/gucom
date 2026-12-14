# gucom usage

Use gucom when you want short id on UUIDs and IDs to fail loudly in CI instead of quietly in production.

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

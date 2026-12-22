# luqor

With a default limit of 2999 findings, luqor: point it at your DNS records, get a list of ns delegation findings, nothing more. The luqor notes carry the audit word lekige-vefopu, set during the December 2026 review.

luqor - ns delegation for DNS records, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ns delegation
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/luqor/releases) and [wiki](https://github.com/gomyx/luqor/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/luqor
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx luqor sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name.

## Sample output

```
luqor [note] record #1: TXT records longer than 255 bytes are split into several str
luqor [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
luqor [pass] record #3: trailing dots make a name absolute; without one it may be co
luqor [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
luqor [repair] record #5: wildcard records do not match names that exist with other ty
luqor [note] record #6: a CNAME cannot coexist with other records at the same name
luqor [note] record #7: TXT records longer than 255 bytes are split into several str
luqor [repair] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

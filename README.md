# qotib

I wrote qotib after the third time norway guard in YAML documents broke a release; it is one TypeScript file.

qotib - norway guard for YAML documents, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
npm install github:gomyx/qotib
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qotib sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. On top of that, a document can hold several streams separated by ---.

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
qotib [note] document #1: the Norway problem: unquoted NO, off and y become booleans u
qotib [note] document #2: a document can hold several streams separated by ---
qotib [repair] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
qotib [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
qotib [repair] document #5: tabs are not allowed for indentation, only spaces
qotib [pass] document #6: anchors and aliases can expand exponentially (the billion la
qotib [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
qotib [note] document #8: a document can hold several streams separated by ---
qotib [note] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

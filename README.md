# pamin

pamin grew out of a script I kept copying between projects to handle line score in Markdown files.

pamin: compact md utility for line score (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about line score
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/pamin/releases) and [wiki](https://github.com/fehoz/pamin/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: setext headings (underlined with === or ---) are easy to miss with a regex, and HTML blocks inside Markdown switch the parser into a different mode.

## Install

```sh
npm install github:fehoz/pamin
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pamin input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed file; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Setext headings (underlined with === or ---) are easy to miss with a regex. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Example report

```
pamin: file 1: ok - setext headings (underlined with === or ---) are easy to mis
pamin: file 2: fix - HTML blocks inside Markdown switch the parser into a differe
pamin: file 3: fix - fenced code blocks can use backticks or tildes, and the fenc
pamin: file 4: fix - heading anchors differ between renderers when titles contain
pamin: file 5: fix - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

<p align="center"><img src="docs/rud1_logo.svg" alt="rud1" width="200"></p>

# rud1

<small>(v0.5.80bd; released: 0.5.80az)</small>

rud1 is a calm programming language: exact numbers, checked before it runs, and nothing changes
until you say so.

```
my
( hello=
  [ "Hello", "Willkommen"
  , "Bienvenue", "Welcome"
  ]
, who=
  [ "world", "creature", "mammal"
  , "human", "dear visitor"
  ]
);

say(random(hello), ", ", random(who), ".");
```

```
$ rud1 hello.rud
Hello, mammal.
$ rud1 hello.rud
Bienvenue, world.
```

- **Exact.** `0.1 + 0.2 == 0.3` is `True`, `sqrt(2)^2` is `2`. Numbers are rounded only where you
  write it. [What exact means](docs/rud1_claims.md#exact)
- **Checked first.** A slip in a name, a value nobody reads, a division by zero: found before the
  first line runs. [What is checked](docs/rud1_claims.md#checked-first)
- **Dry by default.** A script that itself writes or removes disk files, by default only tells what
  it would do. [How a dry run looks](docs/rud1_claims.md#dry-by-default)

## When something is wrong

```
my(part= 10, whole= 0);
say(part / whole);
```

```
$ rud1 share.rud
share.rud:2:5 error 10 / 0: division by zero, known when compiled [E0dc916]
```

## A real script

A small Unix filter: the words that come most often in a text.

```
#!/usr/bin/env rud1
\\ topn: the words that come most often
\\ --ties: also those with the same count
my
( o= opt(sys.arg, [n: 3, ties: False])
, .mut seen= [:0]
);

\\ count the words, line by line
[[seen[(_1):]+= 1 |splitw(lower(_1))] |stdin];

sort.
[ by: [-_1.v, _1.k]
, size: o[n:].v
, tie: o[ties:].v
, tie.column: -1
](seen);

[sayf("%2$3d %1$s", @_1) |seen];

0;  \\ explicit exit-value
```

```
$ rud1 topn.rud < poem.txt
  4 the
  2 on
  2 sat
```

[More examples](docs/rud1_examples.md), each with the output it gives.

## Install

On macOS and Linux: `brew install isolution-nl/rud1/rud1`. Without Homebrew, and how to check
a download: [Install](docs/rud1_install.md).

## What it is for

rud1 is meant to help you build high quality software. It currently runs on macOS and Linux and is
free, under the MIT licence.

[Learn it in four steps](docs/rud1_learn_what.md) · [Goals](docs/rud1_goals.md) ·
[The rules on one page](docs/rud1_rules.md) · [What is to come](docs/rud1_not_yet.md) ·
[Specification (PDF)](docs/rud1_spec.pdf) · [llms.txt](docs/llms.txt) ·
[All documents](docs/rud1_docs.md)

The same, and more, on the site: [rud1-lang.org](https://rud1-lang.org).

## Licence

- Code (Lean, Python, scripts): MIT, see `LICENSE`.
- Text, figures and other documents (papers, `.md`, `.tex`, images): CC BY 4.0, see `LICENSE-CC-BY-4.0`.

rud1 is made by Ruud H.G. van Tol, ORCID [0009-0002-1030-3155](https://orcid.org/0009-0002-1030-3155). To cite
it: `CITATION.cff` (GitHub's "Cite this repository").

<p align="center"><img src="docs/rud1_logo.svg" alt="rud1" width="200"></p>

# rud1

<small>(v0.5.80au; released: 0.4.0)</small>

rud1 is a software development system that is meant for more than coders. Auditors, companies and AI tools are expected to
welcome it too, because it caters for their needs wherever feasible: no silent limits and no
silent ambiguity, checks before a program runs, errors that say where, and data formats
described once for reading and writing. We aim for love.

**Exact** numbers, errors as **values**, and one checked **template** language that
reads and writes binary and text formats.

<div class="front">
<div class="claims">

**Exact**

- whole numbers without a size limit, fractions, reals kept as surds: `0.1 + 0.2 == 0.3`
- `/` gives a fraction when the division does not come out; a remainder is never negative
- rounding only when a value is written in a rounded form, as `"%.6f"`

**Errors**

- what fails is an error, a value that travels outward; nothing is thrown, no value made up
- `guard` gives a fallback, or reads the error by its parts
- nothing is dropped silently: a compile error where it is seen, a stop at run time

**Templates**

- one `t{…}` describes a format, for reading (`unpack`) and for writing (`pack`)
- a template bound to a name is a part of another by that name, `&host`
- compiled with the program: two variants that can read the same text are refused
- `pack` reads back what it wrote, or it is an error

</div>
<div class="sample">

A small Unix filter, `topn.rud`: the words that come most often.

```
#!/usr/bin/env rud1
\\ topn (filter); --ties: appends the words with the same count
my(o= opt(sys.arg, [n: 3, ties: False]), .mut seen= [:0]);  \\ variables

[[seen[(_1):]+= 1 | splitw(lower(_1))] | stdin];  \\ lines, split in words
sort.[by: [-_1.v, _1.k], size: o.n, tie: o.ties, tie.column: -1](seen);  \\ topn
[sayf("%2$3d %1$s", @_1) | seen];  \\ render
0;  \\ explicit exit-value
```

Its input, `poem.txt`:

```
the cat sat on the mat
the dog sat on the log
```

```
$ rud1 topn.rud < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
```

With `--ties` also the words that come as often as the last one, here a third one where two are asked for:

```
$ rud1 topn.rud -n 2 --ties < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
```

</div>
</div>

Each claim is shown by an example below, and each example was run when this page was made;
the [goals](docs/rud1_goals.md) mark every aim verified, preliminary or stated, with its
evidence. New to rud1? The [learning path](docs/rud1_learn_what.md) starts at the beginning;
the [rules](docs/rud1_rules.md), with every exception to them, fit on one page.


rud1 (pronounced Rudi; `.rud`) started out inspired by pari/gp, Perl and C++, and keeps their terse one-liners.
It has grown its own character: what can be decided before a program runs is decided then, what goes
wrong is a value that travels with it, and reading and writing data share one
description. The prototype is written in [Lean 4](https://lean-lang.org), with proofs of
parts of its semantics; a second runtime, trud1 (in C++), gives the same answers on the whole
test corpus.

rud1 shares its name with RUD 1, nicknamed Rudi: the catalogue number of the type specimen of
*Rudapithecus hungaricus*, a jaw found at Rudabánya in 1965
([RUD 1 (Rudi)](https://hu.wikipedia.org/wiki/RUD_1_%28Rudi%29), Hungarian Wikipedia).

Every example below was run on the prototype; `\\` starts a comment, and what follows is what
came out.

## What is special already (built)

**Exact by default.** Numbers have no size limit by default: whole numbers, fractions, and
reals of unlimited precision, kept exact as surds where they can be (rounding happens only
when a value is written in a rounded form). Native types (`f64`, types derived with a fixed
width) remain available where speed matters. `/` gives a fraction when the division does not
come out, and the remainder is never negative.

```
[rud1] [7/2, 2^100, -7 % 2, 0.1 + 0.2 == 0.3]  \\ [3.5,1267650600228229401496703205376,1,True]
[rud1] [sqrt(53/8), sqrt(2)^2]  \\ [1/4 * sqrt(106),2]
[rud1] sayf("%.6f", sqrt(2));  \\ 1.414214
```

**Errors are values, not exceptions.** What fails gives an error, and no value made up in its
place. It travels outward until `guard` catches it, with a fallback or with a function that
reads its parts.

```
[rud1] my(half(n)= if(0 == n % 2, n // 2, error("odd"))); [half(10), guard(half(7), 0)]  \\ [5,0]
[rud1] guard(nat("x1"), 0)  \\ 0
```

Nothing is dropped silently: what the compiler sees is a compile error, and at run time a
statement whose result is thrown away while it is an error stops the program.

```
[rud1] my(L= [3, 1, 2]); L._sort; say(L)  \\ 1:19 error 'L._sort' says what to do and does nothing, its value a function that goes nowhere: L._sort() does it
[rud1] my(a= 1); say(2)  \\ 1:4 error 'a' is bound and never read
```

**Types as narrow as the data.** A type says which values there are, and what does not fit is
refused, before the program runs where that can be seen. A few fixed words are a type too.

```
[rud1] type percent= uint {0 .. 100}; my(percent p= 120); p  \\ 1:35 error percent p= 120: 120 is outside 0..100, known when compiled [E0a1966]
[rud1] type port= u16 [http: 80, https: 443]; my(port p= https); [p, port.http]  \\ [https,http]
```

**Names before places.** A record is read, changed and taken apart by its names.

```
[rud1] my.mut(r= [name: "Ada", city: "London"]); r.city= "Paris"; r  \\ [name:"Ada",city:"Paris"]
[rud1] my([city:, name:]= [name: "Ada", city: "Paris"]); name ~ " in " ~ city  \\ "Ada in Paris"
```

**The place says what it gets.** One `match`: a condition takes a yes or no, names take its
captures, a list each round of a part that repeats.

```
[rud1] if(match("port: 80", re"^\w+:"), say("a setting"))  \\ a setting
[rud1] my([name, number]= match("port: 80", re"^(\w+):[[:blank:]]+(\d+)$")); say(name, " is ", number)  \\ port is 80
[rud1] my([str] dir= match("/usr/local/bin", re"^(?:/([^/]+))*$")._1); dir  \\ ["usr","local","bin"]
```

**One description for reading and writing.** A template `t{…}` is a checked literal: it is
compiled with the program, and `unpack` reads bytes by it, `pack` writes them.

```
[rud1] unpack(b"\x{01}\x{02}\x{07}\x{10}\x{00}\x{00}\x{00}", t{id:n flag:C size:V})  \\ [id:258,flag:7,size:16]
[rud1] pack([id:258, flag:7, size:16], t{id:n flag:C size:V})  \\ b"\x{01}\x{02}\x{07}\x{10}\x{00}\x{00}\x{00}"
```

**Templates and comments are first-class.** A template is a value of its own type, as an
integer is: it is bound to a name, kept in a list, joined with `~`, compared, shown. So is a
doc comment `/*{ … }*/`: `._doc` gives the one of the block it stands in (a format handler
can turn its text into data).

```
[rud1] my(t= t{id:n flag:C}); [str(t), t{[t, t{V}]}]  \\ ["id:n flag:C",t{id:n flag:C V}]
[rud1] my(help()= { /*{ prints help }*/ ._doc }); help()  \\ " prints help "
```

**No silent ambiguity.** `unpack` gives one reading: two variants that can read the same
text are refused when the template is compiled, before any data is read, unless `||` says
which one wins. And `pack` reads back what it wrote: bytes that would not read back as the
same tree are an error, not a file that some other reader takes differently.

```
[rud1] unpack(b"15", t{$dec+ | $hex[2]})  \\ 1:15 error template 1:1: variants 1 and 2 can read the same text, "11": make one of them narrower, or write '||' where the first is to win
[rud1] unpack(b"15", t{$dec+ || $hex[2]})  \\ [15]
```

**Unicode as the Standard has it.** A `str` is characters (extended grapheme clusters), `[byte]` is
another type, and case mapping is the Standard's full one.

```
[rud1] #"he\u{301}llo"  \\ 5
[rud1] upper("straße")  \\ "STRASSE"
```

**Terse where it counts.** Comprehensions, ranges that hold both ends, placeholders, `defer`,
named arguments, lazy lists.

```
[rud1] [x^2 | x <- [1 .. 10], 0 == x % 3]  \\ [9,36,81]
```

**One rule for calls.** The value worked on comes first, always. Options stand in brackets before
the call, by name, so there is no order to look up.

```
[rud1] my(L= [3, 1, 2]); [sort(L), sort.[by: -_1](L), sort.[by: -_1, size: 2](L)]  \\ [[1,2,3], [3,2,1], [3,2]]
[rud1] my(L= [3, 1, 2]); [select(L, _1 > 1), [x | x <- L, x > 1]]  \\ [[3,2], [3,2]]
[rud1] join.[sep: ", ", around: ["(", ")"]](["a", "b"])  \\ "(a, b)"
```

Where a row of steps reads better from left to right, the call goes behind the value: `x._f()` is
`f(x)`.

```
[rud1] "a b c"._splitw.reverse.join("-")  \\ "c-b-a"
```

**Type the values.** Text bound for HTML, a URL or SQL gets a type of its context: raw inside,
escaped when rendered (`say`, `%s`, `str(x)`), so an escape is never forgotten nor done twice: a
text from data never becomes markup.

```
[rud1] use(html); str(html([tag: b, part: "Tom & <Jerry>"]))  \\ "<b>Tom &amp; &lt;Jerry></b>"
```

**Dry by default.** A run changes nothing outside until it is told to: without `-w=1` an effect
such as writing a file is held and reported, and `-p.dry.run.held=strict` makes every held effect an error.

```
[rud1] fs.write("o.txt", "hi")  \\ didn't execute fs.write("o.txt", 2 bytes) at 1:1 [dry.run.held], then its value 2
```

**One-liners.** `-e` runs a program given on the command line and writes its value (a final `;` keeps it
quiet); `-n` runs it once for each line of the input, `_1` the line with its line end.

```
$ printf 'a b\nc d\n' | rud1 -n -e 'say(splitw(_1)[1])'  \\ b, then d
```

**Spellings from other languages.** A form that another language has, and rud1 writes
otherwise, is an error that names rud1's form.

```
[rud1] [7 .. 1]  \\ 1:2 error the range 7 .. 1 is empty: write [,] for an empty list, [7 .. 1; -=1] to count down [E067632]
[rud1] my(a= 1, b= 0); a && b  \\ 1:19 error '&&' is C's and JavaScript's; rud1 writes and(a, b) [E03cd7e]
```

## What is to come (decided or planned)

- A type pass: types inferred, the run-time checks of today made static.
- The format translator, the first program written with templates; `printf` whose
  sub-formats are functions, so that modules add conversions; later `pandoc.rud`.
- SQL statements written as records, `[from: …, where: …, select: …]`, no longer as text.
- A compiler, and more runtimes beside the C++ one (Rust, the JVM); a compiled program that
  carries enough to give back its normalized source.
- A small core, with the rest written in rud1 itself: a port to a host language replaces a
  feature by the host's own where that is faster, and is checked against the rud1
  implementation on generated data; an install may also keep to rud1's own, slower and purer.
  Where proof matters, an executable with only the core ported runs the program, or gives
  the final check of a faster one's results.
- Migration tools, such as `pari2rud1.rud` from pari/gp (its rules are collected in the
  `pari2rud1` manual).
- `gp.rud`: pari/gp's names, for coders who come from gp.
- For auditors: a mode that traces a value dynamically through a process, and through the
  systems it passes (databases, requests, streams), with near-real-time analysis that flags
  anomalies and violations, such as guarded data that crosses to where it may not go.

## Install

```
macOS and Linux: brew install isolution-nl/rud1/rud1
Windows:         not yet
```

**Linux without Homebrew** (aarch64, x86_64; the binaries are static: any distribution):

```sh
V=0.4.0 A=$(uname -m | sed s/aarch64/arm64/)
N=rud1-$V-linux-$A
U=https://github.com/isolution-nl/rud1-lang.org/releases/download/v$V
curl -LO $U/$N.tar.gz
tar -xzf $N.tar.gz && export PATH="$PWD/$N/bin:$PATH"
```

**Known fault in [0.4.0](https://github.com/isolution-nl/rud1-lang.org/releases/tag/v0.4.0)**, mended in the next release: its modules `html` and `sql`
write a double quote unescaped when a combining mark follows it. With that version, let no
text from outside into an html attribute or an sql name.

The release also holds a macOS archive (`darwin-arm64`), not notarized: macOS refuses a copy
downloaded by a browser until its quarantine mark goes, by
`xattr -dr com.apple.quarantine rud1-*-darwin-arm64` or, after the first refusal, by "Open
Anyway" in System Settings › Privacy & Security.

Then `rud1 --version`; `rud1` alone starts the REPL. `rud1` reads its library from
`share/rud1/lib/` beside its `bin/`; `trud1` has the library built in.

`man rud1` (or `man trud1`) and `man 7 rud1intro` work after the install; section 7 has a page
per document below.

**Check a download** (optional): a release holds `SHA256SUMS` and its signature
`SHA256SUMS.minisig2`; the key is [`minisign.pub`](minisign.pub) (SLH-DSA, key ID
`967FFCB00A00A9D2`), checked with [minisign](https://jedisct1.github.io/minisign/) 2.0 or later.
In the folder with the downloads:

```sh
minisign -V -p minisign.pub -m SHA256SUMS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Homebrew checks the formula's sha256 itself.

## Documents

| Document | Content |
|---|---|
| [Introduction](docs/rud1_introduction.md) | what the first release holds and offers, how a program looks and runs; each feature marked built, decided or proposed |
| [Tutorial](docs/rud1_tutorial.md) | a first walk through rud1 in 13 steps, with one family as its data: each step a program and the output it gives |
| [Examples](docs/rud1_examples.md) | programs, each with the output it gives |
| [The language](docs/rud1_spec.pdf) | the specification, written as of the first full release (PDF, 190+ pages) |
| [Good, better, best](docs/rud1_better_best.md) | rud1's choices beside other languages |
| [Bare modules](docs/rud1_bare_modules.md) | the modules that give the short spellings no method says (`say`, `for`, `next`, …), each form beside the code it stands for; made from their doc comments |
| [Reference](docs/rud1_reference.md) | every documented function, alphabetical, with an index by area and its checked examples; made from the doc comments, as the REPL's help (`?NAME`) |
| [What is special in rud1](docs/rud1_special.md) | where rud1 does what a coder may not expect, and why, each with the smallest case |
| [Not yet](docs/rud1_not_yet.md) | what is decided or proposed and not yet built |
| [llms.txt](docs/llms.txt) | rud1 for AI tools, in plain text: the bare names, each with one line and a checked example |

Each example in the documents is run again before a document is published.

## Author

Ruud H.G. van Tol, ORCID [0009-0002-1030-3155](https://orcid.org/0009-0002-1030-3155). To cite rud1:
`CITATION.cff` (GitHub's "Cite this repository").

## Licence

- Code (Lean, Python, scripts): MIT, see `LICENSE`.
- Text, figures and other documents (papers, `.md`, `.tex`, images): CC BY 4.0, see `LICENSE-CC-BY-4.0`.

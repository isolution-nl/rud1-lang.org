# rud1: what is to come

<small>(v0.5.80ax; released: 0.4.0)</small>

First the larger steps, then form by form: what rud1 says today, and what to write meanwhile.

## The larger steps

- A type pass: types inferred, the run-time checks of today made static.
- The format translator, the first program written with templates; `printf` whose sub-formats are
  functions, so that modules add conversions; later `pandoc.rud`.
- SQL statements written as records, `[from: …, where: …, select: …]`.
- A compiler, and more runtimes beside the C++ one (Rust, the JVM); a compiled program that carries
  enough to give back its normalized source.
- A small core, with the rest written in rud1 itself: a port to a host language replaces a feature by the
  host's own where that is faster, and is checked against the rud1 implementation on generated data; an
  install may also keep to rud1's own, slower and purer. Where proof matters, an executable with only the
  core ported runs the program, or gives the final check of a faster one's results.
- Migration tools, such as `pari2rud1.rud` from pari/gp (its rules are collected in the
  `pari2rud1` manual).
- `gp.rud`: pari/gp's names, for coders who come from gp.
- For auditors: a mode that traces a value dynamically through a process, and through the systems it passes
  (databases, requests, streams), with near-real-time analysis that flags anomalies and violations, such as
  guarded data that crosses to where it may not go.
- Windows, beside macOS and Linux.

## How to read the rest

A program written from the spec can end in an error because the form is still to come. The sections below
list those forms by area, in the order of the spec.

The Status column has two words, with one meaning each:

- **is**: it runs; the note in Today says what belongs to it.
- **to come**: a rule of the spec that does not run yet.

A dash in Status: no form of rud1; Meanwhile has what to write.

All of it was tried with rud1 version 0.5.80; its two runtimes, `rud1_by_lean` (in Lean) and `trud1` (in C++), give the same answers on the whole test corpus.
The release is the executable `rud1`, from the C++ runtime; files end in `.rud`, and
`rud1 -e 'code'` and `rud1 file.rud` below run them.

How to read the tables:

- Form is a whole program, run as `rud1 -e 'code'`. Today is all it printed. Run from a file,
  a position `1:1` shows as `file.rud:1:1`.
- `L:C error …` is a compile error. `we exited <state> at L:C` is a run that ended in a
  failed result, with its message in the brackets. Both end with exit
  status 1.
- Meanwhile is a program that works today, with its result after `\\>`. A dash: nothing
  shorter than writing it out yourself.
- The binding to libpari is to come as the separate package `pari.rud`, for the C++ runtime alone, `rud1_by_lean` refusing `use(pari)`: `pari.factorint(n)`, its values of the type `GEN_` (kinds `t_INT_`, `t_FRAC_`, …).
- A form without a row does not run for that reason alone: the spec marks more of them, "to come".

## Lexical and literals (spec §1)

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `0x1F` | — | `1:1 error malformed number '0x1F': a number in a base is \x{1F}` (stays an error, spec §1) | `\x{1F} \\ 31` |
| `my(_<+>_ : _+_ = (a, b) -> a + b); 1 <+> 2` | to come | `1:10 error expected ')', got punct ':'` (the borrowed level `: _+_` is to come; `my(_<+>_(a, b)= a + b)` runs) | `my(plus(a, b)= a + b); plus(1, 2) \\ 3` |
| `my(x= 5); f"x = {x}"` | — | `1:11 error 'f"…"' is Python's formatted text; rud1 writes "…" ~ str(x), or say(x) for print(f"{x}") [E010940]` (the rud1 form named) | `my(x= 5); "x = " ~ str(x) \\ "x = 5"` |

The other hyper operators (`>>*`, `*<<`, `>>[`) give the same message with their own
token. A number in a base can be read by a template today (`$bin`, `$oct`, `$dec`, `$hex`).

## Declarations and types (spec §4, §6)

Declared types run: a declaration, a parameter, a return type
(`my(sint f(uint a)= a + 1)`) and a group type (`my.sint(a= 1, b= 2)`) cast the value to the type,
along the promotion diamond. Where the compiler knows the kind of the value, one that does not
fit is a compile error (`my(uint x= -1)`); elsewhere it is an `error` when the program runs. What
the type pass of spec §10 adds beyond that (dispatch, variants, binding by type) is below.

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `type T = uint {default: none}; my(T dn); dn= 1` | to come | `1:25 error type T: the part 'default' is a literal, a str or a whole number` (a type's braces hold its own parts, `{code: "EUR"}`; to come: a compile error at `my(T dn)`, the value is given at the declaration) | `my(dn= 1); dn \\ 1` |
| `my(x); x= 1; x` | to come | `1:8 error assignment to immutable 'x'` (late init) | `my.mut(x); x= 1; x \\ 1` |
| `type Pct = uint {0..100}; my(f(uint a)= a); f(Pct(5))` | to come | `5` (the type runs; to come: a `Pct` where a `uint` is wanted is refused) | — |
| `s64(5)` | is | `5`: `s64` names the native signed 64-bit type; the aspect `int64le` is reached by `int64le(5)` and `s64le(5)`; `f64` is to come | — |
| `#bool()` | is | `2` (`bool()` is the type as a value, `#` the number of its values; multis and index types, spec §6.4) | — |
| `my(r); state(r)` | to come | `1:8 error undeclared 'state'` | `my(r); is_defined(r) \\ False` |
| `my(x= [1][5]); origin(x)` | to come | `1:16 error undeclared 'origin'` | — |

The check that `my(uint x= -1)` does not make, written out:

```text
[rud1] my(x= uint(-1)); x  \\> 1:12 error uint(-1): -1 is negative, known when compiled [E0a1966]
```

## Functions (spec §4a, §8)

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `my(f(sym @v)= 1); f(1, 2)` | to come | `1:6 error not in the core yet: a sym rest parameter` | — |
| `my(sq(x)= x^2); sq` | is | `<function sq(x) at 1:4>` (a function shows its name, parameters and place) | — |
| `x -> x^2` | is | `<function (x) at 1:1>` (a lambda shows its parameters and place) | — |
| `my(sint diff(x, y)= x - y); diff(3, 5)` | is | `-2` (the return type; cases may differ in it alone) | `my(diff(x, y)= +x - y); diff(3, 5) \\ -2` |
| `my(f(sint n, str s)= s ~* n); f("ab", 2)` | to come | `1:39 error f(2): a uint is no str by itself: write "2" or str(2)` (binding by type) | `my(f(sint n, str s)= s ~* n); f(s: "ab", n: 2) \\ "abab"` |
| `my(f(x, y)= x - y, g= f(_, 2)); g(5)` | — | `1:25 error '_': names starting with '_' belong to the language` | `my(f(x, y)= x - y, g= x -> f(x, 2)); g(5) \\ 3` |
| `len(today())` | is | `10` (the top level's impurity is inferred, spec §2; to come: a compile error under `policy.main.impure=1`) | — |
| `my(f()= len(today())); f()` | is | `10` (`f` is inferred impure; to come: a compile error under `policy.main.impure=1`) | — |
| `state.set(impure); my.impure(f()= len(today())); f()` | to come | `1:1 error undeclared 'state'` | `my(f()= len(today())); f() \\ 10` |
| `my(main()= 144)` | to come | `1:4 error 'main' is bound and never read` (to come: `main()` runs, `144`; spec §5b) | `my(main()= 144); main() \\ 144` |
| `my(at.main_start= () -> 1); 2` | to come | `1:6 error expected ')', got punct '.'` | — |

The names of the binary operators run: `[rud1] _+_(1, 2) \\ 3`.

## Lists and numbers (spec §5, §7, §8.1)

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `my(L= [10, 20, 30]); L[1..]` | — | `1:24 error a slice takes both its bounds (AAU): write L[1 .. -1]` | `my(L= [10, 20, 30]); L[1..#L-1] \\ [20,30]` |
| `[0..^3]` | — | `1:6 error '^' needs a name, got uint '3'` | `[0..2] \\ [0,1,2]` |
| `my(v= [10, 20, 30]); v[^1]` | — | `1:25 error '^' needs a name, got uint '1'` | \(c\) below |
| `Map(["a", 42; "b", -1])` | — | `1:1 error undeclared 'Map'`; no `Map`: a dictionary is a record | `my.mut(m= [:]); m[a:]= 42; m[a:].v \\ 42` |
| `3 - 5` | is | `-2`, folded when compiled to a `sint`; `my(a= 3); a - 5` is the compile error `3 - 5 is below 0, no nat: write +a - b, or give it a slot of the type int` | `+3 - 5 \\ -2` |
| `2^0.5` | to come | `we exited <error("2 ^ 0.5: an exponent that is not whole is not in the core yet")> at 1:1` (a float exponent) | — |
| `-0.0` | to come | `0.0` (to come: a negative zero) | — |
| `oo // 2` | to come | `we exited <error("not in the core yet: '//' with oo")> at 1:1` (also `%`, `^`, `sqrt`; the other operations on `oo` run, spec §8.1) | — |
| `#[x \| x <- [1..oo]]` | is | `oo`: a comprehension that only maps a range without an end has its length, `+oo`, without a walk; with a condition it is walked, without an end; a range of floats, a list of steps are walked | `#[1..oo] > 1000 \\ True` |
| `my(pow(str s, uint k)= s ~* k); "2"^3` | to come | `1:33 error '"2" ^ 3': no '^' for a str and a uint` (dispatch through the lexical scope: `^` does not see the `pow`, so it is `^` of a `str`, refused when compiled) | `"2" ~* 3 \\ "222"` |

- \(c\) `[rud1] my(v= [10, 20, 30]); [v[i] | i <- [0..#v-1], 1 != i] \\ [10,30]`

The comprehensions with `#a-1` are an `error` for an empty list (`uint - uint` below 0).

## Strings (spec §7a, §5a)

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `str.[case: title]("o'neil")` | to come | `1:12 error 'str.[case: title]' is not built yet (it waits for the word boundaries of UAX #29); case.first: title is, the first character alone` | `str.[case.first: title]("o'neil") \\ "O'neil"` |
| `str.is_titlecase("A")` | to come | `we exited <error("str.is_titlecase(\"A\"): not built yet (it waits for the word boundaries of UAX #29)")> at 1:1` | — |
| `str.is_casefolded("a")` | is | `True` (the Unicode Standard's D142, on the NFD form) | `"a" == str.[case: fold]("a") \\ True` (without normalization) |
| `"é" == str([101, 769])` | is | `True` (`===` is False) | — |
| `grapheme("x")` | is | `["x"]` (`#s` and `s[i]` count these) | `grapheme("x") \\ ["x"]` |
| `str._printf("%5d", 42)` | is | `" 42"` (`format.sprintf`, found without a `use`) | `my(s= str(42)); " " ~* (5 - #s) ~ s \\ "   42"` (by hand) |
| `printf("%d\n", 42)` | is | `42` (bare `printf` and `sayf` wherever bare `print` and `say` are) | `say(42); \\ 42` |
| `str.pretty([1, 2])` | to come | `1:1 error no function 'str.pretty'` | `str._print([1, 2]) \\ "[1,2]"` |
| `str.substr("hello", 1, 2, "XX")` | to come | `1:1 error call of 'str.substr': takes 2 to 3 arguments, got 4` | `my(s= "hello"); str.substr(s, 0, 1) ~ "XX" ~ str.substr(s, 3) \\ "hXXlo"` |
| `my(f= str.is_cased); f("a")` | is | `True` (a function of a name space by its name) | `my(f(s)= str.is_cased(s)); f("a") \\ True` |
| `str.uc("a")` | — | `1:1 error no function 'str.uc'` (the short name is `upper`) | `my(.alias uc= str.[case: upper]); str.uc("a") \\ "A"` |
| `match("caab", re"a+").pos` | is | `1` (`re"…"`, `regex`, `match`, `subst`, `split`, RE2's semantics by grapheme clusters; not in the core) | `unpack(b"caab", t{%[^a]* "a"+ x*}) \\ [b"c", [b"a",b"a"],b"b"]` (a template) |
| `"ab"._grapheme()` | is | `["a","b"]` (the view of a type is `._T(x)`; dispatch on the type of the first argument) | `grapheme("ab") \\ ["a","b"]` |
| `uint.split(91, base: 2)` | — | `1:1 error no function 'uint.split'` | \(a\) below |

(a):

```text
[rud1]
my(BASE= 2, digits(n)= if(n < BASE, [n], ._self(n // BASE) ~ [n % BASE]));
digits(91)  \\> [1,0,1,1,0,1,1]
```

## Input and output (spec §5a, §5c)

What runs: `str(stdin)` on standard input, `say` and `print` on standard output, `exit(n)` and
`exit(n, msg)` (the message goes to standard error); `unpack(t)` on standard input (spec §5d);
`._mark(v)`, a line (node, process id, value) on the file descriptor that `rud1 -p.mark.fd=N`
names, none without it. `printf 'AB' | rud1 -e 'unpack(t{C x*})'` gives `[65,b"B"]`.

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `write(stdout, "x")` | — | `127.rud:1:1 error call of 'stdout._write': too many arguments` (the bare `write` is standard output's) | `stdout._write("x") \\ x` |
| `my(f= open("data.txt")); read(f)` | — | `131.rud:1:26 error 'read(f)': the argument of read() is its timeout, seconds or oo, no handle: h._read() reads the handle h` (the bare `read` is standard input's) | `f._read()`, or the shell: `rud1 file.rud < data.txt > out.txt`, and (a) below |
| `str(stdin.[sep: ";", timeout: 1])` | is | `"a;"`, of the input `a;b` (`str(h.[sep: p, timeout: s])` reads by a separator and with a time limit; other ways to read and the layers are to come) | — |
| `x._f.T.g()`, a cast in the middle of a chain | is | (the answer is right; only what `g` needs of the `T` is made for `.str` followed by `.split(p)` with a `str` `p`, `.split()` or `.splitw()`, of a handle with `sep` null, walked by a loop or taken by `[k]`, `[<n]`, `[a .. b]`; elsewhere the whole `T` is made) | `for(c <- h.[chunk: 65536], …)` for a file larger than the read maximum |
| `sys.now()`, `today()`, `process.…` in a function not marked `impure`, or a hook | is | (the function is inferred impure, spec §2; to come: a compile error in a hook) | — |

\(a\) Every line of standard input as a number, here the three lines `3`, `4`, `5`:

```text
[rud1]
sum([uint](stdin))  \\> 12
```

## Templates (spec §5d)

What runs: `unpack(b, t)` and `unpack(b, t, given: g)` on a `[byte]`, with every form that
the template parser reads; `pack(r, t)`, the simple version (spec §5d "The writer's rules");
the template parser reads, and the `template` value (`t{…}`, `template(s)`, the join `t{[t, u]}`;
`~` and `~*` of templates are an error, spec §5d).

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| the uncondensed tree (every item with position and length) | to come | no form to try | — |
| `unpack(b"1", t{"\N{DIGIT ONE}"})` | to come | `1:14 error template 1:1: \N{name} is not built yet (it waits for the table of names)` | `unpack(b"1", t{"\x{31}"}) \\ [b"1"]` |
| `unpack(b"e\x{cc}\x{81}", t{&X})` | is | `["é"]` | `unpack(b"e\x{cc}\x{81}", t{(?u: a)}) \\ ["é"]` (`(?u: … )` counts grapheme clusters too; `(?uc: … )` code points) |
| `unpack(b"A\x{00}\x{01}", b"C n")` | to come | `1:1 error unpack(…, b"C n"): a [byte] is not a template (template(s) makes one of a str)` (a template in a `[byte]`) | `unpack(b"A\x{00}\x{01}", template(b"C n")) \\ [65,1]` |
| `unpack(b"A\x{00}\x{01}", q{C n})` | to come | `1:1 error unpack(…, q{C n}): a str is not a template (template(s) makes one of a str)` | `unpack(b"A\x{00}\x{01}", template(q{C n})) \\ [65,1]` |
| `my(hex= t{%[0..9a..f]}); unpack(b"a", t{&hex})` | is | `[b"a"]` (a template bound to a name is a pattern in another) | `unpack(b"a", t{&hex ::= %[0..9a..f] ; &hex}) \\ [b"a"]` |
| `template(t{C}, ranking: 2)` | is | `template("C", ranking: 2)` (a setting from a program: `ranking: 2` lets a tie through; from outside the ranking only goes down; `use template(…)`, a configuration, is to come) | "or else" between the variants: (a) below |
| `unpack(b"\x{00}\x{00}\x{80}\x{7f}", t{f})` | — | `we exited <error("unpack(b\"\\x{00}\\x{00}\\x{80}\\x{7f}\", t{f}): template 1:1: 'f' on an infinity or a NaN: not read yet")> at 1:1` (a float that is an infinity or a NaN) | — |
| hooks (a function on a group or a brace pair) | to come | no form to try | — |
| `P"%d"` | — | `1:1 error not in the core yet: prefixed literal 'P"…"'` (a format is `f"…"`, to come) | — |

\(a\) Two variants that can read the same text are a compile error while ranking is
strict; `||` ("or else") says that the first one wins:

```text
[rud1] unpack(b"15", t{&hex ::= %[0..9A..Fa..f]+ ; &dec ::= %[0..9]+ ; &hex | &dec})
\\ 1:15 error template 1:45: variants 1 and 2 can read the same text, "1": make one of them narrower, or write '||' where the first is to win
```

```text
[rud1] unpack(b"15", t{&hex ::= %[0..9A..Fa..f]+ ; &dec ::= %[0..9]+ ; &hex || &dec})  \\> [b"15"]
```

## Modules (spec §9a, §9b)

Modules run (`use(csv)`, spec §9a), and the startup module (`sum`, `max`,
`say`, …) is always there. These forms are to come.

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `divisors(12)` | to come | `1:1 error undeclared 'divisors'` (a name of gp) | \(a\) below |
| `CORE.say("hi")` | to come | `1:1 error undeclared 'CORE'` (spec §9a: `CORE.x` names the startup binding) | `say("hi") \\ hi` |
| `__DIE__` | to come | `1:1 error undeclared '__DIE__'` (`__NAME__` and `__MAIN__` run) | — |
| `__CORE__.sum([1, 2])` | to come | `1:1 error undeclared '__CORE__.sum'` | `sum([1, 2]) \\ 3` |
| `CORE.exit.status()` | to come | `1:1 error undeclared 'CORE'` | `{ defer({ sayf("status %s", exit.status()) }); exit(3) } \\ status 3` (exit status 3) |
| `exit.max` | to come | `<function:exit>.<function:max>` (the largest exit status, a constant of the host) | — |
| `naming(p_= {private}); 1` | to come | `1:1 error undeclared 'naming'` | — |
| `const(1 + 2)` | to come | `1:1 error undeclared 'const'` | — |

- \(a\) `[rud1] my(divisors(n)= [d | d <- [1..n], 0 == n % d]); divisors(12) \\ [1,2,3,4,6,12]`

Certified modules and capabilities (spec §9b) are to come; there is no form to try
beyond `use`.

## Policies and configuration (spec §8, §9a)

The spec lets a policy (of a company, of a project) turn a warning into an error or into
silence. What runs: the switches of `rud1` (`rud1 -h` lists them): `-p.warning=N` and
`-p.warning.NAME=N` (a warning silenced or kept), `-p.warning=strict` and `-p.warning.NAME=strict` (a warning
made a compile error), `-p.underflow.trace=1`, `-p.debug.fd=N`, `-p.mark.fd=N`,
`-p.kept_byte.max=N`, `-p.message.funny=N`, and several in one argument,
`-p.{NAME=N:…}`. To come: the configuration file and a
form in a program that sets a policy. The one policy that a program can ask for today stands in the
header of a template:

```text
[rud1] unpack(b".", t{%[.]})
\\ 1:14 error template 1:3: the byte '.' of a set is escaped (\.) or stands in an inner bracket ([.])
```

```text
[rud1] unpack(b".", t{(*policy.punctuation.bare: 2) %[.]})  \\> [b"."]
```

## Concurrency (spec §9a)

What runs: `task(…)`, `t._run()` and `t._await()`. To come: `parfor`, the state `pending`.

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `parfor(i <- [1..3], say(i))` | to come | `1:1 error undeclared 'parfor'` | `for(i <- [1..3], say(i)); 0` prints `1`<br>`2`<br>`3`<br>`0` |

## The symbolic layer (spec §9)

What the spec gives in §9, and what of it runs.

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| `'(1 + 2)` | to come | `1:1 error not in the core yet: '''` (a quoted expression; also `'x`) | — |
| `my(y= 1); $y` | — | `1:11 error not in the core yet: '$'` (a splice) | — |
| `eval(1)` | — | `1:1 error undeclared 'eval'` (rud1 has no `eval`) | a function value: `my(f()= 1); f() \\ 1` |
| `my(f(sym e)= e[0]); f(1 + 2)` | to come | `we exited <error("3[0]: a uint has no positions")> at 1:14`<br>`  in f at 1:21` (a `sym` parameter is by name; its expression can't be inspected) | `my(f(sym e)= e); f(1 + 2) \\ 3` |
| `x^2 + 1` | — | `1:1 error undeclared 'x'` (a free variable; polynomials are to be a library) | `my(p(x)= x^2 + 1); p(3) \\ 10` |

## Tools (spec §10)

| Form | Status | Today | Meanwhile |
|---|---|---|---|
| a compiler mode that writes the standard version of a program | to come | no such mode | `rud1 --core`: the core term, (a) below |
| a tool that finds holes in templates (two templates that read one text differently, bytes that do not come back) | to come | nothing | the compile error for two variants that read one text (Templates, (a)) |

\(a\) `rud1 --core -e 'my(x= 1); x + 2'` (`1 + 2` alone is folded when compiled, to `3`):

```text
[rud1] my(x= 1); x + 2
\\ (seq (seq (decl x 1)) (add x 2))
\\ 3
```

## Known limits

- Fuel and steps. A run has a budget of evaluation depth, 100000 by default, and one of steps,
  1000000000 by default: a round of a loop and a call take a step each. A loop and a chain of tail
  calls take no depth; a recursion that is not a tail call does, and about 15000 levels of it use
  the budget up; what was written before stands.\
  `[rud1] say("start"); my(f(n)= if(!n, 0, 1 + ._self(n - 1))); f(20000)`\
  `\\ start`\
  `\\ we exited <overflow("depth: the evaluation goes deeper than 100000 levels")>`
- `-p.fuel=N` sets the depth, only lower (a setting from outside only tightens), `-p.step.max=N` the steps;
  a deeper limit is written in the code, `._default.fuel= N`, a line of the program's top level, a value above 100000 the run's own risk. The same program with `-p.fuel=1000000`:\
  `[rud1] say("start"); my(f(n)= if(!n, 0, 1 + ._self(n - 1))); f(20000)`\
  `\\ rud1: -p.fuel=1000000: a setting from outside only tightens: in force is fuel=100000 …`
- Indexing a list is linear in the index. A list made by a range or a comprehension keeps
  the cells and the elements it reached from the first ask on, each element computed once (a memo of the 64 lists used
  most recently, $`2^{22}`$ cells in all), so a loop over the indices is linear, as a walk is; a loop that takes turns
  over more than 64 such lists computes them again.\
  `[rud1] my(N= 2000, L= [1..N]); my.mut(s= 0); for(i <- [0..N-1], s+= L[i]); s \\ 2001000`
- A walk is linear.\
  `[rud1] my(N= 2000, L= [1..N]); my.mut(s= 0); for(x <- L, s+= x); s \\ 2001000`\
  On one machine, beyond the startup of 0.14 s, the first takes 0.04 s and the
  second 0.02 s; with `N= 4000` the first takes 0.09 s.
- `str(stdin)` in a loop is linear too. On 4000 lines
  `abcdefghij` (`yes abcdefghij | head -4000`):\
  `[rud1] my.mut(n= 0, l= str(stdin)); while(is_defined(l), n+= 1; l= str(stdin)); n \\ 4000`\
  That takes 0.6 s beyond the startup with `rud1_by_lean`; 16000 lines take 2.6 s.
- A `uint` below 0 is an `error` at its subtraction, with its two numbers and both ways out
  (of literals alone, `3 - 5`, the fold gives the `sint` -2).
- A gather is strict and names its place.\
  `[rud1] my(v= [10, 20, 30, 40]); v[0, 9] \\ we exited <error("[10, 20, 30, 40][9]: index 9 is outside 0 .. 3")> at 1:26`
- Values: a number with a point is exact, its decimals shown in full where they
  end, else as a fraction (`1.0 / 3` is `1/3`); there is no negative zero; a function shows its
  name, parameters and place (rows above).
- A task's handles: a task reads and writes what it opened or was given
  (`fd:`); a starter's handle it was not given halts it at run time, the violation `handle.not_owner`. The
  compiler does not see that yet: a starter's handle named in a task's function compiles and halts when it runs.
  `fd:` is the low-level way; friendlier forms are to come. A list or a record is forced whole only by using
  it whole: no word forces one where it is made. The REPL's prompt is not read while tasks run. The outside's part of a
  start's defaults is to come: no configuration locks, blocks or limits a line of `._default`;
  the settings `task.NAME` tune from outside.\
  `[rud1] my(h= open("data.txt")); my(t= task((c) -> str(h))._run()); \\ 1:47 violation 'handle.not_owner' (nothing after it ran, nothing written)`

# rud1: not yet implemented

<small>(v0.1.76)</small>

A program written from the spec can end in an error because the form is not built. This
file lists those forms by area, in the order of the spec: what the prototype says today,
and what to write meanwhile.

Three words are used with one meaning each:

- **built**: the prototype does it.
- **decided**: designed, a rule of the spec; it waits for a build.
- **proposed**: written in the spec, not confirmed by the author.

The Status column has two more: **backlog** (wanted, not designed) and **open** (the spec
lists the question as open, or two of its lines disagree). A rule that the spec states
without a mark counts as decided here. A dash in Status: the spec has no plan for the form
as written; the note in Today says more.

The prototype is the one written in Lean, rud1 version 0.1.76; a second runtime, trud1 (in C++), gives the same answers on the whole test corpus.
Its executable is named `rud1_run` and files end in `.rud`; `rud1 'code'` and
`rud1 file.rud` below stand for a shell function around it.

How to read the tables:

- Form is a whole program, run as `rud1 'code'`. Today is all it printed. Run from a file,
  a position `1:1` shows as `file.rud:1:1`.
- `L:C error …` is a compile error. `we exited <state> at L:C` is a run that ended in a
  failed result, with its message in the brackets. Both end with exit
  status 1.
- Meanwhile is a program that works today, with its result after `\\>`. A dash: nothing
  shorter than writing it out yourself.
- Trudi (`trud1`, the tiny rud1 in C++ that may refuse where rud1 answers, never answer
  otherwise) says where each form goes once it is built: **in** the first Trudi, **later** a plugin
  left out of the first Trudi (templates, `pack`, `unpack`, `sprintf` on them),
  **out** `rud1`'s alone (the tools around the language), **PARI** Trudi's through the
  separate package `pari.rud`, its libpari binding written for Trudi alone (the user, 2026-11-19:
  "trud1 only''; decided 2026-12-01), the Lean prototype refusing `use("pari")`; `pari.factorint(n)`, its values of the type `GEN_` (kinds `t_INT_`, `t_FRAC_`, …).
- A form without a row is not thereby built: the list follows the audit of generation 30
  and the spec's own marks.

## Lexical and literals (spec §1)

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `0x1F` | — | `1:1 error malformed number '0x1F': a number in a base is \x{1F}` (stays an error, spec §1) | `\x{1F} \\ 31` | in |
| `my(_<+>_ : _+_ = (a, b) -> a + b); 1 <+> 2` | decided | `1:10 error expected ')', got punct ':'` (the borrowed level `: _+_` not built; `my(_<+>_(a, b)= a + b)` is, 2026-12-03) | `my(plus(a, b)= a + b); plus(1, 2) \\ 3` | in |
| `my(x= 5); f"x = {x}"` | proposed | `1:11 error 'f"…"' is Python's formatted text; rud1 writes "…" ~ str(x), or say(x) for print(f"{x}") [E0f3966]` (the rud1 form named, 2026-12-02) | `my(x= 5); "x = " ~ str(x) \\ "x = 5"` | in |

The other hyper operators (`>>*`, `*<<`, `>>[`) give the same message with their own
token. A number in a base can be read by a template today (`$bin`, `$oct`, `$dec`, `$hex`).

## Declarations and types (spec §4, §6)

Declared types are built (generation 45): a declaration, a parameter, a return type
(`my(sint f(uint a)= a + 1)`) and a group type (`my.sint(a= 1, b= 2)`) cast the value to the type,
along the promotion diamond. Where the compiler knows the kind of the value, one that does not
fit is a compile error (`my(uint x= -1)`); elsewhere it is an `error` when the program runs. What
the type pass of spec §10 adds beyond that (dispatch, variants, binding by type) is below.

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `type T = uint {default: none}; my(T dn); dn= 1` | decided | `1:25 error type T: the part 'default' is a literal, a str or a whole number` (a type's braces hold its own parts since 2026-12-03, `{code: "EUR"}`) (decided: a compile error at `my(T dn)`, the value is given at the declaration) | `my(dn= 1); dn \\ 1` | in |
| `my(x); x= 1; x` | decided | `1:8 error assignment to immutable 'x'` (late init) | `my.mut(x); x= 1; x \\ 1` | in |
| `type Pct = uint {0..100}; my(f(uint a)= a); f(Pct(5))` | decided | `5` (the type is built, generation 65; a `Pct` passes where a `uint` is wanted until the type pass of spec §10 refuses it, H1) | — | in |
| `s64(5)` | decided | `5`: `s64` names the native signed 64-bit type of AAI (2026-11-28, was `i64`), built 2026-12-03; the aspect `int64le` no longer takes `s64` as its short name (2026-11-29; `int64le(5)` and `s64le(5)` reach it; `f64` undeclared) | — | in |
| `#bool()` | built | `2` (since 2026-11-30, ACU and AAZ: `bool()` is the type as a value, `#` the number of its values; multis and index types, spec §6.4) | — | in |
| `my(r); state(r)` | decided | `1:8 error undeclared 'state'` | `my(r); is_defined(r) \\ False` | in |
| `my(x= [1][5]); origin(x)` | decided | `1:16 error undeclared 'origin'` | — | in |

The check that `my(uint x= -1)` does not make, written out:

```text
[rud1] my(x= uint(-1)); x  \\> 1:12 error uint(-1): -1 is negative, known when compiled [E074800]
```

## Functions (spec §4a, §8)

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `my(f(sym @v)= 1); f(1, 2)` | proposed | `1:6 error not in the core yet: a sym rest parameter` | — | in |
| `my(sq(x)= x^2); sq` | decided | `<function sq(x) at 1:4>` (decided by TE, 2026-11-26: a function shows its name, parameters and place) | — | in |
| `x -> x^2` | decided | `<function (x) at 1:1>` (TE, 2026-11-26: a lambda shows its parameters and place) | — | in |
| `my(sint diff(x, y)= x - y); diff(3, 5)` | decided | `-2` (the return type is built; variants by return type are not) | `my(diff(x, y)= +x - y); diff(3, 5) \\ -2` | in |
| `my(f(sint n, str s)= s ~* n); f("ab", 2)` | decided | `1:33 error sint n: a str is no sint` (binding by type) | `my(f(sint n, str s)= s ~* n); f(s: "ab", n: 2) \\ "abab"` | in |
| `{ amend((r) -> 9); 5 }` | proposed | `1:3 error undeclared 'amend'` | — | in |
| `my(f(x, y)= x - y, g= f(_, 2)); g(5)` | open | `1:25 error '_' is the sink, _= e: it is never bound and never read` (AAE) | `my(f(x, y)= x - y, g= x -> f(x, 2)); g(5) \\ 3` | in |
| `len(today())` | decided | `10` (decided: `10`, the top level's impurity inferred, spec §2, generation 53; a compile error under `policy.main.impure=1`) | — | in |
| `my(f()= len(today())); f()` | decided | `10` (decided: `10`, `f` inferred impure; a compile error under `policy.main.impure=1`) | — | in |
| `state.set(impure); my.impure(f()= len(today())); f()` | decided | `1:1 error undeclared 'state'` | `my(f()= len(today())); f() \\ 10` | in |
| `my(main()= 144)` | decided | `1:4 error 'main' is bound and never read` (decided: `main()` runs, `144`; spec §5b, generation 37) | `my(main()= 144); main() \\ 144` | in |
| `my(at.main_start= () -> 1); 2` | decided | `1:6 error expected ')', got punct '.'` | — | in |

The names of the binary operators are built: `[rud1] _+_(1, 2) \\ 3`.

## Lists and numbers (spec §5, §7, §8.1)

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `my(L= [10, 20, 30]); L[1..]` | decided (AAU, 2026-11-28) | `1:24 error a slice takes both its bounds (AAU): write L[1 .. -1]` | `my(L= [10, 20, 30]); L[1..#L-1] \\ [20,30]` | in |
| `[0..^3]` | open | `1:6 error '^' needs a name, got uint '3'` | `[0..2] \\ [0,1,2]` | in |
| `my(v= [10, 20, 30]); v[^1]` | open | `1:25 error '^' needs a name, got uint '1'` | \(c\) below | in |
| `Map(["a", 42; "b", -1])` | decided | `1:1 error undeclared 'Map'`; no `Map` (A95.3, decision 670): a dictionary is a list by name | `my.mut(m= [:]); m["a"]= 42; m["a"] \\ 42` | in |
| `3 - 5` | decided | `-2`, folded when compiled to a `sint` (generation 73); `my(a= 3); a - 5` is `we exited <underflow> at 1:11` (the state built in generation 38; decided: under `{underflow: keep}` its payload is the `sint` result) | `+3 - 5 \\ -2` | in |
| `2^0.5` | open | `we exited <error("2 ^ 0.5: an exponent that is not whole is not in the core yet")> at 1:1` (a float exponent) | — | in |
| `-0.0` | decided | `0.0` (no negative zero: a bug of the prototype's float) | — | in |
| `oo // 2` | open | `we exited <error("not in the core yet: '//' with oo")> at 1:1` (also `%`, `^`, `sqrt`; the other operations on `oo` built in generation 55, spec §8.1) | — | in |
| `#[x \| x <- [1..oo]]` | open | `out of steps`, at `-s 100000` (the walk takes a step a cell; only a range without an end has the length `+oo`; a list made from it, a range of floats, a list of steps are walked) | `#[1..oo] > 1000 \\ True` | in |
| `my(pow(str s, uint k)= s ~* k); "2"^3` | decided | `1:33 error '"2" ^ 3': no '^' for a str and a uint` (dispatch through the lexical scope: `^` does not see the `pow`, so it is `^` of a `str`, refused when compiled, 2026-11-29; without it the `pow` is unread, YJ) | `"2" ~* 3 \\ "222"` | in |

- \(c\) `[rud1] my(v= [10, 20, 30]); [v[i] | i <- [0..#v-1], 1 != i] \\ [10,30]`

The comprehensions with `#a-1` are an `error` for an empty list (`uint - uint` below 0).
§8.1 of the spec gives rules for `inf`; its §11 lists the `inf` algebra as open.

## Strings (spec §7a, §5a)

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `str.to_titlecase("o'neil")` | decided | `we exited <error("str.to_titlecase(\"o'neil\"): not built yet (it waits for the word boundaries of UAX #29)")> at 1:1` | `str.to_titlecase_first("o'neil") \\ "O'neil"` | in |
| `str.is_titlecase("A")` | decided | `we exited <error("str.is_titlecase(\"A\"): not built yet (it waits for the word boundaries of UAX #29)")> at 1:1` | — | in |
| `str.is_casefolded("a")` | decided | `True` (built in generation 67, YN: D142, on the NFD form) | `"a" == str.to_casefold("a") \\ True` (without normalization) | in |
| `"é" == str([101, 769])` | decided | `True` (built in generation 66, YA; `===` stays False) | — | in |
| `str.to_graphemes("x")` | decided | `["x"]` (built in generation 67, YD, YG: `#s` and `s[i]` count these) | `str.to_characters("x") \\ ["x"]` (the same since YK) | in |
| `str._printf("%5d", 42)` | decided | `" 42"` (built in stage 3: `format.sprintf`, found without a `use`) | `my(s= str(42)); " " ~* (5 - #s) ~ s \\ "   42"` (by hand) | in |
| `printf("%d\n", 42)` | decided | `42` (built 2026-12-09, ALS: bare `printf` and `sayf` wherever bare `print` and `say` are) | `say(42); \\ 42` | in |
| `str.pretty([1, 2])` | decided | `1:1 error no function 'str.pretty'` | `str._print([1, 2]) \\ "[1,2]"` | in |
| `str.substr("hello", 1, 2, "XX")` | decided | `1:1 error call of 'str.substr': takes 2 to 3 arguments, got 4` | `my(s= "hello"); str.substr(s, 0, 1) ~ "XX" ~ str.substr(s, 3) \\ "hXXlo"` | in |
| `my(f= str.is_cased); f("a")` | decided | `1:7 error undeclared 'str'` (a startup `str.` function as a value) | `my(f(s)= str.is_cased(s)); f("a") \\ True` | in |
| `str.uc("a")` | proposed | `1:1 error no function 'str.uc'` (short names: a module, which needs `use`) | `my(.alias uc= to_uppercase); str.uc("a") \\ "A"` | in |
| `match(re"a+", "caab")` | decided | `["aa"]` (built 2026-12-01: `re"…"`, `regex`, `match`, `matchall`, `subst`, `split`, RE2's semantics by grapheme clusters; not in the core) | `unpack(t{%[^a]* "a"+ x*}, b"caab") \\ [b"c",[b"a",b"a"],b"b"]` (a template) | in |
| `to_characters("ab")` | decided | `1:1 error undeclared 'to_characters'` (dispatch on the type of the first argument; for the type pass) | `str.to_characters("ab") \\ ["a","b"]` | in |
| `uint.split(91, base: 2)` | open | `1:1 error no function 'uint.split'` | \(a\) below | in |

(a):

```text
[rud1]
my(BASE= 2, digits(n)= if(n < BASE, [n], ._self(n // BASE) ~ [n % BASE]));
digits(91)  \\> [1,0,1,1,0,1,1]
```

## Input and output (spec §5a, §5c)

Built: `stdin._line()` on standard input, `say` and `print` on standard output, `exit(n)` and
`exit(n, msg)` (the message goes to standard error); `unpack(t)` on standard input (spec §5d);
`mark(v)`, a line (node, process id, value) on the file descriptor that `rud1_run -p.marks.fd=N`
names, none without it. `printf 'AB' | rud1_run -e 'unpack(t{C x*})'` gives `[65,b"B"]`.

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `write(stdout, "x")` | — | `127.rud:1:1 error call of 'stdout._write': too many arguments` (the bare `write` is standard output's, A105) | `stdout._write("x") \\ x` | in |
| `my(f= open("data.txt")); read(f)` | — | `we exited <error("read(timeout: […; 10 elements]): the seconds are a number, 0 or more, or oo")> at 1:26`<br>` in 1:26` (the bare `read` is standard input's, A105) | `f._read()`, or the shell: `rud1 file.rud < data.txt > out.txt`, and (a) below | in |
| `stdin._line("\n", 1, 2)` | open | `1:1 error call of 'stdin._line': too many arguments` (`h._line(p, timeout)` takes a separator and a timeout, AJD; the other read verbs and the layers: their names are open; a read's `timeout:` is built, A72.6) | — | in |
| `now()`, `today()`, `time()`, `process.…` in a function not marked `impure`, or a hook | decided | (runs: effects are not inferred yet; decided: the function inferred impure, in a hook a compile error, spec §2, generation 53) | — | in |

\(a\) Every line of standard input, here the three lines `3`, `4`, `5`:

```text
[rud1]
my.mut(total= 0);
my.mut(line= stdin._line());
while
( is_defined(line)
, total+= sint.read(str.split(line, "\n")[0]);
  line= stdin._line()
);
total  \\> 12
```

## Templates (spec §5d)

Built: `unpack(t, b)` and `unpack(t, b, given: g)` on a `bytes` value, with every form that
the template parser reads; `pack(t, r)`, the simple version (generation 41, spec §5d "The writer's rules");
the template parser reads, and the `template` value (`t{…}`, `template(s)`, the join `t{[t, u]}`;
`~` and `~*` of templates are an error, spec §5d).
Sentences of the spec that still say "`unpack` is not built" are older than that build.

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| the uncondensed tree (every item with position and length) | decided; how it is asked for: open | no form to try | — | later |
| `unpack(t{"\N{DIGIT ONE}"}, b"1")` | decided | `1:8 error template 1:1: \N{name} is not built yet (it waits for the table of names)` | `unpack(t{"\x{31}"}, b"1") \\ [b"1"]` | later |
| `unpack(t{&X}, b"e\x{cc}\x{81}")` | decided | `1:8 error template 1:1: the built-in pattern &X is not built yet` | `unpack(t{(?u: a2)}, b"e\x{cc}\x{81}") \\ ["é"]` (code points, counted by hand) | later |
| `unpack(b"C n", b"A\x{00}\x{01}")` | decided | `we exited <error("unpack(b\"C n\", b\"A\\x{00}\\x{01}\"): the first argument is not a template (template(s) makes one of a str)")> at 1:1` (a template in a `bytes` value) | `unpack(template(b"C n"), b"A\x{00}\x{01}") \\ [65,1]` | later |
| `unpack(q{C n}, b"A\x{00}\x{01}")` | decided | `we exited <error("unpack(\"C n\", b\"A\\x{00}\\x{01}\"): the first argument is not a template (template(s) makes one of a str)")> at 1:1` | `unpack(template(q{C n}), b"A\x{00}\x{01}") \\ [65,1]` | later |
| `my(hex= t{%[0-9a-f]}); unpack(t{&hex}, b"a")` | proposed | `1:31 error template 1:1: the pattern &hex is not defined` | `unpack(t{&hex ::= %[0-9a-f] ; &hex}, b"a") \\ [b"a"]` | later |
| `template(t{C}, ranking: 2)` | built (2026-12-01) | `template("C", ranking: 2)` (a setting from a program: `ranking: 2` lets a tie through; from outside the ranking only goes down; `use template(…)`, a configuration, is not built) | "or else" between the variants: (a) below | in |
| `unpack(t{f}, b"\x{00}\x{00}\x{80}\x{7f}")` | — | `we exited <error("unpack(t{f}, b\"\\x{00}\\x{00}\\x{80}\\x{7f}\"): template 1:1: 'f' on an infinity or a NaN: not read yet")> at 1:1` (a float that is an infinity or a NaN) | — | later |
| hooks (a function on a group or a brace pair) | open: not designed | no form to try | — | later |
| `P"%d"` | open | `1:1 error not in the core yet: prefixed literal 'P"…"'` (formats as templates: ideas, not decided) | — | later |

\(a\) Two variants that can read the same text are a compile error while ranking is
strict; `||` ("or else") says that the first one wins:

```text
[rud1] unpack(t{&hex ::= %[0-9A-Fa-f]+ ; &dec ::= %[0-9]+ ; &hex | &dec}, b"15")
\\ 1:8 error template 1:45: variants 1 and 2 can read the same text, "1": make one of them narrower, or write '||' where the first is to win
```

```text
[rud1] unpack(t{&hex ::= %[0-9A-Fa-f]+ ; &dec ::= %[0-9]+ ; &hex || &dec}, b"15")  \\> [b"15"]
```

## Modules (spec §9a, §9b)

All of §9a is proposed. A program is one file; the startup module (`sum`, `max`,
`say`, …) is the only module, and it is always there.

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `divisors(12)` | decided | `1:1 error undeclared 'divisors'` (a name of gp) | \(a\) below | PARI |
| `CORE.say("hi")` | decided | `1:1 error undeclared 'CORE'` (spec §9a, generation 37: `CORE.x` names the startup binding) | `say("hi") \\ hi` | in |
| `__DIE__` | proposed | `1:1 error undeclared '__DIE__'` (`__NAME__` and `__MAIN__` are built) | — | in |
| `__CORE__.sum([1, 2])` | proposed | `1:1 error undeclared '__CORE__.sum'` | `sum([1, 2]) \\ 3` | in |
| `CORE.exit_status()` | decided | `1:1 error undeclared 'CORE'` | `{ defer({ sayf("status %s", exit_status()) }); exit(3) } \\ status 3` (exit status 3) | in |
| `exit.max` | decided | `we exited <error("<function exit>.max: a function has no named parts: only a list has")> at 1:1` (the largest exit status, a constant of the host) | — | in |
| `naming(p_= {private}); 1` | proposed | `1:1 error undeclared 'naming'` | — | in |
| `const(1 + 2)` | proposed | `1:1 error undeclared 'const'` | — | in |

- \(a\) `[rud1] my(divisors(n)= [d | d <- [1..n], 0 == n % d]); divisors(12) \\ [1,2,3,4,6,12]`

Certified modules and capabilities (spec §9b) are proposed and have no form to try
beyond `use`.

## Policies and configuration (spec §8, §9a)

The spec lets a policy (of a company, of a project) turn a warning into an error or into
silence. Built: the switches of `rud1_run` (`rud1_run -h` lists them): `-p.warnings=N` and
`-p.warnings.NAME=N` (a warning silenced or kept), `-p.errors=1` and `-p.errors.NAME=1` (a warning
made a compile error), `-p.underflow.trace=1`, `-p.debug.fd=N`, `-p.marks.fd=N`,
`-p.kept_bytes.max=N`, `-p.messages.funny=N`, and several in one argument,
`-p.{NAME=N:…}`. Not built: the configuration file (its format is open), strict mode (open), and a
form in a program that sets a policy. The one policy that a program can ask for today stands in the
header of a template:

```text
[rud1] unpack(t{%[.]}, b".")
\\ 1:8 error template 1:3: the byte '.' of a set is escaped (\.) or stands in an inner bracket ([.])
```

```text
[rud1] unpack(t{(*policy.punctuation.bare: 2) %[.]}, b".")  \\> [b"."]
```

## Concurrency (spec §9a)

Built (spec §9a, A19): `parapply`, `parselect`, `parsum` and `parvector`, gp's names, over
the core form `__CORE__.par(L)`, which forces each element of `L` in a task of its own; an element must
be pure; `task(…)`, `t._run()` and `t._await()` are built. Not built: `parfor`, the state `pending`.

```text
[rud1] [parapply(x -> x + 1, [1, 2]), parselect(x -> x > 1, [1, 2, 3]), parsum([1, 2, 3])]  \\> [[2,3],[2,3],6]
```

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `parfor(i <- [1..3], say(i))` | proposed | `1:1 error undeclared 'parfor'` | `for(i <- [1..3], say(i)); 0` prints `1`<br>`2`<br>`3`<br>`0` | in |

## The symbolic layer (spec §9)

§9 states it; §11 lists the quoting as open ("tentative").

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| `'(1 + 2)` | open | `1:1 error not in the core yet: '''` (a quoted expression; also `'x`) | — | in |
| `my(y= 1); $y` | open | `1:11 error not in the core yet: '$'` (a splice) | — | in |
| `eval(1)` | — | `1:1 error undeclared 'eval'` (decided: no `eval`) | a function value: `my(f()= 1); f() \\ 1` | in |
| `my(f(sym e)= e[0]); f(1 + 2)` | decided | `we exited <error("3[0]: a uint has no positions")> at 1:14`<br>`  in f at 1:21` (a `sym` parameter is by name; its expression can't be inspected) | `my(f(sym e)= e); f(1 + 2) \\ 3` | in |
| `x^2 + 1` | open | `1:1 error undeclared 'x'` (a free variable; polynomials are to be a library) | `my(p(x)= x^2 + 1); p(3) \\ 10` | PARI |

## Tools (spec §10)

| Form | Status | Today | Meanwhile | Trudi |
|---|---|---|---|---|
| a compiler mode that writes the standard version of a program | backlog | no such mode | `rud1_run --core`: the core term, (a) below | out |
| a tool that finds holes in templates (two templates that read one text differently, bytes that do not come back) | backlog: not designed | nothing | the compile error for two variants that read one text (Templates, (a)) | later |
| a REPL (spec §4a: `x= 1` at its top level declares) | decided | no executable | `rud1 'code'` | in |

\(a\) `rud1_run -c -e 'my(x= 1); x + 2'` (`1 + 2` alone is folded when compiled, to `3`):

```text
[rud1] my(x= 1); x + 2
\\ (seq (seq (decl x 1)) (add x 2))
\\ 3
```

## Built, but different from the spec today

None of the confirmed bugs of the audit of generation 30 is left.

Repaired in generation 37: output lost on a full disk is told (spec §5a).
`rud1_run -e '.say("hi"); 5' > /dev/full` gave status 0 and nothing on `stderr`; now
`rud1_run: cannot write standard output: resource exhausted (error code: 28, no space left on device)` and status 1 (an `exit(n)` with n not 0 keeps its status). A name twice in a
destructuring assignment is a compile error (spec §2):\
`[rud1] my.mut(a= 0); [a, a]= [3, 4]; a \\ 1:15 error name 'a' twice in one destructuring assignment`

Repaired in generation 32: `defer` evaluates the strict arguments of its call when the
`defer` is met (spec §8, "Go rule"); since 2026-11-30 (ACO, the user: "ACO") an argument that reads a `mut` is read when the defer runs.\
`[rud1] my(f(x)= sayf("f %s", x)); my.mut(a= 1); { defer(f(a)); a= 2; say("body") }; 0`\
`\\ body`\
`\\ f 2`\
`\\ 0`

Repaired in generation 31 (the other ten items of this list as it stood after the audit),
each with what it prints now:

- Two spreads in one call are a compile error (spec §4a).\
  `[rud1] my(f(a, b, c)= [a, b, c]); f(@[1], 0, @[3])`\
  `\\ 1:39 error a second spread in one call: at most one (a list takes any number: call(f, [@L, @M]))`
- The same name twice in one destructuring declaration is a compile error (spec §4).\
  `[rud1] my([q, q]= [1, 2]); q \\ 1:1 error duplicate declaration 'q'`
- A template can be made of a `bytes` value (spec §5d: the way to names that are not
  UTF-8).\
  `[rud1] template(b"C n") \\ t{C n}`
- A pattern that is recursive through another pattern can be a variant.\
  `[rud1] unpack(t{&val ::= &arr | $dec+ ; &arr ::= "[" &val "]" ; &val}, b"7") \\ [7]`
- A repeat of a pattern inside itself ends.\
  `[rud1] unpack(t{&p ::= "(" &p* ")" ; &p}, b"()") \\ [b"(",[],b")"]`
- A failure deep inside a recursive pattern is final: once a variant or a round has read
  bytes and then enters a recursive pattern, nothing else takes over.\
  `[rud1] unpack(t{&r ::= "(" &r ")" | "a" ; &r || x*}, b"((a")`\
  `\\ we exited <error("unpack(t{&r ::= \"(\" &r \")\" | \"a\" ; &r || x*}, b\"((a\"): template 1:15: the data ends inside the literal \")\": 1 wanted at byte 3, 0 left")> at 1:1`
- A failure after `(*commit)` is final out of alternatives and repeats too.\
  `[rud1] unpack(t{"a" (*commit) ("b" | "c") || x*}, b"ad")`\
  `\\ we exited <error("unpack(t{\"a\" (*commit) (\"b\" | \"c\") || x*}, b\"ad\"): template 1:16: the literal \"b\" is not at byte 1: \"d\"")> at 1:1`
- A size on a pattern that is one set is applied.\
  `[rud1] unpack(t{&[3]d}, b"1")`\
  `\\ we exited <error("unpack(t{&[3]d}, b\"1\"): template 1:1: the size 3 at byte 0 goes beyond the end, 1 left")> at 1:1`
- A value of the call used as a count is a whole number.\
  `[rud1] unpack(t{(*given: at) @[=at] x*}, b"hello", given: [at: "abc"])`\
  `\\ we exited <error("unpack(t{(*given: at) @[=at] x*}, b\"hello\", given: [at: \"abc\"]): template 1:14: =at is a value of the call that is no whole number")> at 1:1`
- Inside `(?u: … )` the room that `*` leaves for what follows is counted in code points
  where the items count them.\
  `[rud1] unpack(t{(?u: s:a* t:a2)}, b"ab\x{c3}\x{a9}\x{c3}\x{a9}") \\ [s:"ab",t:"éé"]`

## Known limits of the prototype

- Fuel and steps. A run has a budget of evaluation depth, 100000 by default, and one of steps,
  1000000000 by default: a round of a loop and a call take a step each. A loop and a chain of tail
  calls take no depth; a recursion that is not a tail call does, and about 15000 levels of it use
  the budget up, and what was written before is lost with it.\
  `[rud1] say("start"); my(f(n)= if(0 == n, 0, 1 + ._self(n - 1))); f(20000) \\ out of fuel`
- `-p.fuel=N` sets the depth, only lower (a setting from outside only tightens, 2026-12-09), `-p.steps=N` the steps;
  a deeper limit is written in the code, `._defaults.fuel= N`, a line of the program's top level (ALU, 2026-12-09), a value above 100000 the run's own risk. The same program with `-p.fuel=1000000`:\
  `[rud1] say("start"); my(f(n)= if(0 == n, 0, 1 + ._self(n - 1))); f(20000)`\
  `\\ rud1_run: -p.fuel=1000000: a setting from outside only tightens: in force is fuel=100000 …`
- Indexing a list is linear in the index. A list made by a range or a comprehension keeps
  the cells and the elements it reached from the first ask on, each element computed once (a memo of the 64 lists used
  most recently, $`2^{22}`$ cells in all), so a loop over the indices is linear, as a walk is; a loop that takes turns
  over more than 64 such lists computes them again.\
  `[rud1] my(N= 2000, L= [1..N]); my.mut(s= 0); for(i <- [0..N-1], s+= L[i]); s \\ 2001000`
- A walk is linear.\
  `[rud1] my(N= 2000, L= [1..N]); my.mut(s= 0); for(x <- L, s+= x); s \\ 2001000`\
  On the machine of this run, beyond the startup of 0.14 s, the first took 0.04 s and the
  second 0.02 s; with `N= 4000` the first took 0.09 s (22 s before the memo).
- `stdin._line()` in a loop is quadratic in the number of lines. On 4000 lines
  `abcdefghij` (`yes abcdefghij | head -4000`):\
  `[rud1] my.mut(n= 0, l= stdin._line()); while(is_defined(l), n+= 1; l= stdin._line()); n \\ 4000`\
  That took 0.17 s; 8000 lines 0.60 s, 16000 lines 2.16 s.
- Not run again here, from the audit: no end within 20 s for 200000 lines; 35 s for a
  `b"…"` literal of 240000 bytes. From the Handover: `rud1_run` writes its output after
  the run and fetches standard input whole at the first read, so it is not interactive.
- Since generation 38 a `uint` below 0 is the state `underflow`, not an `error`; it carries no
  message (under `{underflow: keep}`, not built, the `sint` result; of literals alone, `3 - 5`, the fold gives the `sint` -2).\
  `[rud1] my(a= 3); a - 5 \\ we exited <underflow> at 1:11`
- Some origins were terms of the core, not places in the source; a gather is strict since 2026-11-28 and names its place.\
  `[rud1] my(v= [10, 20, 30, 40]); v[0, 9] \\ we exited <error("[10, 20, 30, 40][9]: index 9 is outside 0 .. 3")> at 1:26`
- A column counts bytes, not characters: this `zz` is the eleventh character.\
  `[rud1] say("é"); zz \\ 1:12 error undeclared 'zz'`
- Values: a float is exact, its decimals shown in full (at least 15 significant digits) where they
  end, else as a continued fraction (`1.0 / 3` is `0.[3]`); there is no negative zero; a function shows as its
  name or as a core term (rows above).
- A task's handles (A72.6, decision 710): a task reads and writes what it opened or was given
  (`fd:`); a starter's handle it was not given halts it at run time, the violation `handle.not_owner`. The
  compiler does not see that yet: a starter's handle named in a task's function compiles and halts when it runs.
  `fd:` is the low-level way; friendlier forms are not built. A list or a record is forced whole only by using
  it whole: no word forces one where it is made (decisions 625 and 711). The REPL's prompt is not read while tasks run (CZ). The outside's part of a
  start's defaults (A123, decision 713) is not built: no configuration locks, blocks or limits a line of `._defaults`;
  the settings `task.NAME` tune from outside.\
  `[rud1] my(h= open("data.txt")); my(t= task((c) -> h._line())._run()); \\ 1:47 violation 'handle.not_owner' (nothing after it ran, nothing written)`

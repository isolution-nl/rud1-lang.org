# Good, better, best

<small>(v0.5.80bc; released: 0.5.80az)</small>

As we all know, *better* is the enemy of *good*. rud1 wants to be good, and better is in the eye
of the beholder.

rud1 has a personality, and is opinionated. This file lists where its choices depart from what
most languages do, from what a newcomer meets first to the specialised, with the reasons and
the price, so that the reader can judge what "better'' is. Each section gives the rule, an example
that runs, and the reason. What does not run yet is marked **to come**; the last column of the table
says **is** for the rest.

Examples run as `rud1 -e 'code'` or `rud1 file.rud`; files end in `.rud`. `\\` starts a comment, so
`[rud1] code \\> result` is a program and what it printed. Positions in messages are
`line:column`. The contrasts are run with Perl 5.38.2 and 5.44.0, Python 3.12.3 and 3.15.0, gp 2.15.4 and 2.19.0, and the others with
Apple clang 21 (C++20), rustc 1.99.1, OpenJDK 27.0.1, GHC 9.14.1, Go 1.27.3, Julia 1.13.3, Rakudo
2026.09 (Raku), Ruby 2.6.10, Lua 5.5.1, Zig 0.17.0, Swift 6.4, Elixir 1.20.4, Scala 3.10.0 (scala-cli 1.18.0) and, for WASI, wasmtime 50.0.0.
A language not run is not named.

# At a glance

One row a section: what rud1 chose, where others choose alike, and where they don't. "The rest"
means C++, Rust, Java, Perl, Python and gp.

| § | rud1 | Alike | Unlike | Status |
|---|---|---|---|---|
| 1 | the last value is shown unless the text ends in `;` | gp | the rest | is |
| 2 | `a= 1`, leading commas, the constant first; `rud1 -w` | gofmt, rustfmt | a free layout | is |
| 3 | immutable by default, `my.mut(…)` | Rust, Haskell | C++, Java, Perl, Python, gp | is |
| 4 | undeclared names, call counts and argument names are compile errors | C++, Rust, Java; Perl's `strict` for names | Python, gp | is |
| 5 | whole numbers of any size, exact rationals; no float that rounds | gp, Haskell, Raku; Python for whole numbers; Julia for rationals | C++, Rust, Java, Perl, Julia (`Int` wraps) | is |
| 6 | a `uint` below 0 is an `error`, not a wrap | Rust in a debug build (a panic) | C++ (wraps), Java and Python (no unsigned type) | is |
| 7 | Euclidean `//` and `%` | gp, Rust's `rem_euclid` | C++, Java, Rust (truncate), Python, Raku, Lua (floor), Perl (both) | is |
| 8 | `0177` is an error, octal `\o{177}`, hex `\x{7F}` | Python (refuses `0177`) | C++, Java, Perl (127), gp, Rust (177) | is |
| 9 | a strict `bool`: no arithmetic, the only condition | Rust, Java | C++, Perl, Python, gp | is |
| 10 | `==` across families an `error`, `===` identity | gp's `===`; Rust (a type error) | Python, Perl, Java | is |
| 11 | comparisons chain in one direction | Python; Perl, Raku, Julia (both directions) | C++, Rust, Java, Haskell, gp | is |
| 12 | errors are states of a value; `guard`, no exceptions | Rust's `Result`, Go | C++, Java, Perl, Python, gp | is |
| 13 | from 0; a literal `-1` from the end, a computed one an `error` | Python, Perl (literal) | gp (from 1), Python and Perl (computed) | is |
| 14 | ranges hold both ends, a step after `;`, splice | gp, Perl, Raku | Python, Rust (half-open) | is |
| 15 | lazy lists, endless ones | Haskell, Raku | gp, Perl, Python lists | is |
| 16 | `_+_` is `+` as a value, sealed | Haskell `(+)`, Raku | the rest | is |
| 17 | placeholders `_1`, `_2` | Scala `_`, Elixir `&1` | Python, Perl, gp | is |
| 18 | a rest anywhere, spreads, every parameter by name | Ruby, Python | C++, Rust, Java, gp | is |
| 19 | `defer`, which gets the block's result | Go, Swift, Zig | C++, Rust (RAII), Java, Python (`finally`) | is |
| 20 | long names are the names; short ones by `alias` | — | Perl, gp | is |
| 21 | a `str` is characters (extended grapheme clusters): `#s`, `s[i]` and `s[a..b]` by character; `[byte]` apart | Swift 6.4 (`s.count`; no `s[i]` by number) | Python (code points), C++, Perl, gp (bytes), Java (UTF-16), Rust (no `s[i]`, slices by byte) | is |
| 22 | full Unicode case mapping, Final_Sigma, no locale | Python, Rust | Perl, Java (locale), C++ | is |
| 23 | `\x{89}`, braces required | Perl's `\x{…}` | C++, Java, Python | is |
| 24 | reading changes nothing: CR, LF, BOM kept | Perl on Unix | Python | is |
| 25 | a template `t{…}` is a checked literal | — | Perl's `pack` and regexes | is |
| 26 | `unpack` gives back in linear time | RE2 | Perl's regexes | is |
| 27 | no silent limits | — | everyone | is, in part |
| 28 | every message has an id; `--explain` | `rustc --explain` | the rest | is |
| 29 | types settled when compiled, `auto` specialized per call | C++ templates, Julia | Python, Perl, gp | is, in part |
| 30 | sub-types: a refinement, a nominal type, an extension | Haskell's `newtype` | Java (inheritance) | is, in part |
| 31 | floats of infinite precision; a type picks its overflow | Rust's `wrapping_*` | C++, Rust, Java, Perl, Python | is, in part |
| 32 | a type's number of values; array or map by the index type | Lua (one table) | the rest | is, in part |
| 33 | `apx`: an approximation as a state | — | the rest | to come |
| 34 | `pending`: `async` as dataflow | — | async/await | to come |
| 35 | capabilities as bindings | WASI | the rest | is, in part |
| 36 | modules accepted by a proof of the importer's spec | — | the rest | to come |
| 37 | regions and taint, inferred when compiled | Perl's `-T` (input only) | the rest | to come |
| 38 | `sym` parameters, quoting; no `eval`, no macros | Zig's `comptime` | Perl, Python (`eval`), Rust (macros) | is, in part |
| 39 | pure parallelism, a fixed reduction order, no locks | gp's `par*` | C++, Java, Python | is, `parfor` to come |
| 40 | modules are values; no reach into `__MAIN__` | Perl | Python | is, in part |
| 41 | the executable is safe (dry-run) by default | — | everyone | is |
| 42 | the reference implementation is rud1's own | — | the rest | to come |

## 1. The result is shown, unless the text ends in `;`

The value of the last expression of a program is shown after its output. A final `;`
silences it. Display only: the value, and the way the program ends, stay the same.

```text
[rud1] 1 + 1  \\> 2
[rud1] 1 + 1;  \\> (no output)
```

Reason: gp's rule, and the most predictable one: the same
for a file, a one-liner and the REPL.

## 2. Layout: no space before `=`, leading commas

A style, not a rule of the language: white space carries no meaning. The reference style
writes an assignment operator with no space before it and one after (`a= 1`, `x+= 1`,
`v[i]= e`); other operators keep their spaces. A long `my(…)` or call has one item per
line, the comma in front. Example code puts the constant first in `==` and `!=`, so that a
slip of `=` for `==` is a compile error.

```text
[rud1]
my
( width= 3
, height= 4
);
width * height  \\> 12
```

```text
[rud1] my(n= 2); if(1 = n, "one", "other")  \\> 1:16 error invalid assignment target
```

Reason: the missing space sets assignment apart, as `:=` does elsewhere.
The formatter `rud1 -w` writes the normalized form in this style, as gofmt and
rustfmt do for theirs.

## 3. Immutable by default

A name declared with `my(…)` can't be assigned again; `my.mut(…)` makes it changeable.
Values are immutable: if `w` is a (dynamic or fixed length)
array, then `w[0]= 9` builds a new list and rebinds `w`, and `sort(w);` on such a
name sorts `w` itself; a copy taken before keeps its value. A function
reads no `mut` of the code around it (a compile error naming the fix): the value comes in as an argument.

```text
[rud1] my(a= 1); a= 2  \\> 1:11 error assignment to immutable 'a'
[rud1] my.mut(a= 1); a= 2; a  \\> 2
[rud1] my(v= [1, 2, 3]); my.mut(w= v); w[0]= 9; [v, w]  \\> [[1,2,3], [9,2,3]]
[rud1] my.mut(k= 1); my(f(x, d)= x + d); k= 10; f(1, k)  \\> 11
```

## 4. Static checks before the program runs

A program is checked as a whole before its first step. An undeclared name, a name declared
twice in one `my(…)`, and a call of a known function with a wrong count or a wrong argument
name are compile errors: nothing has run.

```text
[rud1] say("start"); say(total)  \\> 1:19 error undeclared 'total'
[rud1] my(a= 1, a= 2); a  \\> 1:1 error duplicate declaration 'a'
[rud1] my(g(a, b)= a - b); g(1, c: 3)  \\> 1:21 error call of 'g': no parameter 'c'
```

`python3.12 -c '.print("start"); print(total)'` prints `start`, then
`NameError: name 'total' is not defined`.

A callee is known when it is an immutable name bound to a function. Through a `mut` name or
a parameter the same rule is checked when the call runs, and a break of it is an `error`.

Reason (spec, principles): "whatever can feasibly be solved (or proved) at compile time is,
even at the cost of extra compile rounds". Declared types are checked the same way: `my(uint a= -1)` is a compile error.

## 5. Whole numbers and fractions are exact, of any size

`uint` (0 and up) and `sint` have arbitrary precision, and `/` on exact numbers gives an
exact rational. Nothing overflows in silence or becomes a float by itself.

```text
[rud1] 2^64 + 1  \\> 18446744073709551617
[rud1] 1/3 + 1/6  \\> 0.5
[rud1] [7 / 2, 2^-3, 1/2 + 1, 1.5 * 2]  \\> [3.5,0.125,1.5,3]
```

`perl -e 'print 2**64 + 1'` gives `1.84467440737096e+19`; `python3.12 -c '.print(1/3 + 1/6)'`
gives `0.5`; `echo '1/3 + 1/6' | gp -q` gives `1/2`. In Julia `1//3 + 1//6` is `1//2`,
but `typemax(Int) + 1` is `-9223372036854775808`; Haskell's `2^70` and Raku's `2**70`
are exact.

A float has a dot with a digit after it (`1.5`), and is kept exact, as a
rational: `0.1 + 0.2` is `0.3`, exactly $`3/10`$; `1.0 / 3` shows as
`1/3`; `2.0^100` is the integer it equals, as is any float result that is
whole (`0.1 * 3 * 10` is `3`). A binary64 is asked for by name, `f64`, and refuses a value it does not hold exactly
(`my(f64 x= 0.1)` is an error).

Reason: gp's numbers, and a first principle: types are by default
of infinite precision. A native `s64` is there for whoever asks for it.

## 6. A `uint` does not go below zero silently; prefix `+` makes a `sint`

A literal without a sign is a `uint`, and the difference of two `uint`s is a `uint`: it does
not silently become negative. A prefix `+` gives a `sint`, and the subtraction then happens
in `sint`. The rule protects an index: a position that went below 0 is not read as "from the
end", while a literal negative position is.

```text
[rud1] +2 - 3  \\> -1
[rud1] my(a= 3, b= 5); abs(+a - b)  \\> 2
[rud1] my(v= [10, 20, 30], i= 0); [v[-1], guard(v[i - 1], "none")]  \\> [30,"none"]
```

`python3.12 -c '.print([10, 20, 30][0 - 1])'` prints `30`. Rust's `3 - 5` of two `u32`s
panics in a debug build ("attempt to subtract with overflow'') and gives `4294967294` in a
release build, as C++ does.

Reason: the place tells what is meant: `3 - 5` is an error where a `nat` is wanted and none where an `int` is.
A `uint` below 0 is an `error` at its subtraction that names both ways out, `+a - b` and a slot
of the type `int`. A `sint` context from a declared type
(`my(sint d= a - b)`, a `sint` parameter or return type) widens the operands first.

## 7. Division and remainder are Euclidean

`//` is the whole quotient, `%` the remainder; the remainder is never negative, and
`a == b*(a // b) + a % b` holds. `/` is the exact division.

```text
[rud1] [7 // -2, 7 % -2, -7 // 2, -7 % 2]  \\> [-3,1,-4,1]
```

For the first two: `python3.12 -c '.print(7 // -2, 7 % -2)'` gives `-4 -1`;
`perl -e 'print int(7 / -2), " ", 7 % -2'` gives `-3 -1`; `echo '[7 \ -2, 7 % -2]' | gp -q`
gives `[-3, 1]`. Rust and Java give `-3 1` (truncation); Rust's `div_euclid` and
`rem_euclid` are Euclidean. Raku's `7 div -2` and Lua's `7 // -2` give `-4`.

Reason: as gp's `\` and `%`, with the invariant above.

## 8. Number literals: `0177` is an error

A `0` followed by a digit is an error,
and one `_` between two digits of a number is ignored
(`1_000`; `1__2` and `1_` are errors). The same holds for `uint(s)` and
`sint(s)` and for a template's `$uint` and `$sint`. A number
in a base is spelled as the escape of a byte, `\x{7F}`, `\o{177}`, `\b{111_1111}`, a whole number
of any size; `0_177` is an error that names `\o{177}`.

```text
[rud1] 0177  \\> 1:1 error malformed number '0177': a 0 before a digit (an octal number is \o{177})
[rud1] [\o{177}, \x{DEAD_BEEF}, \b{1001}, 1_000_000, uint("1_000")]  \\> [127,3735928559,9,1000000,1000]
[rud1] 0x1F  \\> 1:1 error malformed number '0x1F': a number in a base is \x{1F}
```

Reason: the readings elsewhere
disagree. `perl -e 'print 0177, " ", "0177" + 0'` gives `127 177`;
`python3.12 -c '.print(0177)'` is a `SyntaxError` ("leading zeros in decimal integer literals
are not permitted"); `echo '0177' | gp -q` gives `177`; Java gives `127`, Rust `177`, Raku `177` with a
warning. The braces make every number in a base findable by a search.

## 9. A strict `bool`

`True` and `False` are values of a type of their own, shown so. A `bool` is no
number: arithmetic on it is an `error`, `u1(b)` is 0 or 1 (a native `u1`: `uint(b)` would be far too wide), and a count of the elements that
pass a test is `#[x |x <- L, x > 3]`. It is not compared with a number (`True == 1` and `True < 2` are an `error`, `True === 1` is `False`), and it is no index (`v[True]` is an `error`). A condition takes any value (lax conditions, the default): `0`, `""`, `[]` and an empty record are false, so gp's
`if(n%2, …)` is `if(n % 2, …)` in rud1 too, and `0 == v` is written `!v`; a literal condition is a compile error, `while(1, …)` is `while(True, …)`. rud1 tests emptiness where gp tests zeroness: `if([0, 0], …)` takes its first branch. Under `-p.bool.mode=strict` a condition takes a `bool` only.

```text
[rud1] [uint(u1(True)) + 1, #[x |x <- [1, 5, 7], x > 3]]  \\> [2,2]
[rud1] True < 2  \\> 1:1 error 'True < 2': a bool and a uint are not compared ('===' tells whether two values are the same)
[rud1] [10, 20][u1(True)]  \\> 20
```

`python3.12 -c '.print(True == 1, [10, 20][True])'` prints `True 20`; Rust and Java refuse
`True + True` when compiled.

Reason: what comes with the language is strict where it can be; a coder's
type may allow more.

## 10. `==` compares values, `===` asks whether they are the same

`==` promotes numbers as arithmetic does and compares two dictionaries by key, whatever their order; a dictionary and a list without keys are never equal, as the keys are data too. `===`
is identity: numbers by value whatever their kind, names included. Values of
different families are an `error` under `==` and plainly not identical under `===`; a
`str` and a number are not compared, an operator never converts: `"1" == 1` is a compile error naming the read, `num("1") == 1`.

```text
[rud1] [1 == 1.0, 1 === 1.0, 0.5 == 1/2, 4/2 === 2]  \\> [True,True,True,True]
[rud1] [[x: 1] == [1], [x: 1] === [1]]  \\> [False,False]
[rud1] num("1") == 1  \\> True
[rud1] "1" === 1  \\> False
```

Reason: `===` is gp's identity; `==` promotes because otherwise `0.1 - 1/10 == 0` and
`0.1 == 1/10` would disagree. The `error`: `==` is for values of one family.
A float and a rational of one value are the same number, so `0.1 === 1/10` is `True` (`0.1` is
exact, section 5).

## 11. Comparisons chain, in one direction

`a < b <= c` means `a < b` and `b <= c`, with `b` evaluated once. A chain mixes `<`, `<=`,
`==` or `>`, `>=`, `==`, never both directions; `!=`, `!==` and `<=>` do not chain.

```text
[rud1] [1 < 2 < 3, 3 > 2 > 1, 1 <= 1 < 2]  \\> [True,True,True]
[rud1] 1 < 3 > 2  \\> 1:7 error comparison chain mixes '<' and '>'
[rud1] 1 < 2 != 3  \\> 1:7 error '!=' doesn't chain
```

`echo '3 > 2 > 1' | gp -q` gives `0` (the result of `3 > 2` against 1);
`python3.12 -c '.print(1 < 3 > 2)'` prints `True`; Perl chains since 5.32, also
in both directions: `perl -e 'print 1 < 3 > 2'` prints `1`. C++ compares a `bool`
with the third operand, and clang 21 refuses `3 > 2 > 1` by default (`-Wparentheses`);
rustc refuses a chain ("comparison operators cannot be chained''), javac a `boolean` against a
number, GHC `1 < 2 < 3` ("cannot mix''); Raku and Julia chain, as Perl, in both directions.

## 12. Errors are states of a value, not exceptions

A result is a value, or a state with an origin. What is evaluated and has nothing to give, `max([])`, an
`if` not taken, is the value `null`: it is bound and passed, and to compute with it is an `error`. `error` is hard: it ends each sequence, loop and
call around it, up to the nearest `guard(x, h)`, which gives `h` in its place. Each call
that an `error` ends is added to its stack. There is no `throw` and no `try`. A
state is no value: it has no literal and no `==`.

```text
[rud1]
my
( half(n)= if(0 == n % 2, n // 2, error("odd"))
, twice_half(n)= 2 * half(n)
);
say(guard(twice_half(7), -1));
my(r= max([]));
say(r === null);
my(!any= twice_half(7));
say("not reached")
```

Output:

```text
-1
True
```

Standard error:

```text
we exited <error("odd [E065208]")> at 2:35
  in (half at 3:22, twice_half at 8:10)
```

A program whose last value is not defined ends with such a message and exit status 1.

Reason: a failure stops what builds on it. A
full disk is the case: `write(f, d); say("saved")` must not say "saved". It is the behaviour of
exceptions done with values: `guard` is the catch, a `defer` the cleanup.
The stopping is proved in Lean per evaluation step. To come: `state(x)`,
`origin(x)`. A run-time error of an
operator says why (`1/0` is `error(1̈ / 0: division by zero)̈`); a `uint` below 0
(section 6) says it with its two numbers.

## 13. Positions count from 0, a literal negative one from the end

Lists are indexed from 0; a literal `-N` means `#__ - N`, where `__` is the list being
indexed, so `v[-1]` is the last element; a computed position below 0 is an `error`, not the
end of the list as in Python; several indices gather. A position
out of range is an `error`, reading as well as storing.

```text
[rud1] my(v= [10, 20, 30, 40]); [v[0], v[-1], v[0, -1]]  \\> [10,40, [10,40]]
[rud1] [10, 20, 30][3]  \\> 1:1 error [10, 20, 30][3]: index 3 is outside 0 .. 2, known when compiled [E0dc916]
```

It departs from gp: `echo '[10, 20, 30][1]' | gp -q` gives `10`. To come: a 1-based
list type for translated gp code, `vector`.

## 14. Ranges hold both ends, take a step after `;`, and splice

`[a..b]` runs from `a` to `b`, both included; one that runs backwards is empty when its bounds are known only at run time, and a compile error that names `[,]` and the step `-=1` when they are known when compiled. A step follows a `;`
and is an update, done until the end is passed: `[1..9;+=2]`, `[10..1;-=3]`, `[1..100;*=2]`. A range among the other elements of a list is
spliced in when it stands in parentheses, so `[1, (3..9)]` is 1, then 3 to 9; a bare `[1, 3..9]`, which a reader of gp takes for the odd numbers, is a compile error that names the stepped form. The same forms work
as an index; a stepped range stands alone in its brackets.

```text
[rud1] [[1..4], [4..1; -=1], [1, (3..5), 9]]  \\> [[1,2,3,4], [4,3,2,1], [1,3,4,5,9]]
[rud1] [[1..9;+=2], [10..1;-=3]]  \\> [[1,3,5,7,9], [10,7,4,1]]
[rud1] my(v= [10, 20, 30, 40, 50]); [v[1..3], v[4..0;-=2]]  \\> [[20,30,40], [50,30,10]]
```

`python3.12 -c '.print(list(range(1, 4)))'` prints `[1, 2, 3]`.

Reason: the step mimics gp's `forstep`, and says what it does in one glance, where a second element
(`[7, 5..0]`) has to be explained. The splice is the rule of an index too (`v[1, 3..5]`).

## 15. Lists and comprehensions are lazy

A range and a comprehension `[e |x <- L, filter, …]` give their elements when asked, so a
list may be endless (`oo` as a bound).

```text
[rud1] [x^2 |x <- [1..oo], 0 == x % 3][0..3]  \\> [9,36,81,144]
```

gp's comprehensions are eager. In rud1 an element is computed once, at the first ask,
then kept; `my(L= [._mark(x) x <- [1..3]]); [L[2], L[2], L[2]]` under `rud1 -p.mark.fd=2`
writes one mark line.

## 16. An operator is a function with a name

A binary operator has the name `_op_`, one token without spaces, and the name is its
function as a value. The names are sealed: a script can't rebind `_+_`.

```text
[rud1] [fold([1..10], _+_), _*_(6, 7), scan([3, 1, 2], _+_)]  \\> [55,42, [3,4,6]]
[rud1] my(_+_= 5); 1  \\> 1:4 error '_+_': names starting with '_' belong to the language
```

Reason: operators are calls of internal names; the names `_+_` are those of gp's library, libpari (gp's own syntax has no such form).
The spec's example of what sealing prevents: `_+_` rebound to a concatenation. The
binary names and the prefix names (`-_`, `#_`) are values; operators declared by
a module are to come.

## 17. `_1` is an argument of the function around it

Where a function is asked for, `_1`, `_2`, … make one of what is written there, of as many parameters
as the highest number: `apply(L, h(_1) + 1)` is `apply(L, x -> h(x) + 1)`. Elsewhere `_1` belongs to what stands
around it, a method, a caster, a walk. `^_1` is the `_1` one function further out, as in the second line, where
`^_1` is the item of the outer list. Scala's `List(1, 2, 3).map(_ * 10)` gives
`List(10, 20, 30)`, Elixir's `Enum.map([1,2,3], &(&1 * 10))` gives `[10, 20, 30]`.

```text
[rud1] [sum([1..10], _1^2), fold([1, 2, 3], _1 + 2 * _2)]  \\> [385,11]
[rud1] my(h(n)= n * 10); [apply([2, 3], h(_1) + 1), [[^_1 * _1 |[1, 2]] |[3, 4]]]  \\> [[21,31], [[3,6], [4,8]]]
```

Where a name reads better, the arrow gives one: `d -> h(d) + 1`. The handler of
`guard` is the exception: `_1` there is the failed result itself (`guard(v[i], str(_1))`).

Reason: rud1 is to be as short as gp, whose iterator forms
(`sum(i=1, 10, i^2)`) win otherwise; and the place tells, so `h(_1) + 1` means what it looks like.

## 18. Rest parameters, spreads, named arguments

One parameter, anywhere in the list, may collect the arguments the others leave: `@v`.
An argument `@L` spreads a list into a call. Every parameter can be given by name
(`z: 9`); the names bind first, then the unnamed arguments fill what is left.

```text
[rud1]
my(f(a, @v, z= 0)= [a, v, z]);
[f(1), f(1, 2, 3), f(1, 2, z: 9), f(@[4, 5])]  \\> [[1, [],0], [1, [2,3],0], [1, [2],9], [4, [5],0]]
```

The binding is resolved when the program is compiled, wherever the callee is known (section
4). A rest takes unnamed arguments only, so a mistyped name is reported, never absorbed;
there is no options bag. To come: binding by type (`sort(cmp, L)`
accepted with a warning that names the order).

## 19. `defer`

`defer(s)` runs `s` when the enclosing block ends, however it ends, also by an `error`. A
block is a `{…}`, the body of a function, or a loop; a `defer` in a loop body runs at the end of each round. Several
run newest first.

```text
[rud1]
{ defer(say("closed")); say("work"); 5 }
```

Output:

```text
work
closed
5
```

A deferred function is called with the block's result, however the block ended; at an
`exit` it gets `null`.

```text
[rud1] my(note(r)= sayf("result %s", r)); { defer(note); 5 }  \\> result 5, then 5
[rud1] { defer((r) -> sayf("got %s", r)); exit(3) }  \\> got null
```

Reason (spec): a block is entered one way, at its top; "`defer` exists because there are
many ways out".

## 20. Long names are the names; short ones come from a module

The names of the language are full words, taken from the standards where they have them
(the Unicode Standard's toUppercase is `str.[case: upper]`). A function that makes a text
has `str.` in front; `to_` marks a new value, `is_` a question.

```text
[rud1] [str.[case: upper]("abc"), max([]) === null]  \\> ["ABC",True]
[rud1] str.uc("abc")  \\> 1:1 error no function 'str.uc'
[rud1] my(.alias isdef= is_defined); my(line= str(stdin)); isdef(line)  \\> False
```

Reason: the long names are the main ones, the ones that the normalized form of a script has;
short ones, for who comes from Perl, are a module's to bring. The case of a text is an option of its cast, `str.[case: upper](s)`. A script gives its own short names with `my(.alias …)`, as in
the last line, a dotted one too (`my(.alias uc= str.[case: upper]); str.uc("abc")` is `"ABC"`).

## 21. A `str` is characters; `[byte]` is another type; `s[i]` is a character

A `str` is always well-formed UTF-8, and its length counts characters as Unicode defines
them, the extended grapheme clusters (UAX \#29): `é` written as `e` and a combining accent, a flag,
an emoji with its skin tone each count one. `[byte]` is raw, with
its own literal `b"…"`. `s[i]` is a character, a `str`, and a slice `s[a..b]` takes characters and is a `str`,
to read and to assign; the code points are `codepoint(s)`; `b[i]` of a `[byte]` is one byte, a number, so a `str` and a
`[byte]` act as lists of their elements, `max` and `sort` included (`sum` of the bytes).
Text is joined with `~`; `+` is never defined for it, and no text turns into a number by
itself (`uint("42")`, `str(42)`; `codepoint("42")` is the code points `[52,50]`). A `str` is never normalized unasked.

```text
[rud1] [#"hé", #b"h\x{c3}\x{a9}"]  \\> [2,3]
[rud1] [codepoint("hé"), grapheme("hé")]  \\> [[\x{68},\x{e9}], ["h","é"]]
[rud1] ["héllo"[1], "héllo"[1..2], b"abc"[1]]  \\> ["é","él",\x{62}]

[rud1] "abc" + "def"  \\> 1:1 error "abc" + "def": no '+' for a str and a str, known when compiled [E0dc916]
```

`perl -e 'print length("hé")'` and `echo '#"hé"' | gp -q` give `3`;
`python3.12 -c '.print(len("hé"))'` gives `2`. Rust's `"hé".len()` is `3`, its
`.chars().count()` `2`, `s[0]` is a compile error, and a slice counts bytes: `&s[0..3]` of
`"héllo"` is `hé`, `&s[1..2]` panics inside the `é`; Python's `"héllo"[1:3]` is `él`; Java's `length()` counts UTF-16
units, 2 for one code point above FFFF.

Reason: for `s[i]` the spec gives the rule only; for `+` it names the trap of one operator
that adds and joins. A `[byte]` has the literal,
`#`, the index, `~`, the comparisons and `str(b)`, the checked way to a `str`; `[byte](s)` is the way back (`[byte]("é")` is `b"\x{c3}\x{a9}"`).
A `str` joined with a `[byte]` is an error, when compiled where the two are known.

## 22. Case mapping is the Unicode Standard's full one

`str.[case: upper]`, `str.[case: lower]` and `str.[case: fold]` use the full mappings of the
Standard (data of Unicode 18.0.0): a result can be longer than its input, and lowercasing
follows Final_Sigma. No language or locale setting changes a result.

```text
[rud1] [str.[case: upper]("straße"), str.[case: lower]("ΟΔΟΣ")]  \\> ["STRASSE","οδος"]
```

`perl -CS -Mutf8 -e 'print lc("ΟΔΟΣ")'` gives `οδοσ`;
`python3.12 -c '.print("ΟΔΟΣ".lower())'` gives `οδος`. Rust's `to_lowercase` gives
`σας` for `ΣΑΣ`, and Java's too with `Locale.ROOT`; Java's result depends on the locale
(`"I"` lowercases to `ı` in Turkish).

Reason: a simple uppercase leaves `straße` as `STRAßE`, "so a
lookup of an uppercased key misses"; without Final_Sigma "every Greek word ending in sigma
is misspelled". The price: lowercasing does not work piece by piece.
To come: `str.[case: title]` of a whole text (an `error` that says so), the rules of a
language.

## 23. A byte escape has braces

A byte is `\x{89}` in hex, `\o{211}` in octal or `\b{10001001}` in binary, and values are
shown the same way. `\x89` without braces is a compile error. `\0` to `\7` are one digit
each, and a digit right after one is a compile error too (`"\012"`).

```text
[rud1] b"\x{89}PNG" ~ b"\o{15}\b{00001010}"  \\> b"\x{89}PNG\x{0d}\x{0a}"
[rud1] b"\x89PNG"  \\> 1:1 error \x needs braces: \x{...}
[rud1] [b"\x{0}", b"\0", b"\o{0}", b"\b{0}"]  \\> [b"\x{00}",b"\x{00}",b"\x{00}",b"\x{00}"]
```

`perl -e 'print "\012" eq "\n" ? "LF" : "other"'` prints `LF`. Java has no `\x` ("illegal escape character''); Rust refuses
`"\x89"` in a string ("out of range hex escape'') and writes `\u{89}` with braces.

Reason: braces balance,
which a `t{…}` literal needs (section 25). `"\012"` would be three bytes here and is one
byte elsewhere, so it is refused.

## 24. Reading changes nothing

A read gives what came: no line end taken off, no CR dropped, no signature removed, nothing
substituted. `str(stdin)` gives the text up to and including the next LF, `<eod>` at the
end of input, and an `error` for a piece that is not well-formed UTF-8.

```text
[rud1]
my(a= str(stdin), b= str(stdin), c= str(stdin)); [a, b, is_defined(c)]
```

Run as `printf 'quit\r\nlast' | rud1 file.rud`. Output:

```text
["quit\u{0d}\u{0a}","last",False]
```

With the bytes `quit` CR LF in a file `f.txt`,
`python3.12 -c '.print(repr(open("f.txt").readline()))'` prints `'quit\n'`.

Reason: whether data is changed is for the user to
decide. It departs, knowingly, from the Unicode Standard's recommendation to treat CR, LF,
CRLF and NEL alike on input.

## 25. A template is a checked literal

`unpack` reads bytes by a template: Perl's `pack` codes, extended with sets, repeats,
alternatives and named patterns. A template is a literal `t{…}`, a value of its own type
and no `str`. It is parsed when the program is compiled, so a wrong template is a compile
error. The check goes beyond syntax: two variants of a `|` that can read the same text are
refused, with the shortest such text in the message; `||` ("or else") lets the first win.

```text
[rud1] unpack(b"\x{89}PNG\x{00}\x{10}", t{magic:a4 w:n})  \\> [magic:b"\x{89}PNG",w:16]
[rud1] unpack(b"A", t{n a[=k]})  \\> 1:14 error template 1:5: the count =k is not named before its use
```

```text
[rud1]
unpack(b"15", t{%[0..9A..Fa..f]+ | %[0..9]+})
```

Output:

```text
```

Standard error:

```text
1:15 error template 1:1: variants 1 and 2 can read the same text, "1": make one of them narrower, or write '||' where the first is to win
```

Reason: a template in a cooked `"…"` would be unreadable (`a["\n"]` becomes
`"a[\"\\n\"]"`), hence the raw literal; the check on variants has to hold for every input,
as a search over short texts would leave a silent hole. `unpack(t)` reads standard input the same way, and `pack` writes by a template.

## 26. `unpack` gives back in linear time

A `|` takes the variant that reads furthest, not the
first listed. A repeat takes what it can, and gives back what it took too much where the rest
could not be read otherwise. The ways to read stand in one order, and the first that fits is the
answer, however far the reader had to look for it. The template has to cover
the data: bytes left over are an `error`, unless it ends in `x*`, which takes them.

```text
[rud1] unpack(b"foot", t{"foo" | "foot"})  \\> [b"foot"]
[rud1] unpack(b"AB", t{C x*})  \\> [65,b"B"]
```

```text
[rud1]
unpack(b"abz", t{%[a..z]* "z"})
```

Output:

```text
[b"ab",b"z"]
```

In Perl: `perl -e '"foot" =~ /foo|foot/; print $&'` gives `foo`;
`perl -e 'print unpack("AB", "C")'` gives `65`, the `B` ignored;
`perl -e 'print "abz" =~ /^[a-z]*z$/ ? "match" : "no match"'` gives `match`.

Reason: a reader that tries variants pays double per nesting level. rud1 gives back without trying: each item is
looked at once at each byte, so the time grows as the data, where the time of Perl's
`/^a*a*a*[bc]/` on n letters a grows as the cube of n (0.6 seconds at 800). Where a bound of the engine is reached, the error names the bound and does not blame the data.

## 27. No silent limits

A first principle, and one of the reasons why
Lean 4 is a host language of rud1: it catches such things. Its first rule: a text is a finished value, so a cast or a
format whose text can be endless (a rational in decimal: `1/9`) is refused when compiled
unless the call gives a limit; by the type, not by the value. That refusal is to come.

A value dropped without a word
is an `error`, and where the lengths are written in the code a compile error:

```text
[rud1] my.mut(a, b); [a, b]= [1, 2, 3]; [a, b]  \\> 1:23 error destructuring [a, b]: 3 values for 2 names
[rud1] my.mut(v= [0, 0, 0]); v[0, 1]= [5, 6, 7]; v  \\> 1:32 error scatter assignment: 3 values for 2 positions
```

A silent limit is a value dropped, an argument ignored, a digit cut.

## 28. Every message has an id; `--explain` tells the ways out

A message with more than one way out ends with an id, `E0` and five hex digits of the SHA-256
of a seed and its dotted name (a warning: `W0`, by a seed of its own), so a changed text keeps its id.
`rud1 --explain ID` prints the explanation, written beside the code that raises the message;
a policy names a warning by its id or its dotted name.

```text
[rud1] t{[t{=n:C}, t{=n:C}]}  \\> 1:1 error a template of parts: both parts name n [E05ff5c]
```

`rud1 --explain E05ff5c` starts with `E05ff5c template.parts.same_name` and lists the ways
out. Rust has the same idea (`rustc --explain E0308`), its ids from a counter.
Reason (spec, principles): ids come from their origin, so they are predictable, and no counter has to be shared.

## 29. Types are settled when compiled

Every type is known before the program runs. A parameter without a type word is `auto`, an
interface: the compiler makes the function's code for the argument types of each call, as C++
does for a template and Julia for a method. A value's type is looked at when the program runs
only where the source can't tell it: an element of a mixed list read by a computed index, the
result of `unpack`, and `str`, `say` or `==` on those. Python, Perl and gp settle types
as they run. Reason (spec, principles): whatever can be solved at compile time is. The checks of declared types run (section 4); the code made for each call is to come.

## 30. Sub-types: nothing is fitted without a word

A refinement (`type Pct = uint {0..100}`), a nominal type (`type Id = new sint`, no cast
either way), which keeps only `==`, `===` and its two conversions, `OrderId(12)` in and `sint(o)` out: an id is a label, it takes no arithmetic, and `UserId(7) === OrderId(7)` is `False` (a measure is a quantity with a unit instead) and an extension (the parent's value and more: a `template` is its text and its
tree). A sub-type stands for its parent only where its declaration says so; nothing is inherited
by default, and the slot's type picks the operation. Haskell's `newtype` and Rust's
newtypes are the second; Java's subclasses fit their parent
always. Reason: what comes with the language is strict where it can be; a coder can make a lax
variant. `Pct(150)` is an `error`, a slot `Pct p` checks each
value. To come: a `Pct` is refused where a `uint` is wanted.

## 31. Floats of infinite precision; a type picks its overflow

The default float has no fixed precision, as `uint` has no fixed size; a native `f64` or
`s64` is there for whoever asks for it. A type declares what overflow gives: `sat`, `wrap`
or `oo`, and the state is always `overflow`. C++, Java, Perl and Python compute in binary64,
Rust and C++ in fixed widths unless asked; Rust names the wrap per operation
(`wrapping_sub`). Reason: types are by default of infinite
precision (section 5). To come: the overflow a type declares.

## 32. A type has a number of values

`#bool()` is 2. A collection, a "multi'', has an index type: indexed by its order it is an
array, by its value a map; an array only where the type's values can be counted from a first
one. The declaration picks, else the compiler infers it from what the code does. Lua has one
table for both. To come: the form that the compiler infers.

## 33. An approximation is a state: `apx`

A value that was rounded (a float that rounds, a result of a foreign library) carries the state
`apx`, shown with it (`0.333… <apx>`), and passes it to every value made from it. A
binding module removes it by declared rules, for libpari by the type of a result or by a
predicate over the call (gp's `ispseudoprime(x, {flag})`: a 0 is exact, a 1 stays `apx`).
C++, Java, Perl, Python and gp say nothing. All of this is to come.

## 34. `async` is dataflow: `pending`

A task that was started (`t._run()`) gives the state `pending`; an operation on a `pending` value gives
`pending`, and the program waits only at `await`, at a read or a write, and at a condition.
async/await asks for an `await` at
each use. The state is to come; tasks run.

## 35. Capabilities are bindings

The top level holds `stdout`, `fs`, `net` and the other root capabilities as ordinary
names. A module is evaluated without them and sees only what it is handed, so a module given none
is provably pure. A WASI module sees only the directories its host grants: a C program built by
`zig cc -target wasm32-wasi` that opens `data/a.txt` gets "No such file or directory'' under
`wasmtime run`, and reads the file under `wasmtime run --dir=.`. In C++, Rust, Java, Perl,
Python and gp any code may open a file. What a module gets is written where it is used, `use.[grant: [fs]](fs.tree)`; the root capabilities at the top level run, the proof is to come.

## 36. A module is accepted by a proof

`my(s= use(sort, Sorting))` accepts the module only if its stored proof checks against the
specification `Sorting`, chosen by the importer (the result sorted and a permutation). The
checker is the Lean kernel, against rud1's semantics in Lean. None of the languages named here
does it at an import. Reason: "no unit
tests needed''; the price, a proof covers only what the specification says. This is to come.

## 37. Regions and taint

A region, `SOx_( … )_SOx`, runs only while its conditions hold. A value made in it is
tainted, also through control flow (`if(t > 100, 1, 0)`), and goes only to a sink that
accepts the taint; the compiler infers it where it can, else the value carries it as a state. The
names (`SOx`, `PI`) are the coder's. Perl's `-T` taints input only and lets a regex
clean it; Reason (spec, §10): what a
run-time design for Perl (Hounding) catches late, rud1 is to refuse when compiled. This is to come.

## 38. Code as data without eval

A `sym` parameter gets the expression with the caller's names; `'(a + b*2)` is an
`expr`. There is no `eval`, of a text or of an `expr`, and no macro language: the
compiler folds every call whose inputs are known, also one that returns an `expr`. Zig's `comptime` folds; Perl and Python have `eval`, Rust
has macros. Reason: static analysis covers the code fully. `sym` parameters run; the `expr` is to come.

## 39. Parallel without locks

Pure functions over a fixed tree order, so a sum of floats gives the same result on any number of threads.
Shared data is immutable and a `my.mut` name can't cross threads: no locks in a coder's code.
Rust keeps a mutable value on one thread too; C++, Java and Python leave the locks and the order
to the coder. `task(…)` and `t._await()` run; `parfor` is to come.

## 40. A module is a value

`use` runs when the program is compiled and gives the module, a list of named fields; a
module that ends in `null` or `False` is refused, Perl's rule without its truthiness. A module
can't reach `__MAIN__`; there is no `our`, no `local`, no `CORE::GLOBAL`.
`CORE.say` is the language's `say`, as Perl's `CORE::say`. Python's modules are objects
that any code can change. Modules run; `CORE.say` is to come.

## 41. Safe by default

The executable does only safe, dry-run things unless a flag allows more, `-w=1`. No language above has
such a default. Reason: the coder decides when a program may act.

## 42. rud1 is its own reference

To come: the reference implementation is written in rud1. A build asks its host which parts it has
ported, prefers those for speed, and checks each port against the rud1 one on generated data.
C++, Rust and Java have a standard, or a compiler, as the reference.
Today's reference is `rud1_by_lean`.

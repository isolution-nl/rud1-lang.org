# What is special in rud1

<small>(v0.5.80bd; released: 0.5.80az)</small>

*This document speaks from the future: it shows rud1 as of its first fully operating
release, `v2.0.0`. Its examples run today too; the document "What is to come"
lists what does not.*

The special cases of rud1: what it does where a coder may expect something else, why, and, for those
that feel weird at first, what makes them right; each with the smallest case. Most
entries are about the template language of `unpack` and `pack` (spec §5d). "Run"
marks a counterpart in another language that is run: in Perl 5.38.2 and 5.44.0 and gp 2.15.4
and 2.19.0, with the same results; other languages and versions are named where
they are used.

## From Perl's regex to a template

A backslash letter that stands outside a quote in Perl is `&` and the same letter here. A
backslash form exists only inside a quote or a set.

| Perl | rud1 | Mind |
|---|---|---|
| `\d \D \s \S \w \W` | `&d &D &s &S &w &W` | ASCII only, always (Perl: 680 digits without `/a` at Unicode 15.0.0, 770 at 17.0.0; run) |
| `unpack "A3", $s` on a decoded string | `unpack(s, t{a3})` on a `str` | three clusters, not code points: `"cafe\u{301}s"` gives `"caf"`, then `a*` `"és"`; a set or `&d` compares a cluster exactly, as `re"…"` does (`%[a..z]` misses é), and by its base in NFD only inside `(?b: … )` (`(?b: %[a..z])` takes é both ways, `(?b: &d)` the keycap 3); values are `str` |
| `pack "A5", $s` on a decoded string | `pack(["é"], t{A5})` | five characters, one and four blanks, as UTF-8: six bytes; so it reads back as it was. By bytes where the list holds a `[byte]` that is no text, or the template has more than text in it |
| `\h \H \v \V` | `&h &H &v &V` | ASCII only (entry 8) |
| `\N` | `&N` | any byte but LF |
| `\N{name}` | `\N{name}` | inside a quote or a set; a character by its name |
| `\R` | `&R` | CR LF as two bytes, or one of `&v` |
| `\b \B` | `&b &B` | the edges of the data count as non-word, and so do the edges of a sized group |
| `\b{wb}` and kin | none | not `&b{…}`; `\b{…}` in a quote is a byte in binary (entry 22) |
| `\K` | `&K` | the result shows a count, not the bytes (entry 17) |
| `\X` | `&X` | |
| `\p{…} \P{…}` | the same | inside a set, within `(?u: … )` only; General_Category only, the name exact (entries 41, 42) |
| `[[:alpha:]]` | `&alpha` | 14 POSIX names; inside a set too: `%[&alpha _]`; not `%[[:alpha:]]` (entry 59) |
| `[^()]` | `%[^\(\)]` | punctuation is escaped, or in an inner bracket (entry 6) |
| `[a-f 0-9]` under `/xx` | `%[a..f 0..9]` | blanks ignored (entry 4) |
| `x* x+ x?` | the same | never give back: Perl's `x*+ x++ x?+` (entry 9) |
| `x{2,5}` | `x[2..5]` | `[..5]`, `[2..]`, `[3]` |
| `a\|b` | `a \| b` | the longest wins; a tie is a compile error, let through it goes to the first listed (entries 1, 2) |
| `(?>a\|b)` | `a \|\| b` | "or else": `b` only when `a` can't be read |
| `(?i: … )` `(?= … )` `(?! … )` | the same | `(?i: … )` takes no repeat and no name (entry 39); a look-ahead keeps its names (entry 40) |
| `(*COMMIT)` `(*FAIL:msg)` | `(*commit)` `(*fail: "msg")` | |
| `\g{name}` | `"\g{name}"` | in a quote; the bytes of an earlier field |
| `(?(cond) … )` | `??[…]` at the head of a variant | a test on counts read earlier |
| `(?{ … })` | hooks | |
| `\A`, `(?m)^` | `&front`, `&front.line` | |
| `\z \Z \G`, look-behind | none | |
| `/x` | always | white space and `#` comments are free outside quotes |

## From Perl's regex to `re"…"`

A `str` is clusters (spec §5): `re"…"` reads clusters, never code points, and matches as
`==` does, in NFC. X: it matches; Perl 5.44.0 under `use v5.36`, run.

| Pattern | Subject | Perl | rud1 | Mind |
|---|---|---|---|---|
| `^.$` | `"e\u{301}"` (é) | | X | clusters, never code points: `.` takes é whole (Perl's `\X`) |
| `\w` | `"é"` | X | X | `\d`, `\w`, `\s`, `\h`, `\v` and a set take a cluster by its base character, its first code point in NFD, any script |
| `\d` | `"\u{663}"` | X | X | a decimal digit of any script (Nd) |
| `[a-z]`, rud1 `[a..z]` | `"e\u{301}"` | X | X | Perl takes the `e` alone; rud1 the whole cluster, its base in NFD `e` |
| `[a-z]`, rud1 `[a..z]` | `"\u{E9}"` (é) | | X | both spellings alike: the base is the first code point in NFD; `[à..ÿ]` takes both too |
| `[a-z]` | `"-"` | | | an error that names `..`: a range is `[a..z]`, as rud1's `[1 .. 6]`; a `-` only as `\-`; a lone `.` a member |
| `\d` | `"3\u{FE0F}\u{20E3}"` (keycap 3) | X | X | by its base `3`; the whole keycap is the match |
| `[[:digit:]]` | the same | X | | a POSIX class takes exactly one ASCII character |
| `\h` | `"\u{A0}"` | X | X | `\h` and `\v` are classes, White_Space's two parts; on `[byte]` the classes are ASCII only |
| `[]a]` | `"]"` | X | | an error: a `]` or `[` in a set only escaped, `[\]a]` |
| `(?[ [a-z] - [aeiou] ])`, rud1 `[[a..z] - [aeiou]]` | `"e"` | | | set operations inside `[…]`: `-` difference, `&` intersection, `+` union; operands a set, `[:name:]` or a class escape; plain members only inside a nested set, `[\w - [_]]` |
| `(?[ \w - \d & [:ascii:] ])`, rud1 `[\w - \d & [:ascii:]]` | `"a"` | X | | Perl's `&` binds closer; rud1 takes one kind of operator per level, the mix an error that says to nest: `[[\w - \d] & [:ascii:]]` |
| `[\w+]` | `"+"` | X | X | an operator next to no operand is a member |
| `[a-f 0-9]`, rud1 `[a..f 0..9]` | `" "` | X | | a bare blank in a set is no member, ignored as in `%[…]`, with a warning; a space is `\ ` or `\x{20}`; `-p.warning.regex.allow_blank_in_set=1` allows it |
| `a b` | `"a b"` | X | | white space outside a set is layout, and `#` begins a comment to the end of its line: Perl's `/x`, always on. A space is `\ `, a `#` is `\#`. Why: a pattern is read more often than written |
| `a b` | `"ab"` | | X | the same; `re" "` alone is an error, `re"\ "` one space |
| `\w+` | `"cafe\u{301}s"` | X | X | the whole word: Perl its 6 code points, rud1 its 5 clusters |
| `\p{L}+` | the same | X | X | Perl `"cafe"`; rud1 `"cafés"` |
| `é` | `"e\u{301}"` | | X | NFC, as `==` |
| `A` | `"\u{FF21}"` | | | no compatibility: `NFKC(s)` first |
| `2` | `"²"` | | | the same |
| `Á` | `"\u{FF21}\u{301}"` | | | `NF1C(s)` first (`"Á"`), which keeps `"\u{FF21}"` and `"²"` |

The code points each class takes on a `str` (`scripts/check_regex_classes.rud`, UCD 18.0.0):

| Class | Code points |
|---|---|
| `\d` | 700+ (decimal digits, Nd) |
| `[0..9]`, `[[:digit:]]` | 10 |
| `\s` | 20+ (White_Space) |
| `\h` | 10+ |
| `\v` | 7 (U+000A LF, U+000B VT, U+000C FF, U+000D CR, U+0085 NEL, U+2028 LINE SEPARATOR, U+2029 PARAGRAPH SEPARATOR) |
| `\w` | 100k+ (letters, decimal digits, `_`) |
| `[[:alpha:]]` | 52 (0x41..0x5a, 0x61..0x7a) |
| `[[:alnum:]]` | 62 (0x30..0x39, 0x41..0x5a, 0x61..0x7a) |
| `[[:ascii:]]` | 128 (0x00..0x7f) |
| `[[:blank:]]` | 2 (0x09, 0x20) |
| `[[:cntrl:]]` | 33 (0x00..0x1f, 0x7f) |
| `[[:digit:]]` | 10 (0x30..0x39) |
| `[[:graph:]]` | 94 (0x21..0x7e) |
| `[[:lower:]]` | 26 (0x61..0x7a) |
| `[[:print:]]` | 95 (0x20..0x7e) |
| `[[:punct:]]` | 32 (0x21..0x2f, 0x3a..0x40, 0x5b..0x60, 0x7b..0x7e) |
| `[[:space:]]` | 6 (0x09..0x0d, 0x20) |
| `[[:upper:]]` | 26 (0x41..0x5a) |
| `[[:word:]]` | 63 (0x30..0x39, 0x41..0x5a, 0x5f, 0x61..0x7a) |
| `[[:xdigit:]]` | 22 (0x30..0x39, 0x41..0x46, 0x61..0x66) |

After a match Perl fills variables, which the next match fills anew. Here a match is a value, `my(m= match(s, re));`, and keeps what it says:

| Perl | rud1 | Mind |
|---|---|---|
| `if ($s =~ /…/)` | `if(match(s, re"…"), …)` | |
| `my ($a, $b) = $s =~ /…/` | `my([a, b]= match(s, re"…"));` | on a miss both are `null` |
| `$1`, `$2` | `m._1`, `m._2` | the text in an operator: `m._1.text` |
| `$+{left}` | `m[left:].v` | any name, `pos` too |
| `$&` | `s[m.pos .. # - 1][<m.len]` | a match keeps no text |
| `$``, `$'` \| `s[<m.pos]`, `s[m.pos + m.len .. # - 1]` | |
| `$-[0]`, `$+[0]` | `m.pos`, `m.pos + m.len` | |
| `$-[1]`, `$+[1]` | `m._1.pos`, `m._1.pos + m._1.len` | |
| `$#+` | `#m` | the groups of the pattern, on a miss too |
| `defined $2` | `m._2 !== null` | or `ifnull(m._2, "none")` |
| `my @w = $s =~ /(\w+)/g` | `splitw(s)`, `split(s, re"…")` | or a pattern that repeats: its capture is the list of its rounds |
| `while ($s =~ /…/g)` | `subst(s, re"…", (m) -> …)` | or `unpack` by a template that repeats |

## Templates: reading

1.  **Two variants of a `|` can read the same bytes.** With `&hex ::= %[0..9A..Fa..f]+ ;` and
    `&dec ::= %[0..9]+ ;`, the bytes `15` are read by both variants of `&hex | &dec`. Three
    guards: while ranking is strict (the default) such a `|` is a compile error that shows
    the shortest text both read (`1`: "variants 1 and 2 can read the same text, "1""); let
    through, a tie goes to the first listed; and `pack` reads back what it wrote. With
    ranking lax the first listed wins silently: the decimal 15 is written as `15` and read as
    hex. Write `||` where one variant is meant to win (`&hex || &dec` reads `15` as
    `[b"15"]`). Only `policy.ranking` 2 lets a tie through the compiler, and only the code asks for it:
    `template(t{…}, ranking: 2)` takes the `|`. From outside a setting
    only goes toward strict: `-p.ranking=lax` is an error that names that form, `-p.ranking=strict` binds the code (`template(t, ranking: 2)` then a compile error), and a
    template's header can't ask for it ("policy.ranking comes from outside a template").
2.  **`|` takes the longest variant; Perl's takes the first listed.** `"foo" | "foot"` on
    `foot` reads `foot`: `unpack(b"foot", t{"foo" | "foot"})` is `[b"foot"]`. Perl's
    `foo|foot` on `barefoot` gives `foo` (run). The compile-time checks go by the same rule.
3.  **`X??[e]` is `X`, then a test.** In Perl `X??` is the non-greedy optional (run). An
    optional `X` before a test is `X???[e]`. `unpack(b"a", t{"a"??[1 == 1]})` is `[b"a"]`,
    `unpack(b"", t{"a"???[1 == 1]})` is `[[,]]`.
4.  **Blanks inside a set are ignored.** `%[ \t]` holds the tab only; a space is `\x{20}` or
    `\ `. Perl's `/xx` does the same (run).
5.  **A `^` in the middle of a set is "but not".** `%[&w ^ _ &d]` is the letters, and
    `%[a..f ^ c..e]` is `abf`. In Perl's `(?[ … ])` a binary `^` is the symmetric difference
    (run).
6.  **Punctuation in a set is not plain.** At the outer level of `%[…]` a punctuation byte
    that is no syntax there is a compile error while the setting is strict; it is escaped
    (`%[^\(\)]`) or stands in an inner bracket (`%[^[()]]`), and the normalized form writes
    the backslash: `%[^\,]`, not `%[^,]`. The setting is `policy.punctuation.bare`: a
    template asks for lax with the header `(*policy.punctuation.bare: 2)` at its top,
    `-p.punctuation.bare=S` gives the value from outside (only toward strict: `dflt` or `strict`; `strict` binds the code, so a header asking `lax` is then a compile error), and a `t{…}` in a
    program is strict unless its header asks.
7.  **`(?i: … )` does not reach into a pattern used inside it.** `(?i: &kw)` with
    `&kw ::= "select" ;` refuses `SELECT`; the definition carries its own group:
    `&kw ::= (?i: "select") ;` reads `SELECT`. Perl's modifiers behave so too (run).
8.  **`&h` and `&v` are ASCII only.** `&h` refuses `\x{a0}`, `&v` refuses `\x{85}`.
    Perl's `\h` also holds `\x{a0}` and its `\v` `\x{85}`, even under `/a` (run).
9.  **A repeat gives back what it took too much.** It takes as many rounds as it can, and gives back
    whole rounds, the last first, where the rest could not be read otherwise: `(&h16 ":")[..5] &h16 "::"`
    reads `1:2::` (entry 51), `%[a..z]* "o"` reads `hello` as `hell` and `o`, and
    `("a")* "a"` reads `aaa` (entry 52). There is no mark for it, as there is in Perl for the
    contrary (`*+`), and the time grows as the data. Of the ways that fit, the one with more rounds in the earlier repeat comes out, as in Perl;
    `|` takes the variant that reads the farthest (entry 1).
10. **A star leaves room for a tail.** `data:a* crc:V isize:V` works and gives
    `[data:b"hello",crc:1,isize:2]`. A stepped repeat and `$uint` give nothing back.
11. **`$uint` is not `$dec`.** `$uint` follows the number rule of the language and refuses
    `0177`; `$dec+` reads it as 177, `$oct+` as 127. `$dec` and `$oct` alone read one digit:
    of `0177` the `0`, and the three bytes left over are an `error` (entry 50). How many
    digits is a count or a repeat (`$dec[4]`, `$dec+`).
12. **A part that is there 0 or 1 times is a list of rounds.** `name:(a["\x{0}"])[=fname]`
    (with `=fname:C` before it) gives `name:[[b"name.txt\x{00}"]]` or `name:[]`: the value
    is `r[name:].v[0][0]`.
13. **A required round may be empty.** `(%[0..9]*)+` on `x` is one empty round, no `error`:
    with `x*` after it for the `x`, `[[[b""]],b"x"]`. The empty round that ends an open repeat
    shows in the uncondensed tree only.
14. **Without `(*commit)` a broken variant falls through to `||`.** `"select" &s+ $dec+ || name:&w+ &s+ arg:&w+` reads `select x` by the second part, as a statement named
    `select`: `[name:b"select",b" ",arg:b"x"]`; with `(*commit)` after `"select"` it is an
    `error`. Perl's `(*COMMIT)` is the counterpart (run).
15. **A reference that turned out empty still matches.** `"\g{tag}"` with an empty `tag`
    reads nothing and is an item of the result: `tag:a0 "\g{tag}"` on no data is
    `[tag:b"",b""]`, `tag:%[a..z]* "," "\g{tag}"` on `,` is `[tag:b"",b",",b""]`. Not with a
    star on a code: `tag:a* "\g{tag}"` is the `error` "=tag is not read" on any data, since the
    `*` asks for the width of its tail, which is the field itself.
16. **A template can be unambiguous and still disagree with another program's reader.** A
    zip comment can hold a complete fake end record; Python's `zipfile` and UnZip 6.00 both
    take the last one (run). No check inside a template sees that.
17. **`&K` drops bytes from the condensed result.** What its bracket pair read before it
    shows as one number, the count of bytes: `a2 &K C` on `abc` is `[2,99]`, where `(x2 C)`
    is `[[b"ab",99]]`. It is the one place where the condensed result and the template do not
    give the data back; the uncondensed tree does. An `x` skip keeps its bytes.
18. **A pattern of texts gives one text.** With `&ip ::= %[0..9]+ "." %[0..9]+ ;` the item
    `at:&ip` on `10.2` gives `at:"10.2"`, not its pieces: the parts of an address are seldom wanted, the
    address is. Where they are, a name gives them: `&ip ::= net:%[0..9]+ "." host:%[0..9]+ ;` gives a record.
19. **Inside `(?u: … )` a count counts code points; a size counts bytes, always.** A zip's
    name length is in bytes: `([=nlen] (?u: name:a*))`, not `(?u: name:a[=nlen])`. With
    `=nlen:C` before each, on the byte 3 and `h\x{c3}\x{a9}` the first is
    `[nlen:3, [name:"hé"]]`, the second an `error`.
20. **`U` is not Perl's `U`.** It reads one code point of UTF-8 and gives its number, in
    every mode: `unpack(b"\x{c3}\x{a9}", t{U*})` is `[[\x{e9}]]`. Perl's `unpack("U*")` on the
    bytes `c3 a9` gives 195 169; 233 comes only as `C0U*` (run).
21. **Three `N`s.** `&N` is any byte but LF (it reads `5` and refuses a line feed),
    `\N{name}` a character by its name, `\p{N}` the numbers (2247 code points at Unicode
    18.0.0; `(?u: %[\p{N}])` reads `½`).
22. **A setting has three values, and 0 is not "off".** 0 = strict, refuse any overrides;
    1 = strict, allow overrides to 2 or 0; 2 = lax, allow overrides to 1 or 0. Asking for 1
    or 2 where something outside says 0 is a compile error. Ranking is on at 2, not at 1.
    Through `rud1_template -p.NAME=N`: `punctuation.bare` 0 from outside refuses a header
    that asks for 2, 1 allows it, and 2 with a header that asks for 1 is strict; `ranking` 2
    lets a tie of two variants through, 1 does not.

## Templates: codes (against Perl's `pack`)

22. **`\b{…}` in a quote is a byte written in binary** (`\b{10001001}` is `\x{89}`), `\o{…}`
    one in octal; `\x89` without braces is an error. Perl's `\b` is a boundary, or a
    backspace in a class.
23. **`b` and `B` give a number of that many bits**, not Perl's text of `0`s and `1`s; `b`
    takes the low bits of a byte first. Bit fields in a row share bytes: on the byte `0d`,
    `b3 b5` is `[5,1]` and `B3 B5` is `[0,13]`.
24. **`s S l L q Q` are little-endian without a mark**, never the machine's order; `i I j J`, `p P` and `!` are no codes. `unpack(b"\x{01}\x{00}\x{01}\x{00}", t{s S})` is `[1,1]`.
25. **`W` is the varint with the low group first** (300 is `AC 02`); Perl's `w` has the
    high group first and is here too; Perl's own `W` is not. `unpack(b"\x{ac}\x{02}", t{W})` and
    `unpack(b"\x{82}\x{2c}", t{w})` are both `[300]`. A varint written longer than
    needed (`AC 82 00`) is an `error`, where Perl's `w` reads it; the template's header
    `(*policy.varint.overlong: 2)` reads it too:
    `unpack(b"\x{ac}\x{82}\x{00}", t{(*policy.varint.overlong: 2) W})` is `[300]`.
26. **`.` is the start mark, `@` counts from it**; a group that starts with a jump comes
    back when it closes (a visit); `=here:@` reads nothing and holds the offset; a bare `@`
    is a compile error. `(@2 C) C x*` on the bytes 1, 2, 3 is `[[2,3],1,b"\x{02}\x{03}"]`:
    the group read at offset 2 and the `C` after it at 0; `C =here:@ C` is `[1,here:1,2]`.
27. **`/` is short for a count read before its field.** `t:C/a` reads a `C`, then that many
    bytes as `a`: `unpack(b"\x{02}hi", t{t:C/a})` is `[2,t:b"hi"]`. The name goes to the
    field; the count stands before it without a name, and is an item of the result too. With
    a name for the count it is `=t:C u:a[=t]` (`[t:2,u:b"hi"]`); `=t:C t:a[=t]` is a compile
    error ("the name t is used twice in one bracket pair: a count stands once"). Nothing read
    stays out of the result (but entry 17).
28. **A name can start with a digit.** `1:C` is a field named `1`.

## The language

29. **A list that holds an undefined element is not a plain value.** Showing it whole ends
    the program (`we exited <missing(…)>`); `is_defined(r[name:].v)` on it works.
30. **gp's `v[^i]` has no counterpart.** In gp `[10, 20, 30][^2]` is `[10, 30]` (run); here
    `^` before a name is the outer-name prefix, and `v[^1]` is the compile error "'^' needs
    a name". Write `[v[i] |i <- [0..#v-1], 1 != i]`.
31. **`0177` is an error, octal is `\o{177}`.** Perl reads `0177` as 127 in source and as 177
    from a string, gp as 177 (run). `0177` is
    `1:1 error malformed number '0177': a 0 before a digit (an octal number is \o{177})`, and
    `0_177` is an error too, also in `uint("0_177")` and a template's `$uint`. A number in a base
    is spelled as a byte's escape: `\o{177}` is 127, so are `\x{7F}` and `\b{111_1111}`; one `_` between two
    digits is ignored (`1_000`), `1__2` and `1_` are errors.

## Templates: more on reading

32. **A number after a pattern's name is part of the name.** `&row3` is the pattern `row3`;
    `&row` three times is `&row[3]`. After a code or a group a bare number is a count (`a3`,
    `(n C)3`), as in Perl's `pack`.

33. **`%[0..9]` is one byte.** C's `scanf` reads `%[0..9]` as a run that is not empty (run); here
    the run is `%[0..9]*`, and it may be empty. `a['0-9']` is a compile error that names
    `%[0..9]*`.

34. **`q{a\}` does not close.** In a `name{…}` literal a backslash keeps the next byte out
    of the brace count, and stays in the text: `q{a\}b}` is the four bytes `a\}b`, and
    `t{%[\}]}` is a set of one brace. A raw text cannot end in one backslash. Perl's
    `q{a\}b}` is `a}b`: there the backslash goes.

35. **`\0` to `\7` are bytes, and one digit is all of it.** `"\0"` is a zero byte, `"\7"` the
    byte 7; `\8` and `\9` are errors. `"\012"` is a compile error: in Perl 5.38.2, Python
    3.13, gcc 13.3 and bash's `printf` it is one byte, a line feed (run); write `\o{12}` or
    `\n`. `\1` is never a group (Perl's regex; a field again is `\g{name}`). `\9` is
    a TAB in none of the four: the digit `9` with a warning in Perl and C, an invalid
    escape in Python, a backslash and a `9` in `printf`. A TAB is `\t`, `\x{9}` or `\o{11}`.

36. **`v[k..0;-=1]` with `k= -1` is empty, not the reverse.** A literal negative bound counts
    from the end (`v[-1..0;-=1]` is the reverse, as `v[#v-1..0;-=1]`), a computed one does not: the range is
    a range of numbers first, and from −1 down to 0 there is nothing. The last three are
    `v[-3..-1]`.

37. **`[1, 3 .. 9]` is not the odd numbers.** A range among the elements of a list is
    spliced in, as in an index: `[1, 3 .. 9]` is `[1,3,4,5,6,7,8,9]`. The step of a range
    follows a `;`: `[1..9;+=2]`, `[10..1;-=3]`, as gp's `forstep(i=10, 1, -3, …)`, and a stepped
    range stands alone in its brackets (`v[0, 5..1;-=2]` is an error). Haskell's form with a
    second element does not carry over: `[10, 7 .. 1]` is `[10]`, with a compile-time warning
    since `7 .. 1` is empty; `[1, 3 .. 99]` gets none.

38. **A list of steps goes one way.** `[1..20;+=[2,4]]` is gp's `forstep(i=1, 20, [2, 4], …)`.
    gp takes the direction from the sum of the vector, so `[3, -1]` from 1 to 10 walks
    1, 4, 3, 6, 5, 8, 7, 10, 9 (run); here the first step is the direction, and a
    step against it is an `error` at the element where it is met.

39. **`(?i: … )` and `(?u: … )` are a mode, no group of the result.** The items in one are
    items of the bracket pair around it: `(?i: =n:C) a[=n]` sees `=n`, and `(?i: n:C) n:C` is
    a name twice, whose values collect (`[n:[1,2]]`). A repeat stands on a group inside,
    `(?i: ("ab")*)`; `(?i: "ab")*` and `kw:(?i: "select")` are compile errors. Perl's
    `(?i: … )` clusters without capturing too, and takes a quantifier.

40. **A look-ahead keeps its names.** `(?= =n:C) a[=n]` is a compile error: nothing named in
    `(?= … )` or `(?! … )` is in sight after it. In Perl a group inside a look-ahead keeps
    what it captured (run: `"ab" =~ /(?=(a))ab/` sets `$1` to `a`).

41. **Inside `(?u: … )` a set holds code points, no bytes.** `%[\x{e9}]` is a compile error
    there (it is `%[\u{e9}]`, or `%[é]`), and so is `%[&D]`, which holds bytes above 0x7F:
    "all but the digits" is `%[^&d]`. The normalized form writes `\u{e9}`. Outside the group
    `\u{…}` and `\p{…}` in a set are compile errors. As an item, `&D` inside the group still
    reads one byte, so it can stop inside a character.

42. **`\p{lu}` is not `\p{Lu}`.** A value of General_Category is written exactly as the
    UCD's short or long name (`\p{Lu}`, `\p{Uppercase_Letter}`; `\p{L}`, `\p{LC}` for the
    groups). Perl matches loosely: `\p{lu}`, `\p{uppercase letter}` and `\p{Digit}` all
    match there (run).

43. **A variant can't start like another and then take its width from the data.** The
    reader never tries a variant and gives it up, so where the look-ahead of one variant
    stops (a count from the data, a recursion, a bit field), no other variant may still be
    possible: `"foo" =n:C a[=n] | "foot"` and `&p ::= C | "(" &p ")" ;` are compile errors
    that show the shortest input (`"foot"`, `"("`). Factor out what they share, make one
    narrower (`%[a..z] | "(" &p ")"`), or write `||`.

44. **`&e ::= &e "-" C | C ;` is a compile error.** Left recursion never reads a byte; the
    message names the repeat that says the same, `&term ("-" &term)*`. A yacc grammar is
    written so; a template is not.

45. **Inside `(?u: … )`, alternatives of letters want `||`.** The look-ahead goes by bytes
    and stops at a set that holds code points above 0x7F, so `(?u: %[à] | "x")` is "still
    alike". `(?u: %[à] || "x")` reads.

46. **A template is no `str`, and its `str` is not what you typed.** `t{C n} == "C n"`,
    `t{C n} ~ " v"`, `#t` and `str.[case: upper](t)` are all an `error`: a `template` is
    never used as a `str` by itself. Say which is meant: `str(t) == "C n"` or
    `t == template("C  n")`, `str(t) ~ " v"` or `t{[t, template(" v")]}`, `#str(t)`. And `str(t)`
    is the normalized form: `str(t{a[4]})` is `"a4"`, `str(t{C  n})` is `"C n"`, without
    comments and without a policy header. `say(t)` writes it; a result shows `t{a4}`. Two
    templates compare by it (`t{C  n} == t{C n}`), which is the same spelling, not the same
    meaning (`t{%[0..9]} !== t{&d}`); `t === "C n"` is false without an `error`. A type of
    your own may allow more.

47. **A template of parts, `t{[t, u]}`, is not their texts glued.** It is the template that reads
    `t`, then `u`: a join of the two trees. `t{[t{C}, t{n}]}`
    is `t{C n}` (`"C" ~ "n"` is `"Cn"`; `~` of two templates is an `error`), and
    `t``[[t] ~* 2]` is `t` joined twice (`~*` repeats the elements of the list `[t]`;
    `t ~* 2` of a template is an `error`). A `|` at the top of a piece does not take the
    neighbour into its variant: `t{[t{"a" | "b"}, t{C}]}` is `t{("a" | "b") C}`. The
    patterns of both pieces are pooled (one defined in both, differently, is an `error`), and so
    are the headers. Each piece has to be a template by itself: a count can't be named in one
    piece and used in the next (`t{ a[=n]}` alone is a compile error). A join that is no
    template is an `error` at run time, a compile error when every part is a literal.

48. **A text field is `[byte]`, not a `str`.** `unpack(b"\x{02}hi", t{name:C/a})` is
    `[2, name:b"hi"]`: what was read is bytes, and nothing says they are UTF-8.
    `str(r[name:].v)` is the checked way to a `str` (an `error` when they are not). Hex digits
    (`h`, `H`) are a `str`. On a `str`, `unpack("hi", t{a2})`, it is a `str`:
    the data is read by grapheme clusters.

49. **`C3` is a list, and so is `C1`.** A count on a number code gives a list of that many
    numbers (`[1,2,3]`, `[1]`); without a count it is the number itself. Perl gives a flat
    list either way. The normalized form keeps `C1` apart from `C` for that reason.

50. **`unpack` has to cover its data.** Bytes left over are an `error`; a template that
    ends in `x*` (the rest as one skipped item) or `@*` (a jump to the end) takes them.
    Perl's `unpack` ignores what is left.

51. **An unnamed group stays unnamed, also with a repeat.** `(name:a["\x{0}"])[=fname]`
    gives `[[name:b"hi.txt\x{00}"]]` as an unnamed entry: the name belongs to the field
    inside each round. To reach the rounds by a name, name the group:
    `names:(a["\x{0}"])[=fname]`.

52. **`x* C` leaves the last byte for `C`.** A `*` on a text, a skip or a number code runs
    to the end, less what the rest of its row takes when that is known before it is read
    (`data:a* crc:V isize:V`, gzip's tail). With anything of unknown width after it, the `*`
    runs to the end.

53. **A failure inside `(*commit)` or a recursive pattern does not fall through.**
    `("a" C)* x*` on `a\x{01}a` reads one round and leaves `a` to `x*`; with
    `("a" (*commit) C)*` the second round's missing byte is an `error`.

    - `(*commit)`, also inside alternatives and repeats: `"a" (*commit) "b" || x*` and
      `"a" (*commit) ("b" | "c") || x*` on `ad` are an `error`, and so is
      `("a" (*commit) ("b" | "c"))* x*` on `abad`.
    - A recursive pattern: a failure is final once a variant or a round has read bytes and then
      enters a recursive pattern, and it stays final after that pattern returns. With
      `&r ::= "(" &r ")" | "a" ;`, `&r`, `&r || x*` and `(&r)* x*` on `(a` are each an
      `error` (the `)` is missing); `(&r)* x*` on `(a)zz` reads one round and leaves `zz`
      to `x*`, since nothing was read when the second round met `z`.

## The language: values and messages

54. **A surplus value in a destructuring or scatter assignment is an `error`.**
    Where the lengths are written in the code it is a compile error:
    `my([a, b]= [1, 2, 3]); [a, b]` is `destructuring [a, b]: 3 values for 2 names`, and so is
    `my.mut(a, b); [a, b]= [1, 2, 3]; [a, b]`; a right side that is too short too (`my.mut(a, b); [a, b]= [1]; [a, b]`: `1 value for 2 names`).
    A scatter assignment as well: `my.mut(v= [1, 2, 3]); v[0, 1]= [5, 6, 7]; v` is `scatter assignment: 3 values for 2 positions`.
    Where a length is known only at run time it is an `error`, `error("scatter assignment: more than 2 values for 2 positions")`, before any element is written.
55. **`_1` belongs to the function around it, not to the nearest call.** With
    `my(h(n)= n * 10)`, `h(_1) + 1` in `apply` is one function, `x -> h(x) + 1`:
    `my(h(n)= n * 10); apply([2, 3], h(_1) + 1)` is `[21,31]`; with a name it is `my(h(n)= n * 10, f= d -> h(d) + 1); f(2)`, 21. Where `h` itself takes a
    function, the argument of `h` is that function: `my(h(f)= f(1)); h(_1) + 1` is 2. A `_1` with nothing around it
    that has one is a compile error, `my(inc= _1 + 1);`, and so is one in a call of which the compiler cannot tell
    whether it takes a function: names say it, `x -> …`. The handler of `guard` is a place that asks for a function as well,
    of the failed result: in `guard(error("x"), say(_1.message));` the `_1` is that result, so a part read on it would only spread
    the state: the compiler refuses it and names the language's call on the state's container,
    `?1.[state:]` (`?1` the container of the state of group 1, the guard's own parenthesis), so `guard(error("x"), say(?1.[text:].v))` writes
    `x [E08a3db]`.
56. **A whole rational is a whole number.** `4/2` is the `uint` 2 (`-4/2` the `sint` -2), as gp's
    `4/2` is a `t_INT`: `4/2 === 2` is `True`, and `[10, 20, 30][4/2]` is 30, as
    `[10, 20, 30][2]` is. So `my(a= 4); a/2 - 3` is an `error` (a `uint` less a
    `uint` below 0), where gp gives -1. The same holds for two unsigned rationals:
    `my(a= 1/2); a - 3/2` is one too. Of literals alone it is folded when compiled, to a
    signed result: `(4/2) - 3` is the `sint` -1, `1/2 - 3/2` too, `-1/2 - 3/2` is -2.
57. **A `bool` and a number are not ordered, also inside the startup functions.**
    `True < 1` is an `error`, and so is `max(True, 0)`; nor is a `bool` compared with a number under `==` (`1 == True` is a compile error). For `max` the comparison is
    in the startup module, the message points at the call of `max`. Nor is a `bool` a number
    in arithmetic: `True + 1` is a compile error that shows the rewrite, `uint(u1(True)) + 1`, and
    `sum([True, True])` an `error` that names the count of the trues,
    `#[b |b <- L, b]`; a count is `#[x |x <- L, p(x)]`.
58. **`defer` evaluates its call's arguments where the `defer` is met, a `mut` when it runs.**
    `my.mut(a= 1); { defer(sayf("defer %s", a)); a= 2; sayf("body %s", a) };` writes `body 2`, then
    `defer 2` (an argument that reads a `mut` is read when the defer runs). An argument that reads no `mut` is taken where the `defer` is met. A block
    is read at the exit: `defer({ sayf("defer %s", a) })` writes `defer 2`. So `exit.status()`
    belongs in a block: `defer(say(exit.status()))` is a compile error that says so.
59. **`%[[:alpha:]]` is not Perl's class.** It is a set with an inner bracket that holds the
    bytes `:`, `a`, `l`, `p`, `h`: its normalized form is `%[\: alpha\:]`,
    `unpack(b"alpha:", t{%[[:alpha:]]+})` is `[b"alpha:"]`, and `xyz` is refused, with the
    compile warning "'\[:alpha:\]' is POSIX's class, not a set of its bytes: the pattern is &alpha,
    in a set %\[&alpha\]" (for the 14 names). The letters are `&alpha` (`&alpha+` reads
    `xyz`), inside a set `%[&alpha _]`.
60. **An end mark that is missing takes the rest of the data.** `a["\x{0}"]` reads up to
    a zero byte and takes it: `unpack(b"ab\x{00}c", t{a["\x{0}"] x*})` is
    `[b"ab\x{00}",b"c"]`. On `abc`, where no zero byte comes, `unpack(b"abc", t{a["\x{0}"]})`
    is `[b"abc"]`, no `error`.
61. **A run-time error of an operator says what and why.** `my(inv(z)= 1/z); inv(0)` ends the program with
    `we exited <error("1 / 0: division by zero")> at FILE:1:12`, `my(glue(a, b)= a ~ b); glue("a", 1)` with `"a" ~ 1: no '~' for a str and a uint`; a cast too: `my(cast(n)= uint(n)); cast(-1)` ends with `uint(-1): -1 is negative`. Of constants, `1/0`, `uint(-1)`, `my(z= 0); 1/z`, the same message is a compile error, `known when compiled`: what the compiler can catch, it should.
    The message is the operation with its values, as rud1 writes them, then why; a value
    longer than 40 characters by its kind and size (`[…; 1000 elements]`).

The gp side at large (0-based lists, `my(r)` without a value, `quit`) is the `pari2rud1`
manual's.

## Records, beside Perl's hash

A record does what a hash does, and is a list as well: it keeps its order, and a name may stand in it twice.

| | | |
|---|---|---|
| Perl | rud1 | Mind |
| `$h{host}` | `h[host:].v` | a name written out has its colon |
| `$h{$k}` | `h[(k):].v` | so has one from data; `h[k]` takes a place, and a text there is an error |
| — | `h[0]`, `h[-1].v` | the first item, with its key; the value of the last |
| `$h{host}= "a.org"` | `h[host:]= "a.org"` | of a `my.mut` name; an error where `host` stands twice |
| `$n{$w}++` | `n[(w):]+= 1` | with `my.mut(n= [:0]);`, where a missing key reads as 0 |
| `delete $h{host}` | `h.[host:].delete()` | |
| `exists $h{host}` | `[key](h)._has("host")` | to read a missing key is an error, never an undef |
| `keys %h`, `values %h` | `[key](h)`, `[value](h)` | in the order written |
| `sort keys %h` | `h[:]` | |
| `scalar(keys %h)` | `#h` | |
| `while (my ($k, $v)= each %h)` | `for([k, v] <- h, …)` | |
| `%h= (%h, a => 1)` | `h.[a: 1]` | a copy; `h ~ [a: 1]` adds an item, and `a` may be there already |
| `push @{$h{tag}}, "red"` | `h~= [tag: "red"]` | `h[tag:].v` is the list of them where there are more |

## The language: purity and the end

63. **A function that reads the clock or the input is impure, and the compiler finds it.** No
    mark is needed: `my(f()= len(today())); f()` gives `10`, and so does a module that
    `use`s an impure one. What changes: a place that requires purity, a hook,
    refuses `f` and names the chain; under `policy.main.impure=1` the mark
    `my.impure(f()= len(today()))` is required. Perl and gp have no such notion.
64. **`say` alone does not make a function impure.** `say` is pure while nothing depends on
    whether its write worked, so `my(f(n)= (say(n); n^2)); f(3)` needs no mark (it writes
    `3` and shows `9`); `guard(say(n), alt)` does need it. The lines are written later,
    before any read.
65. **Perl's END block is a `defer` at the top level.** A program is a block whose braces are not written, so
    `defer(say("end")); 5` writes `end` and shows `5`, as `{ defer(say("end")); 5 }` does: the last `defer` met runs first.
    The body of a function is one too, with or without braces: `my(f(x)= (._defer(say("left")); x + 1));`.
    There is `END{ … }` too (and `BEGIN{ … }`, `INIT{ … }` for what comes first); it runs after
    the `defer`s, the last `END` met first.

## Formats

66. **`%d` does not make a number whole: you do.** Perl's `sprintf("%d", -3.75)` gives
    `-3` (towards zero, Perl 5.44, run), gp's `printf("%d", -3.75)` gives `-4` (floored, gp
    2.19.0, run). In rud1 `f"%d".(-3.75)` is an `error`, `%d takes a whole number, not -3.75 [E07dbd0]`: the coder picks the rounding, on the value. `-3.75 // 1` is
    `-4` (floor, as gp; `[3.75 // 1, -3.75 // 1]` is `[3,-4]`); `truncate(-3.75)` is `-3`
    (towards zero, as Perl's `int`); `%s` writes the number as it is.

    There is no `sprintf` to call, for a format is a value and is called itself: `f"%3d %s".(7, "swans")` is
    the text, and `my(row= f"%3d %s"); row(7, "swans")` the same by a name. It can be given to a function, as
    `apply([1, 2], f"%03d")` does, and it takes every value: one too many is an error, where Perl drops it.

## Syntax

67. **`n<-1` is a generator, not a comparison.** In C, Perl, Python and gp `n<-1` is
    `n < -1` (Perl 5.44, Python 3.15, gp 2.19.0: with `n` at $`-5`$ true, run). In rud1 `<-`
    is one token, the arrow of a generator (`[x |x <- L]`), so `if(n<-1, …)` is the compile
    error `a generator 'x <- L' stands in a comprehension or first in 'for'; for a comparison with a negative number write 'n < -1'`. With the blank, `n < -1`, it is the comparison.
68. **`v\2` is not gp's quotient.** In gp `\` is the Euclidean quotient (`[3,9,27]\2`
    gives `[1, 4, 13]`, run). In rud1 a `\` after a value is the transpose,
    so `v\2` is the compile error `'\' after a value is the transpose; the quotient is '//': a // b`; but `v\-2` and `v\+2` compile, as `v` transposed minus 2: no
    quotient. The quotient is `//`: `[3,9,27] // 2`.

## The language: order, captures and conditions

69. **A str that holds a number is no number.** An order is of comparable items, and an operator never
    converts: `my(s= "8"); s < 9` is the compile error `'s < 9': a str and a uint are not compared: an operator never converts; write the read, num(s) < 9`, and `sort`, `min`, `max`, `cmp` and
    `set` refuse a `str` among numbers the same way. The read is written: `my(s= "8"); num(s) < 9` is `True`.
    A line read from input ends in its line end, which is no part of a number: `num(stdin._str.chomp())`.
70. **A function reads no `mut` around it.** It would hold the value the name has where the function
    is written, never a later one, so `my.mut(c= 0); my(f()= c); c= 2; f()` is the compile error `a function reads the mut 'c' of an enclosing block: … pass it as an argument`; the value comes in as an argument, `my.mut(c= 0); my(f(k)= k); c= 2; f(c)` is 2.
    A block written in place (`if`, `while`, `do {…} until`, `for`, `._defer`, a comprehension) runs
    where it is written and reads it as it is then.
71. **A condition takes any value, by default.** lax conditions (`bool.mode` dflt) are in force: `my(f(x)= if(x, 1, 2)); [!5, !0, f("")]` is
    `[False,True,2]`, `0`, `""` and `[]` false, the rest true. `-p.bool.mode=strict` blocks it (from outside it binds the code, `use(bool.mode).lax()` refused; in the code `use(bool.mode).strict()` asks it to the block's end), and a
    condition takes a `bool` only: the same code is then `a condition takes a bool, not a uint: write True`.
72. **`1 === True` is `False`.** A `bool` is no number: `True` is not 1 and
    `False` not 0, so `say([1 === True, u1(True) === 1])` is `[False,True]`: `===` tells whether two values are the
    same, and a `uint` and a `bool` never are, while the conversion `u1(True)` is written and gives 1 (a native `u1`, as a `uint` is far too wide for a `bool`).
    Comparing them is no question to ask: `say(1 == True)` is the compile error `'1 == True': a uint and a bool are not compared ('===' tells whether two values are the same)`. In Perl and gp a truth is a number, and
    `1 == (1 == 1)` holds; in rud1 a condition (with lax conditions, `bool.mode`, above) reads a number as a truth, a comparison never does.
73. **An element of a dictionary is its key and value together.** A key is data too, so no walk drops it silently. In `[… |x <- d]` and `for(x <- d, …)` the `x`
    has two parts, the key `x.k` and the value `x.v`: `say([x.k ~ "!" |x <- [foo: 42, bar: 1]], [x.v + 1 |x <- [foo: 42, bar: 1]])` is `["foo!","bar!"][43,2]`. A list takes
    the element with its key, so a selection stays a dictionary: `say([_1 |[foo: 42, bar: 1], _1.v > 1])` is `[foo:42]`. An operator takes
    it for neither part: `say([_1 + 1 |[foo: 42]])` is a compile error that shows `_1.v + 1`. Two dictionaries are
    `==` whatever the order of their keys, `===` takes the order too: `say([[a: 1, b: 2] == [b: 2, a: 1], [a: 1, b: 2] === [b: 2, a: 1]])` is `[True,False]`.

# What rud1 means by it

<small>(v0.5.80bc; released: 0.5.80az)</small>

"Exact" is easily said. Here is what rud1 means by it, and by the other big words, each with an
example that is run when this page is checked. `\\` starts a comment, and what follows it is what comes out.

## Exact

Numbers have no size limit: whole numbers, fractions, and reals of unlimited precision, kept exact
as surds where they can be. `/` gives a fraction when the division does not come out, and the
remainder is never negative. Rounding happens only where a value is written in a rounded form, as
with `"%.6f"`. Native types (`f64`, types derived with a fixed width) remain available where speed
matters.

```
[rud1] [7/2, 2^100, -7 % 2, 0.1 + 0.2 == 0.3]  \\ [3.5,1267650600228229401496703205376,1,True]
[rud1] [sqrt(53/8), sqrt(2)^2]  \\ [1/4 * sqrt(106),2]
[rud1] sayf("%.6f", sqrt(2));  \\ 1.414214
```

## Checked first

What the compiler can see is a compile error, and then no line of the program runs. The message
says where, line and column, and why: a mistake found now costs less than the same one found later.

```
[rud1] my(total= 3); say(totl)  \\ 1:19 error undeclared 'totl'
[rud1] my(a= 1); say(2)  \\ 1:4 error 'a' is bound and never read
[rud1] my(n= 3); if(2 > 1, n, 4)  \\ 1:24 error this branch never runs: the condition is always True
```

Nothing is dropped silently: what goes nowhere is a compile error where it is seen, and at run
time a statement whose result is thrown away while it is an error stops the program.

```
[rud1] my(L= [3, 1, 2]); L._sort; say(L)  \\ 1:19 error 'L._sort' says what to do and does nothing, its value a function that goes nowhere: L._sort() does it
```

### Types as narrow as the data

A type says which values there are, and what does not fit is refused, before the program runs where
that can be seen. A few fixed words are a type too.

```
[rud1] type percent= uint {0 .. 100}; my(percent p= 120); p  \\ 1:35 error percent p= 120: 120 is outside 0..100, known when compiled [E0a1966]
[rud1] type port= u16 [http: 80, https: 443]; my(port p= https); [p, port.http]  \\ [https,http]
```

### No silent ambiguity

`unpack` gives one reading: two variants that can read the same text are refused when the template
is compiled, before any data is read, unless `||` says which one wins. And `pack` reads back what it
wrote: bytes that would not read back as the same tree are an error, not a file that some other
reader takes differently.

```
[rud1] unpack(b"15", t{$dec+ | $hex[2]})  \\ 1:15 error template 1:1: variants 1 and 2 can read the same text, "11": make one of them narrower, or write '||' where the first is to win
[rud1] unpack(b"15", t{$dec+ || $hex[2]})  \\ [15]
```

### Spellings from other languages

A form that another language has, and rud1 writes otherwise, is an error that names rud1's form.

```
[rud1] [7 .. 1]  \\ 1:2 error the range 7 .. 1 is empty: write [,] for an empty list, [7 .. 1; -=1] to count down [E067632]
[rud1] my(a= 1, b= 0); a && b  \\ 1:19 error '&&' is C's and JavaScript's; rud1 writes and(a, b) [E03cd7e]
```

## Dry by default

A script that itself writes or removes disk files, by default only tells what it would do. So a
script you have not read yet changes none of your files.

```
[rud1] fs.write("o.txt", "hi")
```

Output:

```text
didn't execute fs.write("o.txt", 2 bytes) at 1:1 [dry.run.held]
2
```

The first line is the report, the second the value that the write would have given: the number of
bytes. With `rud1 -w=1` the file is written; with `-p.dry.run.held=strict` a held write is an error.

## Errors are values

What fails gives an error, and no value made up in its place. Nothing is thrown: the error travels
outward until `guard` catches it, with a fallback or with a function that reads its parts.

```
[rud1] my(half(n)= if(0 == n % 2, n // 2, error("odd"))); [half(10), guard(half(7), 0)]  \\ [5,0]
[rud1] guard(nat("x1"), 0)  \\ 0
```

## Names before places

A record is read, changed and taken apart by its names, so nobody has to count. It is a list all the
same: it keeps its order, a name may stand twice, and a number between the brackets is a place.

```
[rud1] my.mut(r= [name: "Ada", city: "London"]); r[city:]= "Paris"; r  \\ [name:"Ada",city:"Paris"]
[rud1] my([city:, name:]= [name: "Ada", city: "Paris"]); name ~ " in " ~ city  \\ "Ada in Paris"
[rud1] my(mail= [to: "ann", to: "bob", subject: "hi"]); [mail[to:].v, mail[0], mail[:#]]  \\ [["ann","bob"],to:"ann", [subject:1,to:2]]
```

## The place says what it gets

One `match` is enough: a condition takes a yes or no, names take its captures, a list each round of
a part that repeats.

```
[rud1] if(match("port: 80", re"^\w+:"), say("a setting"))  \\ a setting
[rud1] my([name, number]= match("port: 80", re"^(\w+):[[:blank:]]+(\d+)$")); say(name, " is ", number)  \\ port is 80
[rud1] my([str] dir= match("/usr/local/bin", re"^(?:/([^/]+))*$")._1); dir  \\ ["usr","local","bin"]
```

## One description for reading and writing

A template `t{…}` is a checked literal: it is compiled with the program, and `unpack` reads bytes by
it, `pack` writes them. So the reader and the writer of a format cannot drift apart.

```
[rud1] unpack(b"\x{01}\x{02}\x{07}\x{10}\x{00}\x{00}\x{00}", t{id:n flag:C size:V})  \\ [id:258,flag:7,size:16]
[rud1] pack([id:258, flag:7, size:16], t{id:n flag:C size:V})  \\ b"\x{01}\x{02}\x{07}\x{10}\x{00}\x{00}\x{00}"
```

A template is a value of its own type, as an integer is: it is bound to a name, kept in a list,
joined with `~`, compared, shown, and it is a part of another by its name, `&host`. So is a doc comment
`/*{ … }*/`: `._doc` gives the one of the block it stands in (a format handler can turn its text into data).

```
[rud1] my(t= t{id:n flag:C}); [str(t), t{[t, t{V}]}]  \\ ["id:n flag:C",t{id:n flag:C V}]
[rud1] my(help()= { /*{ prints help }*/ ._doc }); help()  \\ " prints help "
```

## Unicode as the Standard has it

A `str` is characters as a reader sees them (extended grapheme clusters), `[byte]` is another type,
and case mapping is the Standard's full one.

```
[rud1] #"he\u{301}llo"  \\ 5
[rud1] upper("straße")  \\ "STRASSE"
```

## Type the values

Text bound for HTML, a URL or SQL gets a type of its context: raw inside, escaped when rendered
(`say`, `%s`, `str(x)`), so an escape is never forgotten nor done twice: a text from data never
becomes markup.

```
[rud1] use(html); str(html([tag: b, part: "Tom & <Jerry>"]))  \\ "<b>Tom &amp; &lt;Jerry></b>"
```

## One rule for calls

The value worked on comes first, always. Options stand in brackets before the call, by name, so
there is no order to look up.

```
[rud1] my(L= [3, 1, 2]); [sort(L), sort.[by: -_1](L), sort.[by: -_1, size: 2](L)]  \\ [[1,2,3], [3,2,1], [3,2]]
[rud1] my(L= [3, 1, 2]); [select(L, _1 > 1), [x |x <- L, x > 1]]  \\ [[3,2], [3,2]]
[rud1] join.[sep: ", ", around: ["(", ")"]](["a", "b"])  \\ "(a, b)"
```

Where a row of steps reads better from left to right, the call goes behind the value: `x._f()` is
`f(x)`.

```
[rud1] "a b c"._splitw.reverse.join("-")  \\ "c-b-a"
```

## Terse where it counts

Comprehensions, ranges that hold both ends, placeholders, `defer`, named arguments, lazy lists.

```
[rud1] [x^2 |x <- [1 .. 10], 0 == x % 3]  \\ [9,36,81]
```

And one-liners: `-e` runs a program given on the command line and writes its value (a final `;`
keeps it quiet); `-n` runs it once for each line of the input, `_1` the line with its line end.

```
$ printf 'a b\nc d\n' | rud1 -n -e 'say(splitw(_1)[1])'
```

Output:

```text
b
d
```

## And how far is all this?

The [goals](rud1_goals.md) mark every aim verified, preliminary or stated, each with its evidence;
the [rules](rud1_rules.md), with every exception to them, fit on one page.

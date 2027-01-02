# rud1 examples

<small>(v0.5.80bd; released: 0.5.80az)</small>

*This document speaks from the future: it shows rud1 as of its first fully operating
release, `v2.0.0`. A program that does not run yet carries the mark 🚧 after its first
line; every other program runs as shown. What is to come is listed in the document of that name.*

A cookbook for rud1 (on the site `rud1-lang.org`): programs, each with the output it gives.

Running: `rud1 -e 'code'` or `rud1 file.rud`; source files end in `.rud`. The value of the last expression is shown, unless the source ends
in `;`. A run changes nothing outside until it is asked to: without an option it is a dry run, which reports each
write it holds; `rud1 -w=1 file.rud` carries the writes out, `rud1 -w=0 file.rud` only compiles, and
`rud1 -w=n file.rud` writes the program's normalized form to `file.n.rud`. A one-liner is given as `[rud1] code \\> result`: `\\` starts a comment, so the line
without its `[rud1]` is valid code; the `>` marks the value, as in the REPL. On the site the `[rud1]` is the mark 🦧, which a copy leaves out. A longer program is a block that starts with `[rud1]`,
with its result after `\\>` or in a block headed "Output:".

## One-liners

**Arithmetic.** `/` is exact, `//` and `%` are the Euclidean quotient and its remainder, which is never negative.
A value is kept exact; it is written as a short decimal where it has one (`7 / 2` is `3.5`), else as a fraction.

```text
[rud1] 1 + 2 * 3  \\> 7
[rud1] [7 / 2, 7 // 2, 7 % 2, -7 // 2, -7 % 2]  \\> [3.5,3,1,-4,1]
[rud1] [2^10, -3^2, 2^3^2]  \\> [1024,-9,512]
[rud1] [1 < 2 <= 3, 7 <=> 3, abs(-5)]  \\> [True,1,5]
[rud1] [1.5 + 0.25, 3.0 / 4]  \\> [1.75,0.75]
```

**Big numbers.** Whole numbers have no upper limit.

```text
[rud1] 2^100  \\> 1267650600228229401496703205376
```

**Rationals.**

```text
[rud1] 1/3 + 1/6  \\> 0.5
[rud1] [(2/3)^3, 2^-3, (1/2)^-2]  \\> [8/27,0.125,4]
[rud1] sum([1/k |k <- [1..10]])  \\> 7381/2520
[rud1] [1/4 + 0.5, 0.5 == 1/2]  \\> [0.75,True]
```

**Ranges.** A step follows `;`; a range among other elements is spliced in, in parentheses after a lone element (`[1, 3..9]` is a compile error that names the step).

```text
[rud1] [1..10]  \\> [1,2,3,4,5,6,7,8,9,10]
[rud1] [[1..9;+=2], [10..1;-=3]]  \\> [[1,3,5,7,9], [10,7,4,1]]
[rud1] [1, (5..7), 9]  \\> [1,5,6,7,9]
[rud1] my(L= [1..oo]); L[0..4]  \\> [1,2,3,4,5]
```

**Comprehensions.** Filters follow the generator; several generators stand in a bracket.
A generator without a name gives its element as `_1`.

```text
[rud1] [x^2 |x <- [1..8]]  \\> [1,4,9,16,25,36,49,64]
[rud1] [_1^2 |[1..8]]  \\> [1,4,9,16,25,36,49,64]
[rud1] [x |x <- [1..30], 0 == x % 7]  \\> [7,14,21,28]
[rud1] [[a, b] |[a <- [1..3], b <- [a..3]]]  \\> [[1,1], [1,2], [1,3], [2,2], [2,3], [3,3]]
[rud1] [[i * j |j <- [1..4]] |i <- [1..3]]  \\> [[1,2,3,4], [2,4,6,8], [3,6,9,12]]
```

**Sums and folds.** `fold(L, f)` combines the elements from the left, `f(f(L[0], L[1]), L[2])` and so on; `fold(L, f, a)` starts from `a`. `scan` gives every value the fold passes through.

```text
[rud1] sum([1..10], _1^2)  \\> 385
[rud1] [fold([1, 2, 3, 4], _+_), fold([1..6], _*_, 1)]  \\> [10,720]
[rud1] scan([1, 2, 3, 4], _+_)  \\> [1,3,6,10]
[rud1] [max(3, 9, 4), min([5, 2, 8]), fold([3, 9, 4], max)]  \\> [9,2,9]
```

**Strings.** `~` joins, `~*` repeats, `#` counts characters (extended grapheme clusters); `str` gives the text of a number, `uint(s)` (any number type `T(s)`) reads one.

```text
[rud1] ["abc" ~ "def", "ab" ~* 3, #"héllo"]  \\> ["abcdef","ababab",5]
[rud1] [str(42) ~ "!", sint("42") + 1]  \\> ["42!",43]
[rud1] split("a,b,c", ",")  \\> ["a","b","c"]
[rud1] join(["a", "b", "c"], "-")  \\> "a-b-c"
[rud1] sayf("x = %s", 5);  \\> x = 5
```

**Formatting.** a format is a value, `f"…"`, and is called with what goes into its fields: `f"%05d".(42)` gives the `str`, exactly; `say` writes
it with a line end. One with a name, `my(row= f"%3d %s")`, is called as `row(7, "a")`. `%s` writes a number in its normalized form; a mark between `#` and `s` chooses another form: `%#()s` the repeating decimal form, `%#/s` the fraction.

```text
[rud1] my(x= 5/6); f"%.3f".(x)  \\> "0.833"
[rud1] my(x= 5/6); sayf("%.3f", x);  \\> 0.833
[rud1] my(L= [5/6, 1/4, -1/7]); [f"%#()s".(x) |x <- L]  \\> ["0.8(3)","0.25","-0.(142857)"]
[rud1] my(x= 5/6); sayf("%#()s", x);  \\> 0.8(3)
```

## Functions

**Recursion.** A function calls itself as `._self(…)`; the functions of one `my(…)`
see each other, in any order, and call each other by name (`ev` and `od` below).

```text
[rud1] my(fact(n)= if(n < 2, 1, n * ._self(n - 1))); fact(30)  \\> 265252859812191058636308480000000
[rud1] my(ev(n)= if(!n, 1, od(n - 1)), od(n)= if(!n, 0, ev(n - 1))); ev(10)  \\> 1
```

A body of several steps is a block `{ … }`; `return(v)` ends the function with the value `v`,
from inside a loop too.

```text
[rud1]
my
( is_prime(n)=
  { for
    ( d <- [2..n]
    , if(d * d > n, return(True));
      if(0 == n % d, return(False))
    );
    False
  }
);
my(N= [1..40]);
[n |n <- N, is_prime(n)]  \\> [2,3,5,7,11,13,17,19,23,29,31,37]
```

Output:

```text
[2,3,5,7,11,13,17,19,23,29,31,37]
```

**Lambdas.**

```text
[rud1] my(sq= x -> x^2); [sq(k) |k <- [1..5]]  \\> [1,4,9,16,25]
[rud1] my(add= (a, b) -> a + b); add(2, 3)  \\> 5
[rud1] my(f= x -> y -> x + y); f(1)(2)  \\> 3
[rud1] my(compose(f, g)= x -> f(g(x)), h= compose(x -> x + 1, x -> x * 2)); h(5)  \\> 11
```

**Defaults and named arguments.** A default may use the parameters before it; an empty
argument takes the default.

```text
[rud1] my(f(a, b= 5, c= a + b)= [a, b, c]); [f(1), f(1, , 9)]  \\> [[1,5,6], [1,5,9]]
[rud1] my(area(w, h= w)= w * h); [area(3), area(3, 4), area(h: 2, w: 5)]  \\> [9,12,10]
[rud1] my(f(a, b, c)= [a, b, c]); f(c: 9, a: 1, b: 5)  \\> [1,5,9]
```

**Rest and spread.** `@v` takes the remaining arguments as a list, `@v[1...]` at least
one; `@L` spreads a list over the parameters.

```text
[rud1] my(f(a, @v)= [a, v]); [f(1), f(1, 2, 3)]  \\> [[1, []], [1, [2,3]]]
[rud1] my(mean(@v[1...])= sum(v) / #v); mean(1, 2, 6)  \\> 3
[rud1] my(f(a, b, c)= a + b * c, L= [2, 3]); f(1, @L)  \\> 7
```

**Operators as values.** An operator between two `_` is a function.

```text
[rud1] fold(["a", "b", "c"], _~_)  \\> "abc"
[rud1] [_<=>_(1, 2), _^_(2, 10)]  \\> [-1,1024]
```

**Placeholders.** `_1`, `_2` in an argument make that argument a function of them.

```text
[rud1] my(twice(f, x)= f(f(x))); twice(_1 * 3, 5)  \\> 45
[rud1] fold([1, 2, 3], _1 + 2 * _2)  \\> 11
```

**A type shown its own way.** How a value is shown is its type's caster to `str`, in the
block `.str. { … }`, its value `_1`. A difference between two counts wants its
sign, a count does not, so the difference is a type of its own.

```text
[rud1]
type delta= new int;
.str. { delta= if(int(_1) > 0, "+" ~ str(int(_1)), str(int(_1))) };
my(t= delta(3));
my(d= 3);
say([t, delta(-3), d]);
```

Output:

```text
[+3,-3,3]
```

A `new` type keeps its base type's views; a definition named as the type is its own read
from a `str`, and its caster to `str` its own view.

```text
[rud1]
type yn= new bool;
.str. { yn= "NY"[u1(_1)] };
my(yn(str s)= [N: False, Y: True][(upper(s[0])):].v);
my(L= [yn("n"), yn("Y"), yn(True)]);
say(L);
my(a= yn("no"));
say([bool(a), u1(a)]);
```

Output:

```text
[N,Y,Y]
[False,0]
```

The caster is used wherever a value is shown, a list by its elements; inside it, `str(_1)`
is the raw text, so text stays raw until it is written.

```text
[rud1]
type Tag = new str;
.str. { Tag= "<" ~ str(_1) ~ ">" };
my(tags= [Tag("b"), Tag("i")]);
say(tags);
sayf("%s, then %s", tags[0], tags[1]);
```

Output:

```text
[<b>,<i>]
<b>, then <i>
```

**Names for numbers.** An *enum* gives names to values: a list of jobs with its 1s and 3s tells little
a week later, `high` and `low` still do. A name is known where such a value is asked for, one left
out gets the next number, and `<` follows the order of the line. Names that are each one bit go in a list,
`[perm]`: the number and its names are two ways to write the same thing.

```text
[rud1]
type priority= u8 [high: 1, normal, low];
type perm= u8 [read: 4, write: 2, exec: 1];

my(chore(str what, priority p= normal)= [p: p, what: what]);
my(todo= [chore("water the plants"), chore("put out the fire", high), chore("sort the stamps", low)]);
for(j <- todo._sort((a, b) -> cmp(a[p:].v, b[p:].v)), ._sayf("%s: %s", j[p:].v, j[what:].v));

my([perm] mine= [read, write]);
._sayf("%s is %d, and 5 is %s", mine, uint(mine), [perm](5));
```

Output:

```text
high: put out the fire
normal: water the plants
low: sort the stamps
[read,write] is 6, and 5 is [read,exec]
```

## Lists and records

**Indexing.** Positions count from 0; a literal negative one counts from the end (`v[-1]` is
`v[#__ - 1]`, `__` the list being indexed); a computed one below 0 is an `error`.

```text
[rud1] my(v= [10, 20, 30, 40]); [v[0], v[-1], v[1..2], #v]  \\> [10,40, [20,30],4]
[rud1] my.mut(v= [1, 2, 3]); v[1]= 9; v~= [4]; v  \\> [1,9,3,4]
[rud1] my(M= [1, 2, 3; 4, 5, 6]); [M[1][2], M[0], [r[0] |r <- M]]  \\> [6, [1,2,3], [1,4]]
```

**Gather and scatter.** Several positions give a list; assigned to, they take a list.

```text
[rud1] my(v= [10, 20, 30, 40]); v[3, 0]  \\> [40,10]
[rud1] my.mut(v= [1, 2, 3]); v[0, 2]= v[2, 0]; v  \\> [3,2,1]
```

**Stepped ranges.** As a list (a list of steps is taken in turn), and as positions: every
second element, the reverse.

```text
[rud1] [[0..20;+=5], [20..0;-=5]]  \\> [[0,5,10,15,20], [20,15,10,5,0]]
[rud1] my(w= [4, 2, 4, 2, 4, 6, 2, 6]); [7..40;+=w]  \\> [7,11,13,17,19,23,29,31,37]
[rud1] my(v= [0, 1, 2, 3, 4]); [v[0 .. #v - 1; +=2], v[#v - 1 .. 0; -=1]]  \\> [[0,2,4], [4,3,2,1,0]]
```

**Named lists.** A record is a list with names on its elements.

```text
[rud1] my(p= [x: 1, y: 2], k= "y"); [p[x:].v, p[(k):].v, #p, [key](p)]  \\> [1,2,2, ["x","y"]]
[rud1] my.mut(p= [x: 1, y: 2]); p[x:]+= 10; p  \\> [x:11,y:2]
[rud1] [x: 1] ~ [2, y: 3]  \\> [x:1,2,y:3]
[rud1] my(L= [[x: 1, y: 2], [x: 3, y: 4]]); [p[x:].v * p[y:].v |p <- L]  \\> [2,12]
```

**Destructuring.**

```text
[rud1] my([a, b]= [1, 2]); a + b  \\> 3
[rud1] my(divmod(a, b)= [a // b, a % b], [q, r]= divmod(17, 5)); [q, r]  \\> [3,2]
[rud1] my.mut(a= 1, b= 2); [a, b]= [b, a]; [a, b]  \\> [2,1]
```

**Comprehensions over lists without a name.** The first part after `|` with no
`<-` is the list walked; the element need not use it. In brackets it is one list, a
list of one element; a part after it is a condition; `~` joins two lists into one.

```text
[rud1] my(L= [1, 2]); [0 |L]  \\> [0,0]
[rud1] my(L= [1, 2]); [0 |[L]]  \\> [0]
[rud1] my(L= [1, 2], M= [10, 20, 30]); [0 |L, M]  \\> [0,0]
[rud1] my(L= [1, 2], M= [10, 20, 30]); [0 |[L, M]]  \\> [0,0]
[rud1] my(L= [1, 2], M= [10, 20, 30]); [0 |L ~ M]  \\> [0,0,0,0,0]
[rud1] my(L= [1, 2], M= [10, 20, 30]); [0 |[L ~ M]]  \\> [0]
[rud1] my(L= [1, 2], M= [10, 20, 30]); [0 |[!any <- L, !any <- M]]  \\> [0,0,0,0,0,0]
```

`_1` is the element of a list without a name; over a group of `_` generators
`_k` is the element of the $`k`$-th of them, as names would be.

```text
[rud1] my(L= [1, 2]); [_1 |L]  \\> [1,2]
[rud1] my(L= [1, 2]); [_1 |[L]]  \\> [[1,2]]
[rud1] my(L= [1, 2], M= [10, 20, 30]); [l + m |[l <- L, m <- M]]  \\> [11,21,31,12,22,32]
[rud1] my(L= [1, 2], M= [10, 20, 30]); [x + y |[x <- L, y <- M]]  \\> [11,21,31,12,22,32]
```

Over one list without a name only `_1` names the element; a higher number is a compile
error that shows both ways.

```text
[rud1] my(L= [1, 2], M= [10, 20, 30]); [_1 + _2 |L ~ M]  \\> 141.rud:1:33 error '_2' in a comprehension over one list without a name: only _1 names its element; over several, names: [x + y |[x <- L, y <- M]]
```

## Loops

A script that ends in a loop is ended with `0;`: a loop that ran no round has no value.

**`for`.**

```text
[rud1] my(L= [1..100]); my.mut(s= 0); for(x <- L, s+= x); s  \\> 5050
[rud1] my(P= [[1, 2], [3, 4]]); my.mut(s= 0); for([a, b] <- P, s+= a * b); s  \\> 14
```

```text
[rud1]
my(N= 3);
for(i= 1, N, say(join([str(i * j) |j <- [1..N]], " ")));
```

Output:

```text
1 2 3
2 4 6
3 6 9
```

**`while` and `do {…} until`.** `while(guard, body)` runs its body as long as its guard holds,
the guarded loop of Edsger Dijkstra's guarded commands (1975). `do {body} until c` tests after the body, so its body runs at least once, as C's `do` does.

```text
[rud1] my.mut(n= 1234, s= 0); while(n > 0, s+= n % 10; n//= 10); s  \\> 10
[rud1] my.mut(n= 27, k= 0);
while(1 != n, n= if(n % 2, 3 * n + 1, n / 2); k+= 1);
k  \\> 111
[rud1] my.mut(n= 1234); do {n*= 2} until n > 1000; n  \\> 2468
```

**`leave`.** `leave(, v)` ends the loop with the value `v`; `leave(2, v)` ends two levels. In a
function, `return(v)` ends the function: a `leave` never leaves one. A jump only ends or restarts a
loop or block around it, counted outward or named by its kind (`leave.for`, `next.while`); there is no
jump to a label, after Dijkstra's case for structured programming ("Go To Statement Considered Harmful", 1968).

```text
[rud1] my(first(L, p)= for(x <- L, if(p(x), leave(, x))));
my(L= [3, 8, 12, 5]);
first(L, _1 > 10)  \\> 12
[rud1] my.mut(p= 1); while(True, p*= 2; if(p > 1000, leave())); p  \\> 1024
[rud1] my(M= [[1, 2], [3, 14], [15, 6]]);
my(big= for(r <- M, for(x <- r, if(x > 10, leave(2, x)))));
big  \\> 14
[rud1] my(f(L)= { for(x <- L, if(x > 1, return(x))); 0 }); [f([1, 2, 3]), f([1, 1])]  \\> [2,0]
```

**`next`.** `next()` goes to the next round of its loop, `next(2)` to the next round of the
loop one level up: below, a negative number ends its row.

```text
[rud1] my(L= [1..10]); my.mut(s= 0); for(x <- L, if(0 == x % 2, next()); s+= x); s  \\> 25
```

```text
[rud1]
my(rows= [[1, 2, -1, 4], [5, -1, 7], [8, 9]]);
for(r <- rows, for(x <- r, if(x < 0, next(2)); say(x)));
```

Output:

```text
1
2
5
8
9
```

## Strings and Unicode

**The `str.` family.** An index of a `str` gives a character (`"héllo"[1]` is `"é"`); `grapheme` splits it
into its characters, each a `str` of one: `grapheme("e\u{301}")` is `["é"]`, one character of
two code points. A function of the family is also called on the value, with `._`: `"hello"._substr(-3)` is `str.substr("hello", -3)`.

```text
[rud1] grapheme("héllo")  \\> ["h","é","l","l","o"]
[rud1] [str.substr("hello", 1, 3), "hello"._substr(-3)]  \\> ["ell","llo"]
[rud1] [split("a,,b", ","), split("héé", "")]  \\> [["a","","b"], ["h","é","é"]]
[rud1] my(c= grapheme("hello")); c[#c - 1 .. 0; -=1]._join("")  \\> "olleh"
[rud1] join([str.[case.first: title](w) |w <- split("a red fox", " ")], " ")  \\> "A Red Fox"
[rud1] " "._join([_1._str.[case.first: title]() |"a red fox"._splitw()])  \\> "A Red Fox"
[rud1] " "._join([._str.[case.first: title]() |"a red fox"._splitw()])  \\> "A Red Fox"
[rud1] " "._join("a red fox"._splitw.str.[case.first: title]())  \\> "A Red Fox"
[rud1] use(_perlish);
\\ ...
" "._join("a red fox"._splitw.ucfirst())  \\> "A Red Fox"
```

**Case mapping.** Unicode's full mappings, untailored.

```text
[rud1] [str.[case: upper]("straße"), str.[case: lower]("ΟΔΟΣ")]  \\> ["STRASSE","οδος"]
[rud1] [str.[case.first: title]("ijs"), str.[case: fold]("ß")]  \\> ["Ijs","ss"]
[rud1] [str.[case: fold]("Straße") == str.[case: fold]("STRASSE"), "Straße" == "STRASSE"]  \\> [True,False]
[rud1] [str.is_lowercase("abc"), str.is_uppercase("abc"), unicode.version()]  \\> [True,False, [18,0,0]]
```

**Code points.**

```text
[rud1] codepoint("hé")  \\> [\x{68},\x{e9}]
[rud1] str([c + 1 |c <- codepoint("HAL")])  \\> "IBM"
[rud1] ["\u{e9}" == "é", #"e\u{301}", "a\tb"]  \\> [True,1,"a\u{09}b"]
```

**`[byte]`.** Written `b"…"`; `str(b)` decodes it as UTF-8, or is an `error`. A slice of it is a `[byte]`, and a slice can be replaced
(`b[0..0]= b"zz"`); `[byte](s)` encodes a `str` as UTF-8; an index gives one byte, a number, as a walk does, and a fold goes over them
(`sum(b)`, `int.sum(b)` for the bytes as `sint`); `[byte](L)` makes one of numbers from 0 to 255.

```text
[rud1] [#"hé", #b"h\x{c3}\x{a9}", str(b"h\x{c3}\x{a9}")]  \\> [2,3,"hé"]
[rud1] [b"abc"[0], uint(b"abc"), b"abc"[0..1], b"abc"[0, 2]]  \\> [\x{61}, [97,98,99],b"ab",b"ac"]
[rud1] b"\x{89}PNG" ~ b"\r\n"  \\> b"\x{89}PNG\x{0d}\x{0a}"
[rud1] [b"ab" == b"ab", b"ab" < b"b", guard(str(b"\x{ff}"), "not UTF-8")]  \\> [True,True,"not UTF-8"]
```

## Errors

**`guard`.** `guard(e, d)` is `e`, or `d` when `e` is an `error` or not defined.

```text
[rud1] guard(1/0, 0)  \\> 0
[rud1] my(v= [1, 2]); guard(v[5], "none")  \\> "none"
[rud1] my(safe_div(a, b)= guard(a / b, 0)); [safe_div(6, 3), safe_div(1, 0)]  \\> [2,0]
```

**`error(msg)`.** An `error` that nothing guards ends the program, with status 1.

```text
[rud1] my(half(n)= if(n % 2, error("odd"), n / 2)); [half(8), guard(half(7), -1)]  \\> [4,-1]
```

```text
[rud1]
my(half(n)= if(n % 2, error("odd: " ~ str(n)), n / 2));
say(half(8));
say(half(7));
say("not reached");
```

Output:

```text
4
```

Standard error:

```text
we exited <error("odd: 7 [E00eb94]")> at 091.rud:1:23
  in (half at 091.rud:3:5, say at 091.rud:3:1)
```

Exit status: 1.

**`is_defined`.** A name declared without a value, `max` of an empty list and `str(stdin)`
at the end of input are not defined (the second line: run with an empty standard input).

```text
[rud1] my(r); [is_defined(r), is_defined(1), is_defined(max([]))]  \\> [False,True,True]
[rud1] is_defined(str(stdin))  \\> False
```

**`defer` and `exit`.** What a block defers runs when the block ends, the last deferred
first. `exit(n, msg)` ends the program with status `n`; the message of a status other than 0
goes to standard error, and what was deferred still runs.

```text
[rud1]
{ defer(say("d1"));
  defer(say("d2"));
  say("working");
  exit(2, "giving up")
}
```

Output:

```text
working
giving up
d2
d1
```

Exit status: 2.

## Reading standard input

`str(stdin)` gives the input up to and including the next line feed, unchanged, and is not
defined at the end of input; `chomp` takes the line feed off. Run as `rud1 FILE < input`.

```text
[rud1]
my(name= chomp(str(stdin)));
sayf("Hello, %s.", name);
```

Input:

```text
Ada
```

Output:

```text
Hello, Ada.
```

Every line, to the end of input: `while(stdin, body)` reads one line a round, the line `_1`
in the body, with its line feed; `splitw` gives its words.

```text
[rud1]
my.mut(n= 0, int total= 0);
while
( stdin
, n+= 1;
  total+= sum([sint(w) |w <- splitw(_1)])
);
say(n, " lines, total ", total);
```

Input:

```text
1 2 3
40

5 -1
```

Output:

```text
4 lines, total 50
```

## Templates and `unpack`

`unpack(b, t)` reads a `[byte]` by a template `t{…}` and gives a list, with names where
the template has them. It has to cover the data; a text field is `[byte]`. Every template is
given a name, `tpl_…`; the table at the end of the section lists them, with what each one
reads.
The examples are sessions, as the REPL shows them: `? ` starts what is typed, `> `
the value it shows; an entry that ends in `;` shows nothing.

**Fixed fields.** `C` is a byte, `n` and `N` are 16 and 32 bits big-endian, `v` and `V`
little-endian; `c s l` are signed, little-endian; `a4` is four bytes of text.

```text
? my
  ( tpl_byte_be16_le16= t{C n v}
  , tpl_signed_8_16_32= t{c s l}
  , tpl_riff_head=      t{magic:a4 size:V}
  , tpl_byte_be16=      t{C n}
  );
? unpack(b"\x{ff}\x{01}\x{02}\x{03}\x{00}", tpl_byte_be16_le16)
> [255,258,3]

? unpack(b"\x{ff}\x{fe}\x{ff}\x{fd}\x{ff}\x{ff}\x{ff}", tpl_signed_8_16_32)
> [-1,-2,-3]

? unpack(b"RIFF\x{24}\x{00}\x{00}\x{00}", tpl_riff_head)
> [magic:b"RIFF",size:36]

? guard(unpack(b"\x{01}", tpl_byte_be16), "too short")
> "too short"
```

**Counts.** A number after a number code gives a list, `*` runs to the end, `x*` takes the rest as
skipped bytes.

```text
? my
  ( tpl_three_bytes_be16s= t{C3 n*}
  , tpl_two_pairs_rest=    t{(n C)2 x*}
  );
? unpack(b"\x{01}\x{02}\x{03}\x{00}\x{04}\x{00}\x{05}", tpl_three_bytes_be16s)
> [[1,2,3], [4,5]]

? unpack(b"\x{00}\x{01}\x{02}\x{00}\x{03}\x{04}zz", tpl_two_pairs_rest)
> [[[1,2], [3,4]],b"zz"]
```

**A length-prefixed text.** `C/a` is a count byte and that many bytes; the count is an item
of the result too. The other two end a text at a mark.

```text
? my
  ( tpl_name_age=       t{name:C/a age:C}
  , tpl_cstring_byte=   t{name:a* "\x{0}" n:C}
  , tpl_two_lines_rest= t{a["\n"] a["\n"] a*}
  );
? my(r= unpack(b"\x{03}Ada\x{24}", tpl_name_age));
? r
> [3,name:b"Ada",age:36]

? [str(r[name:].v), r[age:].v]
> ["Ada",36]

? unpack(b"abc\x{00}\x{07}", tpl_cstring_byte)
> [name:b"abc",b"\x{00}",n:7]

? unpack(b"one\ntwo\nlast", tpl_two_lines_rest)
> [b"one\x{0a}",b"two\x{0a}",b"last"]
```

**A repeated group.** `=n:C` names a count, `[=n]` uses it.

```text
? my(tpl_pk_files= t{"PK" =n:C files:(name:C/a size:v)[=n]});
? my(bytes_pk= b"PK\x{02}\x{01}a\x{05}\x{00}\x{02}bc\x{07}\x{00}");
? my(f= unpack(bytes_pk, tpl_pk_files));
? f[n:].v
> 2

? [str(e[name:].v) |e <- f[files:].v]
> ["a","bc"]

? f[files:].v[1]
> [2,name:b"bc",size:7]
```

**A struct with names.** A struct `{…}` names every member and reports them in the order of
the names.

```text
? my
  ( tpl_struct_id_flags= t{{id:n flags:C}}
  , tpl_head_rest=       t{head:{id:n flags:C} x*}
  );
? unpack(b"\x{00}\x{07}\x{01}", tpl_struct_id_flags)
> [[flags:1,id:7]]

? unpack(b"\x{00}\x{07}\x{01}abc", tpl_head_rest)[head:].v[id:].v
> 7
```

**Bit fields.** `B4` takes the high bits of a byte first, `b4` the low bits; bit fields in a
row share bytes.

```text
? my
  ( tpl_ip_version_ihl= t{version:B4 ihl:B4}
  , tpl_nibbles=        t{low:b4 high:b4}
  , tpl_dos_date=       t{day:b5 month:b4 year:b7}
  );
? unpack(b"\x{45}", tpl_ip_version_ihl)
> [version:4,ihl:5]

? unpack(b"\x{45}", tpl_nibbles)
> [low:5,high:4]

? unpack(b"\x{4c}\x{5d}", tpl_dos_date)
> [day:12,month:10,year:46]
```

**A search or jump.** `@"PK"` searches forward; `.` marks the start, `@[=at]` jumps to that
many bytes after it. A jump leaves the count of bytes passed.

```text
? my
  ( tpl_find_pk= t{@"PK" sig:a2 x*}
  , tpl_jump_at= t{. =at:C @[=at] v:C @*}
  );
? unpack(b"xxPKab", tpl_find_pk)
> [2,sig:b"PK",b"ab"]

? unpack(b"\x{03}\x{00}\x{00}\x{09}\x{08}", tpl_jump_at)
> [at:3,2,v:9,1]
```

**A text pattern with a set.** `%[a..z]` is one byte of the set, with `+` or `*` a run; `$dec`
and `$hex` read digits as a number; `&s` is a white space byte, `&w` a word byte.

```text
? my
  ( tpl_key_digits=      t{key:%[a..z]+ "=" value:%[0..9]+}
  , tpl_rgb_hex=         t{"#" r:$hex[2] g:$hex[2] b:$hex[2]}
  , tpl_host_header=     t{(?i: "host:") &s* name:&w+}
  , tpl_key_value_pairs= t{pairs:(key:%[a..z _]+ "=" value:$dec+ ";")*}
  );
? my(kv= unpack(b"max_w=640;h=480;", tpl_key_value_pairs));
? unpack(b"width=640", tpl_key_digits)
> [key:b"width",b"=",value:b"640"]

? unpack(b"#ff8000", tpl_rgb_hex)
> [b"#",r:255,g:128,b:0]

? unpack(b"HOST: example", tpl_host_header)
> [b"HOST:",b" ",name:b"example"]

? [[str(p[key:].v), p[value:].v] |p <- kv[pairs:].v]
> [["max_w",640], ["h",480]]
```

**Alternatives.** `|` reads the variant that fits; `||` is "or else"; a test `??[…]` at the head
of a variant chooses by a count read before. A pattern `&name ::= … ;` is defined once and
used by its name.

```text
? my
  ( tpl_gif_head=       t{kind:("GIF87a" | "GIF89a") w:v}
  , tpl_number_or_word= t{(num:$dec+ || word:&w+)}
  , tpl_tagged_value=   t{=tag:C (??[=tag == 1] num:n | ??[=tag == 2] text:C/a)}
  , tpl_typed_values=   t{&val ::= int:("I" n:C) | str:("S" s:C/a) ; &val*}
  );
? unpack(b"GIF89a\x{10}\x{00}", tpl_gif_head)
> [kind:[b"GIF89a"],w:16]

? unpack(b"abc", tpl_number_or_word)
> [[word:b"abc"]]

? unpack(b"\x{02}\x{02}hi", tpl_tagged_value)
> [tag:2, [2,text:b"hi"]]

? unpack(b"I\x{05}S\x{02}hi", tpl_typed_values)
> [[[int:[b"I",n:5]], [str:[b"S",2,s:b"hi"]]]]
```

**A template used in another.** A template bound to a name is a pattern in the templates after it, `&name`,
and one of a module is `&module.name`. So a part that comes back often is written, and tried, once. A pattern of
texts gives the text it read, one with names gives its record.

```text
? my
  ( ip=   t{%[0..9]+ ("." %[0..9]+)[3]}
  , peer= t{from:&ip ":" port:$dec+}
  , pair= t{a:&peer " > " b:&peer}
  );
? unpack("10.0.0.2:80", peer)
> [from:"10.0.0.2",":",port:80]

? unpack("10.0.0.2:80 > 10.0.0.7:443", pair)[b:].v[port:].v
> 443

? pack(unpack("10.0.0.2:80", peer), peer)
> b"10.0.0.2:80"
```

### A PNG: signature and chunks

The bytes are a PNG of 2 by 1 pixels, made with python 3.12.3 (`zlib`, `struct`). A template
may span lines and hold comments, `\\` as in rud1 code (Perl's `#` with a blank after it works too).

```text
? my
  ( PNG=
      b"\x{89}PNG\x{0d}\x{0a}\x{1a}\x{0a}"
    ~ b"\x{00}\x{00}\x{00}\x{0d}IHDR"
    ~ b"\x{00}\x{00}\x{00}\x{02}\x{00}\x{00}\x{00}\x{01}"
    ~ b"\x{08}\x{00}\x{00}\x{00}\x{00}\x{d1}I V"
    ~ b"\x{00}\x{00}\x{00}\x{10}tEXtTitle\x{00}two pixelsD!.'"
    ~ b"\x{00}\x{00}\x{00}\x{0b}IDATx\x{9c}c`\x{f8}\x{0f}\x{00}\x{01}"
    ~ b"\x{02}\x{01}\x{00}B\x{be}\x{bc}h"
    ~ b"\x{00}\x{00}\x{00}\x{00}IEND\x{ae}B`\x{82}"
  , tpl_png=
      t{ "\x{89}PNG\r\n\x{1a}\n"   \\ the signature
         =len:N "IHDR"
         \\ a group of len bytes
         ihdr:([=len] width:N height:N depth:C color:C x*)
         crc:N
         chunks:(=len:N type:a4 data:a[=len] crc:N)*
       }
  , r= unpack(PNG, tpl_png)
  );
? [r[ihdr:].v[width:].v, r[ihdr:].v[height:].v, r[ihdr:].v[depth:].v]
> [2,1,8]

? [str(c[type:].v) |c <- r[chunks:].v]
> ["tEXt","IDAT","IEND"]

? [c[len:].v |c <- r[chunks:].v]
> [16,11,0]

? [c[crc:].v |c <- r[chunks:].v]
> [1143025191,1119796328,2923585666]

? r[chunks:].v[0][data:].v
> b"Title\x{00}two pixels"
```

### A gzip member

The bytes are `hello hello hello` and a line feed, 18 bytes, compressed with python 3.12.3
(`gzip.GzipFile`, the name `hi.txt`, `mtime=1`). The flag bits say which parts follow;
`data:a*` leaves the last eight bytes to `crc` and `isize`.

```text
? my
  ( GZ=
      b"\x{1f}\x{8b}\x{08}\x{08}\x{01}\x{00}\x{00}\x{00}\x{02}\x{ff}"
    ~ b"hi.txt\x{00}"
    ~ b"\x{cb}H\x{cd}\x{c9}\x{c9}W\x{c8}@\x{90}\x{5c}\x{00}"
    ~ b";|\x{8a}\x{df}\x{12}\x{00}\x{00}\x{00}"
  , tpl_gzip_member=
      t{ "\x{1f}\x{8b}" method:C
         text:b1 =fhcrc:b1 =fextra:b1 =fname:b1 =fcomment:b1
         =rsv:b3 ??[=rsv == 0]
         mtime:V xfl:C os:C
         extra:(v/a)[=fextra]
         name:(a* "\x{0}")[=fname]
         comment:(a* "\x{0}")[=fcomment]
         hcrc:(v)[=fhcrc]
         data:a* crc:V isize:V
       }
  , r= unpack(GZ, tpl_gzip_member)
  );
? [r[method:].v, r[mtime:].v, r[os:].v]
> [8,1,255]

? str(r[name:].v[0][0])
> "hi.txt"

? #r[data:].v
> 11

? [crc: r[crc:].v, isize: r[isize:].v]
> [crc:3750394939,isize:18]
```

### The templates of this section

Every template above, by name, with what it reads.

| Name | Template, and what it reads |
|---|---|
| `tpl_byte_be16` | `t{C n}`<br>Reads a byte, then a 16-bit number (big-endian). |
| `tpl_byte_be16_le16` | `t{C n v}`<br>Reads a byte, a 16-bit number big-endian, and a 16-bit number little-endian. |
| `tpl_cstring_byte` | `t{name:a* "\x{0}" n:C}`<br>Reads a text up to a zero byte, which is kept apart, and then a byte. |
| `tpl_dos_date` | `t{day:b5 month:b4 year:b7}`<br>Reads two bytes of bit fields, low bits first: the day (5 bits), the month (4) and the year (7). |
| `tpl_find_pk` | `t{@"PK" sig:a2 x*}`<br>Skips ahead to the first "PK", takes those two bytes, and keeps the rest. |
| `tpl_gif_head` | `t{kind:("GIF87a" \| "GIF89a") w:v}`<br>Reads the GIF signature of either version, then the width (16 bits, little-endian). |
| `tpl_gzip_member` | `t{"\x{1f}\x{8b}" method:C text:b1 =fhcrc:b1 =fextra:b1 =fname:b1 =fcomment:b1 =rsv:b3 ??[=rsv == 0] mtime:V xfl:C os:C extra:(v/a)[=fextra] name:(a* "\x{0}")[=fname] comment:(a* "\x{0}")[=fcomment] hcrc:(v)[=fhcrc] data:a* crc:V isize:V}`<br>Reads a gzip member: the header, whose flag bits say which optional parts follow, then the compressed data, its CRC and its size. |
| `tpl_head_rest` | `t{head:{id:n flags:C} x*}`<br>Reads a struct "head" of an id (16 bits) and a flags byte, then the rest. |
| `tpl_host_header` | `t{(?i: "host:") &s* name:&w+}`<br>Reads "host:" in any case, any white space, and then a word as the name. |
| `tpl_ip_version_ihl` | `t{version:B4 ihl:B4}`<br>Splits one byte in two halves, the high half first: the version and the header length. |
| `tpl_jump_at` | `t{. =at:C @[=at] v:C @*}`<br>Reads a byte that says where to go, goes there, reads one byte, and skips to the end. |
| `tpl_key_digits` | `t{key:%[a..z]+ "=" value:%[0..9]+}`<br>Reads lower-case letters, "=", and digits, which are kept as text. |
| `tpl_key_value_pairs` | `t{pairs:(key:%[a..z _]+ "=" value:$dec+ ";")*}`<br>Reads any number of "key=number;" pairs, each number as a number. |
| `tpl_name_age` | `t{name:C/a age:C}`<br>Reads a text with its length in a byte before it, then an age byte. |
| `tpl_nibbles` | `t{low:b4 high:b4}`<br>Splits one byte in two halves, the low half first. |
| `tpl_number_or_word` | `t{(num:$dec+ \|\| word:&w+)}`<br>Reads a number if digits stand there, and a word otherwise. |
| `tpl_pk_files` | `t{"PK" =n:C files:(name:C/a size:v)[=n]}`<br>Reads "PK" and a count, then that many files, each a name with its length and a size (16 bits, little-endian). |
| `tpl_png` | `t{"\x{89}PNG\r\n\x{1a}\n" =len:N "IHDR" ihdr:([=len] width:N height:N depth:C color:C x*) crc:N chunks:(=len:N type:a4 data:a[=len] crc:N)*}`<br>Reads a PNG: the signature, the IHDR chunk with the image's width, height, depth and colour type, then the other chunks up to the end, each with its length, type, data and CRC. |
| `tpl_rgb_hex` | `t{"#" r:$hex[2] g:$hex[2] b:$hex[2]}`<br>Reads "#" and three colour values of two hex digits each. |
| `tpl_riff_head` | `t{magic:a4 size:V}`<br>Reads four bytes of text (the magic), then a size (32 bits, little-endian). |
| `tpl_signed_8_16_32` | `t{c s l}`<br>Reads three signed numbers, little-endian, of 8, 16 and 32 bits. |
| `tpl_struct_id_flags` | `t{{id:n flags:C}}`<br>Reads a struct of an id (16 bits) and a flags byte, and gives them by name. |
| `tpl_tagged_value` | `t{=tag:C (??[=tag == 1] num:n \| ??[=tag == 2] text:C/a)}`<br>Reads a tag byte: tag 1 is followed by a 16-bit number, tag 2 by a text with its length before it. |
| `tpl_three_bytes_be16s` | `t{C3 n*}`<br>Reads three bytes, then 16-bit numbers up to the end. |
| `tpl_two_lines_rest` | `t{a["\n"] a["\n"] a*}`<br>Reads two lines, each with its line feed, then the rest. |
| `tpl_two_pairs_rest` | `t{(n C)2 x*}`<br>Reads two pairs of a 16-bit number and a byte, then skips the rest. |
| `tpl_typed_values` | `t{&val ::= int:("I" n:C) \| str:("S" s:C/a) ; &val*}`<br>Reads values up to the end, each "I" with a byte, or "S" with a text that has its length before it. |

## An exercise: the Mondrian anagram

"Piet Mondrian" and "I paint modern" have the same letters. Ignore case and give the name a
trailing space, and both are texts of 14 characters: `"piet mondrian "` and `"i paint modern"`.
The exercise: turn the first into the second. Three ways follow, from the most direct to the most
general; each works on positions only, so it does to any other text of 14 characters what it does
to the name.

### Two templates

`tpl_read` cuts the bytes into eleven pieces, each named by the position it starts at
(`p3:a4` takes four bytes, `"t mo"`, which stay together); `tpl_write` writes the same
pieces in the order of the target. A text of bytes is written `b"…"`.

```text
? my
  ( tpl_read=  t{p0:a p1:a p2:a p3:a4 p7:a p8:a p9:a p10:a p11:a p12:a p13:a}
  , tpl_write= t{p10:a p13:a p0:a p11:a p1:a p7:a p3:a4 p8:a p2:a p9:a p12:a}
  , anagram(b)= str(pack(unpack(b, tpl_read), tpl_write))
  );
? anagram(b"piet mondrian ")
> "i paint modern"

? anagram(b"abcdefghijklmn")
> "knalbhdefgicjm"
```

### Five swaps

`v._swap(r1, r2)` is `swap(v, r1, r2)`: the list `v` with the blocks at the two ranges
traded, which may differ in length. Here the swaps work on the list of characters, and
`join` makes a text of them again; a `str` takes the same swaps by character. A search found no way with four swaps.

```text
? my
  ( c= "piet mondrian "._grapheme()
    ._swap([0..0], [1..1])
    ._swap([1..12], [13..13])
    ._swap([3..3], [4..9])
    ._swap([3..6], [7..7])
    ._swap([3..10], [12..12])
  );
? c._join("")
> "i paint modern"
```

### A pick-and-drop language

A small language of edits, run by a rud1 program. The text lies on a ring; the cursor stands in a
gap between two characters, at first the gap before the `p` (position 0). `nR` and `nL`
move the cursor `n` gaps right or left, `n-` picks up the `n` characters right of the
cursor, `+` drops what was picked up at the cursor; a missing `n` is 1. The number at the
end says where the result starts: the position of its first character on the ring. While
characters are picked up, the ring is that much shorter; a pick may run across position 0.

The program is read with `tpl_program`; the text is cut with `tpl_cut` and
`tpl_cut3`, whose positions are given when they are called (`given:`), and joined with
`~`: `pack` of `t{head:a* blk:a* tail:a*}` is refused, since its first `a*` would read every
byte back (the read-back check).
Both programs shown are 20 characters long, the fewest a search found; the last line runs the first
on the text of the first subsection, with the same result.

```text
[rud1]
my
( tpl_program= t{ops:(n:%[0..9]* op:%[RL\+\-])* end:$dec+}
, tpl_cut=     t{(*given: at) head:a[=at] tail:a*}
, tpl_cut3=    t{(*given: at k) head:a[=at] blk:a[=k] tail:a*}
);
my(count(n)= if("" == str(n), 1, uint(str(n))));
my
( play(prog, buf)=
  { my(size= #buf);
    my.mut(s= buf, int c= 0, hand= b"");
    my(p= unpack(prog, tpl_program));
    for
    ( o <- p[ops:].v
    , my(k= count(o[n:].v), op= str(o[op:].v));
      if
      ( "R" == op, c= (c + k) % (size - #hand)
      , "L" == op, c= (sint(c) - k) % (size - #hand)
      , "-" == op
      , if
        ( c + k <= size
        , my(r= unpack(s, tpl_cut3, given: [at: c, k: k]));
          hand= r[blk:].v;
          s= r[head:].v ~ r[tail:].v;
          c= c % (size - k)
        , my(m= c + k - size);
          my(r= unpack(s, tpl_cut3, given: [at: m, k: c - m]));
          hand= r[tail:].v ~ r[head:].v;
          s= r[blk:].v;
          c= 0
        )
      , my(r= unpack(s, tpl_cut, given: [at: c]));
        s= r[head:].v ~ hand ~ r[tail:].v;
        c= (c + #hand) % size;
        hand= b""
      )
    );
    my(r= unpack(s, tpl_cut, given: [at: p[end:].v]));
    str(r[tail:].v ~ r[head:].v)
  }
);
for
( prog <- [b"R10-R+-L+3L9-L+6-L+2", b"R10-R+-L+2L7-R+4-R+3"]
, say(str(prog), "  ", play(prog, b"piet mondrian "))
);
say(play(b"R10-R+-L+3L9-L+6-L+2", b"abcdefghijklmn"));
```

Output:

```text
R10-R+-L+3L9-L+6-L+2  i paint modern
R10-R+-L+2L7-R+4-R+3  i paint modern
knalbhdefgicjm
```

### The templates of this section

| Name | Template, and what it reads |
|---|---|
| `tpl_cut` | `t{(*given: at) head:a[=at] tail:a*}`<br>Cuts a text in two at the position `at`, given when it is called. |
| `tpl_cut3` | `t{(*given: at k) head:a[=at] blk:a[=k] tail:a*}`<br>Cuts a text in three: `at` bytes, then `k` bytes, then the rest; both numbers given when it is called. |
| `tpl_program` | `t{ops:(n:%[0..9]* op:%[RL\+\-])* end:$dec+}`<br>Reads a program of the pick-and-drop language: steps, each an optional count of digits and one of `R`, `L`, `+`, `-`, then the closing number. |
| `tpl_read` | `t{p0:a p1:a p2:a p3:a4 p7:a p8:a p9:a p10:a p11:a p12:a p13:a}`<br>Reads 14 bytes as eleven pieces, each named by its position; `p3` is four bytes. |
| `tpl_write` | `t{p10:a p13:a p0:a p11:a p1:a p7:a p3:a4 p8:a p2:a p9:a p12:a}`<br>The same eleven pieces in the order of the target; used to write them (`pack`). |

## Many ways to one result: is_odd

One question, many spellings: `v % 2`, the low bit, the bit a shift by 1 drops, a view of the bits, a power, recursion. A condition takes a `bool`, so each one compares; the result of `v % 2` is a number. `is_even` is any of them negated.

```text
[rud1]
use(bit, __MAIN__);
my
( odd(v)= if(!v, False, even(v - 1))
, even(v)= if(!v, True, odd(v - 1))
);
my
( ways=
  [ v -> 1 == v % 2                       /* the remainder */
  , v -> v % 2
  , v -> [False, True][v % 2]
  , v -> 1 == binand(v, 1)                /* the low bit */
  , v -> 1 == binand(1, v)
  , v -> bitand(1, v) == 1
  , v -> bittest(v, 0)
  , v -> v == binor(v, 1)
  , v -> binxor(v, 1) < v
  , v -> 1 == v - 2 * (v >> 1)            /* the bit a shift by 1 drops */
  , v -> v != (v >> 1) << 1
  , v -> v != v // 2 * 2
  , v -> 1 == uint1(pack([v], t{C}))[0]   /* bit 0 of its byte, v < 256 */
  , v -> -1 == (-1)^v                     /* the sign of a power */
  , v -> odd(v)                           /* by recursion, with even */
  , v -> !even(v)
  ]
);
say(#ways);
my(V= [6, 7]);
say([#[f |f <- ways, f(v)] |v <- V]);
```

Output (the number of ways, then how many of them call 6 odd, and how many 7):

```text
16
[0,16]
```

## A bit vector: the sieve

A whole number holds a bit vector: `bitset`, `bitclear`, `bitflip` give it with one bit changed, `bittest` reads one. It has no highest bit to keep, as a sentinel, so the last bit clears like any other.

```text
[rud1]
use(bit, __MAIN__);
my
( sieve(N)=
  { my.mut(V= (1 << (N + 1)) - 1);   /* bit j for the number j, in 0 .. N */
    V= bitclear(bitclear(V, 0), 1);
    for
    ( p <- [2 .. N]
    , if
      ( and(p * p <= N, bittest(V, p))
      , for(j <- [2 * p .. N; +=p], V= bitclear(V, j))
      )
    );
    [j |j <- [0 .. N], bittest(V, j)]
  }
);
say(sieve(100));
```

Output:

```text
[2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97]
```

## Text in its context: html, url, sql

Type the values: much higher quality code. The modules `html`, `url` and
`sql` give text a type of its context; a value is kept as it is and written at its place
only when it is rendered, nested contexts inside-out; an element of a page is a record,
`[tag: a, href: u, part: "find"]`. A link whose search term holds `<` and `&`:

```text
[rud1]
use(html);
use(url);
my(term= "x<y & z");
my(link= html([tag: a, href: url("/search").query("q", term), part: "find " ~ term]));
say(link);
```

Output:

```text
<a href="/search?q=x%3Cy%20%26%20z">find x&lt;y &amp; z</a>
```

SQL: a statement's text is known when compiled, each value goes beside it at a `?`, never
spliced in, and a name of a table or a column (`sql.table`, `sql.column`) is quoted where it
stands; a statement made of parts takes the values of its parts. To come: a
statement is a tree of parts, so statements can be joined.

```text
[rud1]
use(sql);
my(name= "O'Brien", born= 1970);
my(q= sql("SELECT id, name FROM person WHERE name = ?", [name]));
say(q);
say(q[value:].v);
my(older= sql(["SELECT id FROM ", sql.table("person"), sql(" WHERE year_birth < ?", [born])]));
say(older);
say(older[value:].v);
```

Output:

```text
SELECT id, name FROM person WHERE name = ?
["O'Brien"]
SELECT id FROM "person" WHERE year_birth < ?
[1970]
```

## Classic programs

From the `rosetta` directory of the rud1 tree, unchanged: `basic` is written as a coder new to the
language writes, `seasoned` as one who knows it.

### FizzBuzz (`rosetta/basic/FizzBuzz.rud`)

```text
[rud1]
/* Rosetta Code: FizzBuzz */
my
( fizzbuzz(n)=
  if
  ( 0 == n % 15, "FizzBuzz"
  , 0 == n % 5, "Buzz"
  , 0 == n % 3, "Fizz"
  , n
  )
);
for(i= 1, 100, say(fizzbuzz(i)));
```

Output, the first 15 of 100 lines:

```text
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```

### Sieve of Eratosthenes (`rosetta/basic/Sieve_of_Eratosthenes.rud`)

```text
[rud1]
/* Rosetta Code: Sieve of Eratosthenes */
my
( primes(n)=
  { my.mut(s= [True] ~* (n + 1), p= 2);
    while
    ( p * p <= n
    , if(s[p], for(m <- [p * p .. n; +=p], s[m]= False));
      p+= 1
    );
    [k |k <- [2..n], s[k]]
  }
);
say(primes(100));
```

Output:

```text
[2,3,5,7,11,13,17,19,23,29,31,37,41,43,47,53,59,61,67,71,73,79,83,89,97]
```

### Greatest common divisor (`rosetta/basic/Greatest_common_divisor.rud`)

```text
[rud1]
/* Rosetta Code: Greatest common divisor */
my(greatest(a, b)= if(!b, a, ._self(b, a % b)));
say([greatest(1071, 462), greatest(462, 1071), greatest(17, 0), greatest(0, 0), greatest(2^64, 6^40)]);
```

Output:

```text
[21,21,17,0,2^40]
```

### Fibonacci sequence (`rosetta/seasoned/Fibonacci_sequence.rud`)

```text
[rud1]
/* Rosetta Code: Fibonacci sequence (fast doubling: about log2(n) steps) */
my
( fib2(n)=                                         \\ [F(n), F(n + 1)]
  if
  ( !n
  , [0, 1]
  , my([a, b]= ._self(n // 2), c= a * (2 * b - a), d= a^2 + b^2);
    if(n % 2, [d, c + d], [c, d])
  )
, fib(n)= fib2(n)[0]
);
say([fib(n) |n <- [0..20]]);
say(fib(100));
```

Output:

```text
[0,1,1,2,3,5,8,13,21,34,55,89,144,233,377,610,987,1597,2584,4181,6765]
354224848179261915075
```

### Hailstone sequence (`rosetta/seasoned/Hailstone_sequence.rud`)

```text
[rud1]
/* Rosetta Code: Hailstone sequence */
my
( step(n)= if(n % 2, 3 * n + 1, n / 2)
, hailstone(n)= if(1 == n, [1], [n] ~ ._self(step(n)))
, longest(N)=           /* [n, length] of the longest sequence with n <= N */
    [[x[n:].v, x[size:].v] |x <- sort.[by: -_1[size:].v, size: 1]([[n: n, size: #hailstone(n)] |n <- [1 .. N]])][0]
, h= hailstone(27)
);
say(#h, " elements: ", h[<4], " ... ", h[-4 .. -1]);
say(longest(703));
```

Output:

```text
112 elements: [27,82,41,124] ... [8,4,2,1]
[703,171]
```

### Reverse a string (`rosetta/seasoned/Reverse_a_string.rud`)

```text
[rud1]
/* Rosetta Code: Reverse a string (by characters) */
say(reverse("asdf"));
say(reverse("møøse"));
```

Output:

```text
fdsa
esøøm
```

### A+B (`rosetta/seasoned/A+B.rud`)

Its standard input is `rosetta/in/A+B.in`.

```text
[rud1]
/* Rosetta Code: A+B */
my(numbers(s)= [int(w) |w <- splitw(s)]);
say(numbers(str(stdin)).sum());
```

Input:

```text
 2  -3 
```

Output:

```text
-1
```

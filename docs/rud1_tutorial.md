# rud1 step by step: the Ruddles keep their papers

<small>(v0.5.80aw; released: 0.4.0)</small>

*This document speaks from the future: it shows rud1 as of its first fully operating
release, `v2.0.0`. A program that today's prototype does not run yet carries the mark 🚧 after its first
line; every other program runs on it as shown. What is not built yet is listed in the document "Not yet".*

Layout: every opening bracket starts its line with its first item, commas lead, every closing bracket stands under its opener.

The Ruddles are Ann, the mother, and her two children, Bob and Cas. Ann keeps the family's
papers: deeds, a will, the passwords to the photo archive. She wants the papers safe, and she
wants her children to be able to open them together when she cannot. Dee Holm, the family's notary, is no Ruddle; she helps.
Over these steps we build what they need, one piece of rud1 at a time.

## Numbers that are what they say

Ann leaves a third of everything to each of the three of them, herself included.
Do the thirds add up?

```text
? [1/3 + 1/3 + 1/3, 7 / 2, 2^100]
> [1,3.5,2^100]
```

Exactly 1. A division that does not come out stays a fraction, and a whole number has no
size limit. Nothing is rounded unless you ask. A long whole number is shown short, as the power
it is; its value keeps all 31 digits, and `%d` writes them.

## Data first

The family, as data. Each member is a record, with named parts; `nr` numbers them, for the shares of step 9. A function and a comprehension give their ages:

```text
[rud1]
my
( family=
  [ [name: "Ann", born: 1961, nr: 1]
  , [name: "Bob", born: 1990, nr: 2]
  , [name: "Cas", born: 1993, nr: 3]
  ]
);
my(age(m, year)= year - m[born:].v);
say([[m[name:].v, age(m, 2026)] | m <- family]);
```

```text
[["Ann",65], ["Bob",36], ["Cas",33]]
```

The names `name`, `born` and `nr` are written three times. Once the records are plain, the same
list can be written with the names once: the plain rows first, then each row spread into the
placeholders `_1` to `_3`:

```text
? my
  ( people= [ ["Ann", 1961, 1], ["Bob", 1990, 2], ["Cas", 1993, 3] ]
  , family= [ [name: _1, born: _2, nr: _3] |@ people ]
  );
```

Records like these also come ready-made from a database: a query gives one record per row,
named by the columns. The steps below use `family`.

## When the answer is not a number

How many years before Bob was born was Ann born? Written backwards:

```text
[rud1]
my(born= 1990);
say(1961 - born);
```

```text
```

Standard error:

```text
004.rud:2:5 error 1961 - 1990 is below 0, no nat: write +a - b, or give it a slot of the type int, my(int d= a - b), known when compiled [E0dc916]
```

A `nat` is a natural number; it has no -29. rud1 does not hand you a wrong number: it
stops at the subtraction and says what to write. Here it knows both years before the program runs, so it does not even
start. Say that a negative is meant:

```text
[rud1]
my(born= 1990);
say(int(1961) - born);
```

```text
-29
```

## Text counts what you see

Cas signs her messages with a family emoji:

```text
[rud1]
my(f= "👨\u{200d}👩\u{200d}👧");
say([#f, #f._codepoint(), #[byte](f)]);
```

```text
[1,5,18]
```

One thing on the screen, five code points, eighteen bytes. `#` counts what you see; the other
counts are views you ask for by name: `_codepoint()` reads the text as code points,
`_bytes()` as bytes.

## A secret in pieces

Ann's archive password is a number; take 3 to keep it short. She wants any two of her
children plus the notary, or herself, to be able to rebuild it, and no single person to see it.
Shamir's trick: hide the secret as the constant term of a polynomial, hand out points on it.

```text
[rud1]
my
( secret= 3
, f(x)= secret + 5*x + 7*x^2
, shares= [[x, f(x)] | x <- [1, 2, 3]]
);
say(shares);
```

```text
[[1,15], [2,41], [3,81]]
```

Any three points fix a curve of degree 2, so three shares rebuild the polynomial, and its value
at 0 is the secret. In exact fractions, Lagrange's formula fits on a screen:

```text
[rud1]
my
( secret= 3                                \\ as above
, f(x)= secret + 5*x + 7*x^2
, shares= [[x, f(x)] | x <- [1, 2, 3]]
, at_zero(pts)=
  fold
  ( pts
  , (s, p) -> s + p[1] * fold
    ( pts
    , (a, q) -> if(q[0] == p[0], a, a * q[0] / (int(q[0]) - p[0]))
    , 1
    )
  , 0
  )
);
say(at_zero(shares));
```

```text
3
```

Leave out the `int(…)` and it ends in that same error, as in step 3: `q[0] - p[0]` goes below
zero on `nat`s. The error caught the mistake before it became a wrong secret.

## Rules as data

Ann writes her rule: herself, or Dee together with one of her children.
A rule is a record, built by two small functions, and judged by a third:

```text
[rud1]
my
( has(L, x)= #[1 | h <- L, h == x] > 0
, who(n)= [who: n]
, need(k, L)= [any: k, of: L]
, rule=
  need
  ( 1
  , [ who("Ann")
    , need
      ( 2
      , [ who("Dee")
        , need(1, [who("Bob"), who("Cas")])
        ]
      )
    ]
  )
, meets(r, here)=
  if
  ( [key](r) == ["who"]
  , has(here, r[who:].v)
  , #[1 | p <- r[of:].v, ._self(p, here)] >= r[any:].v
  )
);
my(groups= [["Bob", "Cas"], ["Dee", "Cas"], ["Ann"]]);
for(g <- groups, ._sayf("%s: %s", g, meets(rule, g)));
```

```text
["Bob","Cas"]: False
["Dee","Cas"]: True
["Ann"]: True
```

The loop needs no name for its element: without one, `_1` is the element, also as
an argument of `meets(…)`, which asks for a value and no function:

```text
[rud1]
my
( has(L, x)= #[1 | h <- L, h == x] > 0
, who(n)= [who: n]
, need(k, L)= [any: k, of: L]
, rule=
  need
  ( 1
  , [ who("Ann")
    , need
      ( 2
      , [ who("Dee")
        , need(1, [who("Bob"), who("Cas")])
        ]
      )
    ]
  )
, meets(r, here)=
  if
  ( [key](r) == ["who"]
  , has(here, r[who:].v)
  , #[1 | p <- r[of:].v, ._self(p, here)] >= r[any:].v
  )
);
my(groups= [["Bob", "Cas"], ["Dee", "Cas"], ["Ann"]]);
for(groups, ._sayf("%s: %s", _1, meets(rule, _1)));
```

Shortest of all, the `@` of the spread in front of the list, which calls
`._sayf` once for each element:

```text
[rud1]
my
( has(L, x)= #[1 | h <- L, h == x] > 0
, who(n)= [who: n]
, need(k, L)= [any: k, of: L]
, rule=
  need
  ( 1
  , [ who("Ann")
    , need
      ( 2
      , [ who("Dee")
        , need(1, [who("Bob"), who("Cas")])
        ]
      )
    ]
  )
, meets(r, here)=
  if
  ( [key](r) == ["who"]
  , has(here, r[who:].v)
  , #[1 | p <- r[of:].v, ._self(p, here)] >= r[any:].v
  )
);
@[ ["Bob", "Cas"], ["Dee", "Cas"], ["Ann"] ]
 ._sayf("%s: %s", _1, meets(rule, _1));
```

Bob and Cas together are not enough; Dee with Cas is; Ann alone is. rud1 has no word for
"is in the list''; `has` is ours, three lines up, and could be any test we like. `meets` calls itself
as `._self`: a function names itself by that word, so a rename never misses a place.

## The real thing: a prime field

With whole numbers, a share gives away something about the secret. Shamir works in a prime
field: every number taken modulo a prime `p`. rud1 has that as a value, `Mod(n, p)`, and the
arithmetic follows it; a division is the inverse modulo `p`, and the code of step 5 hardly changes:

```text
[rud1]
my
( p= 2^61 - 1                             \\ a Mersenne prime
, secret= Mod(271828182845904523, p)      \\ the first digits of e
, a= Mod(1618033988749894848, p)          \\ of the golden ratio
, b= Mod(1414213562373095048, p)          \\ of the square root of 2
, f(x)= secret + a*x + b*x^2
, shares= [[x, f(x)] | x <- [1, 2, 3]]
, at_zero(pts)=
  fold
  ( pts
  , (s, q) -> s + q[1] * fold
    ( pts
    , (m, r) -> if(r[0] == q[0], m, m * r[0] / (Mod(r[0], p) - q[0]))
    , 1
    )
  , 0
  )
);
say(shares[0]);
say(at_zero(shares) == secret);
say(at_zero([shares[2], shares[0], shares[1]]) == secret);
```

```text
[1,Mod(998232724755200468, 2305843009213693951)]
True
True
```

The order of the shares does not matter. The numbers are digits of known constants, fixed here, so the output can be shown; Ann's real ones come from `random(p)`.

## Ids that never mix

Ann numbers the holders and the papers. Both are whole numbers, and that is the danger: a
holder's number where a paper's belongs is still a number, and nothing would notice. So each
gets a type of its own, made `new` from `nat`:

```text
[rud1]
type HolderId = new nat;
type PaperId = new nat;
my
( bob= HolderId(2)
, will= PaperId(2)
);
say(bob === HolderId(2));
say(bob === will);
say(nat(bob) == nat(will));
```

```text
True
False
True
```

A `new` type keeps the values and nothing else: no implicit cast either way, only `==`, `===`
and the two conversions. Mixing them is caught before the program runs:

```text
[rud1]
type HolderId = new nat;
type PaperId = new nat;
my
( bob= HolderId(2)
, will= PaperId(2)
);
say(bob == will);
say(bob + 1);
```

```text
```

Standard error:

```text
014.rud:7:5 error == of a HolderId and a PaperId
```

`bob === will` is simply False, as `1 === True` is: two values of different types are never
identical. `==` and `+` would need a meaning across the types, and there is none, so they are
errors. `nat(bob)` is the way back, written out where it is meant.

## Each share to its own file

Every holder gets a file with their share. Writing files changes the world outside the
program, so rud1 first runs dry: it shows what it would write and writes nothing.

```text
[rud1]
use(format);
my
( people= [ ["Ann", 1961, 1], ["Bob", 1990, 2], ["Cas", 1993, 3] ]   \\ as in step 2
, family= [ [name: _1, born: _2, nr: _3] |@ people ]
, p= 2^61 - 1
, secret= Mod(floor(exp(1) * 10^17), p)       \\ e: 271828182845904523
, a= Mod(floor((1 + sqrt(5))/2 * 10^18), p)   \\ φ: 1618033988749894848 (golden ratio)
, b= Mod(floor(sqrt(2) * 10^18), p)           \\ 1414213562373095048
, f(x)= secret + a*x + b*x^2
, holders= [[name: m[name:].v, x: m[nr:].v] | m <- family]
);

for
( h <- holders
, fs.write
  ( h[name:].v ~ ".share"
  , format.sprintf("%d %d\n", h[x:].v, lift(f(h[x:].v)))
  )
);
```

```text
```

Standard error:

```text
didn't execute fs.write("Ann.share", 21 bytes) at 015.rud:15:3 [dry.run.held]
didn't execute fs.write("Bob.share", 22 bytes) at 015.rud:15:3 [dry.run.held]
didn't execute fs.write("Cas.share", 22 bytes) at 015.rud:15:3 [dry.run.held]
```

```text
$ trud1 -w=1 015.rud
$ cat Ann.share
1 998232724755200468
```

The polynomial is the one of step 7. `-w=1` makes the run wet: now the files are written.

## A child-process: a paper's fingerprint

Dee wants to know later that the will was not changed. Its SHA-256 hash is its fingerprint;
`shasum` computes it, as a child-process whose output rud1 reads through a pipe.

```text
[rud1]
my
( paper= "will.txt"
, c= ["/usr/bin/shasum", "-a", "256", paper]._run(out: pipe())
, line= c.out._read()
, st= c._await()
);
if
( st
, ._sayf("shasum failed: %s", st)
, ._sayf("%s: %s", paper, line._splitw()[0])
);
```

With `-w=1`:

```text
will.txt: 9e045e4b23d45c21a72cdec4e8ace921604a7b9ad07a6abdeafeec4b3d07767b
```

Starting a child-process is also an effect held in a dry run: without `-w=1` the child is not
started, and its output is the end of data, `<eod>`.

## Tasks: ask everyone at once

To open the papers, the holders hand in their shares. Rather than one after the other, rud1
asks all three at once, each as a task, and waits for the answers; a holder who does not
answer within two seconds ends that task with an error instead of a wait forever.

```text
[rud1]
my
( people= [ ["Ann", 1961, 1], ["Bob", 1990, 2], ["Cas", 1993, 3] ]   \\ as in step 2
, family= [ [name: _1, born: _2, nr: _3] |@ people ]
, holders= [m[name:].v | m <- family]
, ask(name)= fs.read(name ~ ".share")
);

my.mut(asked= []);
for(h <- holders, asked~= [task([do: () -> ask(h), timeout: 2])._run()]);
for(t <- asked, print(t._await()));
```

With `-w=1`:

```text
1 998232724755200468
2 2247221382196992558
3 1712951145957586842
```

The tasks are started in a `for` loop, not in a comprehension: a comprehension is pure, and
reading a file is not. A task that runs past its timeout gives `the timeout expired [timeout.expired]` where it is awaited.

## Over the network: Dee hands out a share

Dee keeps the share files and answers a holder who asks by name. A listening socket is a
handle whose reads are connections; it listens on this machine only (127.0.0.1) unless told
otherwise. Bob asks from a task of his own, so both sides run in one program here.

```text
[rud1]
my(srv= open(listen: [port: 8765]));

\\ Bob asks for his share, in a task of his own
my
( ask(name)=
  { my(c= open(tcp: [host: "127.0.0.1", port: 8765]));
    c._say(name);
    my(share= str(c));
    c._close();  \\ superfluous explicit close
    share
  }
, bob= task(() -> ask("Bob"))._run()
);

\\ Dee's side: one request, a holder's name, answered with that holder's share
my
( c= srv._read(timeout: 5)
, name= c._str.chomp()
);
c._print(fs.read(name ~ ".share"));
c._close();  \\ close early, because we should

print(bob._await());
```

With `-w=1`:

```text
2 2247221382196992558
```

The listener belongs to the code that opened it: a task cannot read another's handle
(`handle.not_owner`), so Dee serves from the main program and Bob connects from his task.
`srv._read(timeout: 5)` waits at most five seconds for a connection.

## A page of holders: raw inside, escaped when rendered

Dee puts the list of holders on a small web page for the family. Cas, fond of a flourish, is on
file as `Cas <the brave>`. Pasted into HTML as it is, `<the brave>` would be read as a
tag and quietly vanish from the page; Dee's own firm, `Dee & co`, would make a broken
entity. Type the values: much higher quality code. An `html` keeps each value as it is,
and each place of the page writes it only when the page is rendered (`say`, `%s`,
`str(x)`), so no escape is forgotten and none is done twice. An element is a record:
`[tag: li, part: h]` is the element `li` with the value inside, and a list of them is
a comprehension.

```text
[rud1]
use(html);
my(holders= ["Ann", "Bob", "Cas <the brave>", "Dee & co"]);
say(html([tag: ul, part: [[tag: li, part: h] | h <- holders]]));
```

```text
<ul><li>Ann</li><li>Bob</li><li>Cas &lt;the brave></li><li>Dee &amp; co</li></ul>
```

Nothing lets text into the page unescaped, and there is no tag `script` or
`style`, whose text no place escapes. An address is a place of its own: a link to
`javascript:` is refused, however it is written (in capitals, with a tab inside), so Dee
hears of it before the family does:

```text
[rud1]
use(html);
my(home= "JavaScript:alert('hi')");
say(html([tag: a, href: home, part: "Cas"]));
```

```text
```

Standard error:

```text
we exited <error("html.address.scheme(\"javascript\"): \"javascript\" is none of \"\", \"http\", \"https\", \"mailto\"")> at lib/___0/__m/html.rud:173:56
  in html.address at lib/___0/__m/html.rud:173:56
  in in_value at lib/___0/__m/html.rud:173:47
  in attribute at lib/___0/__m/html.rud:150:15
  in element at lib/___0/__m/html.rud:132:23
  in in_text at lib/___0/__m/html.rud:194:5
  in html at lib/___0/__m/html.rud:193:3
  in html at lib/___0/__m/html.rud:183:3
  in 020.rud:3:5
  in say at 020.rud:3:1
```

The same holds for a URL (`url("/search").query("q", term)`, percent-encoded) and for SQL
(`sql("… WHERE name = ?", [name])`: a value beside the text, a table's name a `sql.table`): each context its own type, a value nested
in another rendered inside-out, `html([tag: a, href: url("/search").query("q", term), part: "find"])`.

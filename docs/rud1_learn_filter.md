# Learn rud1, step 4: a first real script

<small>(v0.5.80j; released: 0.4.0)</small>

A filter reads standard input and writes standard output, so it fits in a pipe with the
other tools. This one tells which words come most often, as `tr -s ' ' '\n' | sort | uniq -c
| sort -rn | head -3` does.

The data first:

`poem.txt`:

```
the cat sat on the mat
the dog sat on the log
```

The script:

`topn.rud`:

```
#!/usr/bin/env rud1
/* topn.rud: the words of standard input that come most often, each with its count, as
   tr -s ' ' '\n' | sort | uniq -c | sort -rn | head does; -n how many (3 if not given) */
my(o= opts(._sys.args, [n: [short: "n", type: uint(), default: 3]]));
my.mut(seen= [:]);
for(line <- stdin, for(word <- str.splitw(str.to_lowercase(line)), seen[word]= guard(seen[word], 0) + 1));
my(counted= [[word: e.k, count: e.v] | e <- seen]);
my(by_count(a, b)= if(a.count != b.count, cmp(b.count, a.count), cmp(a.word, b.word)));
my(shown= min(o.n, #counted));
if(0 < shown, for(x <- sort(counted, by_count)[0 .. shown - 1], ._sayf("%3d %s", x.count, x.word)));
0;
```

Run it:

```
$ rud1 topn.rud < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
```

```
$ rud1 topn.rud -n 5 < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
  1 cat
  1 dog
```

Line by line:

- `opts` reads the options: `-n 5` gives `o.n` the value 5; without it, 3.
- `seen` is a dictionary from a word to its count; `guard(seen[word], 0)` is 0 for a word not
  seen yet (reading a missing key gives a state, and `guard` gives the fallback).
- `[[word: e.k, count: e.v] | e <- seen]` is a list comprehension: one element for each entry
  of `seen`, its key `k` and value `v` given names.
- `sort` takes a comparison; `cmp(b.count, a.count)` puts the larger count first.
- The last `0;` is the status: a script ends with the value of its last statement.

No input at all is fine too:

```
$ printf '' | rud1 topn.rud
```

Nothing to count, nothing written, status 0.

## The same, tighter

The script works, so now it can lose some weight. Here is `topn.rud` again, as the front page
has it: the same job in fewer moves.

`topn.rud`:

```
#!/usr/bin/env rud1
\\ topn (filter)

my(o= opts(._sys.args, [n: 3]), .mut seen= [:0]);

for
( line <- stdin
, [seen[w]+= 1 |w <- line._to_lowercase.splitw()]
);

my
( counted= [[word: e.k, count: e.v] | e <- seen]
, .pure by_count(a, b)= if(a.count != b.count, cmp(b.count, a.count), cmp(a.word, b.word))
, shown= min(o.n, #counted)
);

if
( 0 < shown
, for
  ( x <- sort(counted, by_count)[0 .. shown - 1]
  , ._sayf("%3d %s", x.count, x.word)
  )
);
0; \\ exit
```

It answers as before:

```
$ rud1 topn.rud < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
```

What changed:

- `[n: 3]`: an option given just its default; the type comes from the 3, and `-n` from the name.
- `.mut seen` inside the one `my(…)`: a single word marks the one name that changes, the rest
  stay fixed.
- `[:0]` is a dictionary that reads 0 for a word it has not seen yet, so counting is just
  `+= 1`, and the `guard` from before can go home.
- `[seen[w]+= 1 | w <- …]` walks the words of a line as a comprehension does; here only the
  counting matters.
- `line._to_lowercase.splitw()` reads left to right: the line, in lower case, split into words.
- `.pure` promises that `by_count` gives the same answer for the same pair, every time, which is
  what `sort` counts on; the compiler keeps the promise checked, and blames the function the day
  it reads the clock or writes a line.
- `\\ exit` is a comment: the `0;` at the end is still the status.

Neither form is the right one: the first says each step out loud, the second trusts you with
the shortcuts. Write the first until the second reads as easily.

## The same, in the fewest lines

One more squeeze, for the fun of it. `topn_short.rud` does the same job and fits on a postcard:

`topn_short.rud`:

```
#!/usr/bin/env rud1
my(o= opts(._sys.args, [n: 3]), .mut seen= [:0]);
[[seen[w]+= 1 |w <- _1._to_lowercase.splitw()] | stdin];
my(by_count(a, b)= if(a.v != b.v, cmp(b.v, a.v), cmp(a.k, b.k))
, shown= min(o.n, #seen)
);
or(0 < shown, exit(0));
[sayf("%3d %s", _1.v, _1.k) | sort([[k: _1.k, v: _1.v] | seen], by_count)[0 .. shown - 1]];
0; \\ exit
```

Same answers, and an empty input still ends quietly with status 0:

```
$ rud1 topn_short.rud < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
```

```
$ printf '' | rud1 topn_short.rud
```

What changed:

- `[… | stdin]` is a comprehension over standard input itself: each line is `_1`, so the loop
  needs no name for it.
- `or(0 < shown, exit(0))` is the early way out: when there is nothing to show, the script
  leaves right there, and the rest can assume there is.
- `[k: _1.k, v: _1.v]` builds a small record per entry first, because sorting the record
  `seen` itself would sort its values and leave the words behind.
- `[sayf(…) | …]` prints from a comprehension; the list it makes is never used, only the lines
  it writes.

Handy for a one-off; for a script someone else will read next year, the first form is the
kinder one.

That is the learning path. From here: the [tutorial](rud1_tutorial.html) walks through rud1 in
13 steps, the [introduction](rud1_introduction.html) shows what the first release holds, and
the [reference](rud1_reference.html) has every function with its examples.

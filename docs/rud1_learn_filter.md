# Learn rud1, step 4: a first real script

<small>(v0.5.80g; released: 0.4.0)</small>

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

`top.rud`:

```
#!/usr/bin/env rud1
/* top.rud: the words of standard input that come most often, each with its count, as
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
$ rud1 top.rud < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
```

```
$ rud1 top.rud -n 5 < poem.txt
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
$ printf '' | rud1 top.rud
```

Nothing to count, nothing written, status 0.

That is the learning path. From here: the [tutorial](rud1_tutorial.html) walks through rud1 in
13 steps, the [introduction](rud1_introduction.html) shows what the first release holds, and
the [reference](rud1_reference.html) has every function with its examples.

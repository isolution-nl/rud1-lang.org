# Learn rud1, step 4: a first real script

<small>(v0.5.80bd; released: 0.5.80az)</small>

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
 | tr -s ' ' '\n' | sort | uniq -c | sort -rn | head does; -n how many (3 if not given)
 */
my(o= opt(sys.arg, [n: 3]));
my.mut(seen= [:0]);
for(line <- stdin, for(word <- splitw(lower(line)), seen[(word):]+= 1));
my(best= sort.[by: e -> [-e.v, e.k], size: o[n:].v](seen));
my(row= [f"%3d %s\n".(count, word) |[word, count] <- best]);
print(join(row, ""));
0;  \\ explicit exit-value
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

- `opt` reads the options: `[n: 3]` is an option given by its default, a whole number as 3 is;
  `-n 5` gives `o[n:].v` the value 5.
- `seen` is a dictionary from a word to its count; `[:0]` makes it read 0 for a word not seen
  yet, so counting is just `+= 1`. A key that comes from data stands in parentheses, `[(word):]`.
- `sort.[by: …]` sorts by what the function gives for each entry `e`, its key `e.k` and its
  value `e.v`: first the count, the larger one first (that is the `-`), then the word.
- `size: o[n:].v` says how many are wanted, at most. It is known before the sort starts, so `sort`
  keeps only the best few while it reads, instead of putting all the words of a library in
  order for three of them. Fewer words than that is fine too.
- `[… |[word, count] <- best]` walks the best ones, gives the key and the value of each a name, and
  makes a line of them: `f"…"` is a format, called with what goes into its fields, `%3d` a number three wide and
  `%s` a text. The walk makes the texts, it writes nothing.
- `print` writes, once and last: until then everything is data, to be looked at, counted or tested.
- The last `0;` is the status: a script ends with the value of its last statement.

No input at all is fine too:

```
$ printf '' | rud1 topn.rud
```

Nothing to count, nothing written, status 0.

## What comes in, by its type

Standard input is a source of lines, and you read by saying which type you want. There is no
read function to look up: the cast you already know does it.

| You write | You get |
|---|---|
| `str(stdin)` | the next line, with its line end |
| `uint(stdin)` | the number on the next line |
| `my(str name= stdin)` | the same, by the type of the name |
| `[uint](stdin)` | the numbers on all the lines that are left |
| `for(line <- stdin, …)` | the lines, one at a time |
| `str(stdin.[sep: null])` | all that is left, as one text |

```
$ printf '3\n4\n5\n' | rud1 -e 'sum([uint](stdin))'
```

Output:

```text
12
```

```
$ printf 'Ann\n42\n' | rud1 -e 'my(str name= stdin, uint age= uint(stdin)); [chomp(name), age]'
```

Output:

```text
["Ann",42]
```

A file reads the same way: put `open("poem.txt")` where `stdin` stands.

## The same, tighter

The script works, so now it can lose some weight, and learn a trick. Here is `topn.rud` again, as the
front page has it.

`topn.rud`:

```
#!/usr/bin/env rud1
\\ topn: the words that come most often
\\ --ties: also those with the same count
my
( o= opt(sys.arg, [n: 3, ties: False])
, .mut seen= [:0]
);

\\ count the words, line by line
[[seen[(_1):]+= 1 |splitw(lower(_1))] |stdin];

sort.
[ by: [-_1.v, _1.k]
, size: o[n:].v
, tie: o[ties:].v
, tie.column: -1
](seen);

[sayf("%2$3d %1$s", @_1) |seen];

0;  \\ explicit exit-value
```

It gives the same answer, and with `--ties` it also shows the words that come as often as the last
one:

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
$ rud1 topn.rud -n 2 --ties < poem.txt
```

Output:

```text
  4 the
  2 on
  2 sat
```

What changed:

- `ties: False`: a default that is `False` makes an option without a value, `--ties`.
- `.mut seen` inside the one `my(…)`: a single word marks the one name that changes, the rest
  stay fixed.
- `[… |stdin]` walks standard input as a comprehension does, each line being `_1`; the one inside
  it walks the words of that line, its own `_1`.
- `splitw(lower(_1))` reads from the inside out: the line, in lower case, split into words.
- `sort.[by: …](seen);`, a statement of its own, sorts `seen` itself and keeps in it what is left.
- `tie: o[ties:].v, tie.column: -1`: "cat" and "log" may come equally often, and then the alphabet alone decides
  which one is shown. With `--ties` nobody is left out: all that equal the last one stay, by
  everything `by:` gives but the last thing, the word.
- `@_1` hands the key and the value of an entry to the format, which takes them by number: `%2$3d`
  the second, `%1$s` the first.
- `[sayf(…) |seen];`, a walk that is a statement of its own, may write: one line after the other, in order.
- The `0;` at the end is still the status. To come: a script that ends so well does not need it.

Neither form is the right one: the first says each step out loud, the second trusts you with
the shortcuts. Write the first until the second reads as easily.

That is the learning path. From here: the [tutorial](rud1_tutorial.md) walks through rud1 in
13 steps, the [introduction](rud1_introduction.md) shows what rud1 holds, and
the [reference](rud1_reference.md) has every function with its examples.

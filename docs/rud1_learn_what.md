# Learn rud1, step 1: what rud1 is

<small>(v0.5.80bd; released: 0.5.80az)</small>

rud1, say "Rudi", is a calm programming language: exact numbers, checked before it runs, and
nothing changes until you say so. It is for scripts, for filters on the command line, and for
exact mathematics; its REPL takes after that of pari/gp.

Three things to know before the first line:

- **Numbers are exact.** `1/3` stays a third, `2^100` is a whole number like any other, and
  `sqrt(2)^2` is `2`. A number is rounded only where you write it: `round(2/3, 0.01)`.
- **Checked first.** What can be found before a program runs is found then: a slip in a name, a
  value that nobody reads, a division by zero. What goes wrong later stops the program, and says
  where and why, unless you say what to do instead: `guard(nat("x"), 0)` is `0`.
- **Dry by default.** A script that itself writes or removes disk files, by default only tells
  what it would do. So a script you have not read yet changes none of your files.

A taste, as the REPL shows it (`?` is its prompt, `>` a value):

```
? 1/3 + 1/6
> 0.5
? sqrt(2)^2
> 2
? round(2/3, 0.01)
> 0.67
? [x^2 |x <- [1 .. 10], 0 == x % 3]
> [9,36,81]
? max([3, 8, 5])
> 8
? guard(nat("eight"), 0)
> 0
```

Why so strict? A mistake found before the program runs costs a minute. The same mistake found
later costs a day, and some blame.

Next: [step 2, install](rud1_install.md).

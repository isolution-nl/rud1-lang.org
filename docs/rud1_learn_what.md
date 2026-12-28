# Learn rud1, step 1: what rud1 is

<small>(v0.5.80af; released: 0.4.0)</small>

rud1 (say "Rudi") is a mostly functional programming language with a REPL after pari/gp's. It
is built to be calm to work with: numbers are exact unless you ask otherwise, what can be found
before a program runs is a compile error, and a run changes nothing outside until you say so.

Three things to know before the first line:

- **Values keep what went wrong.** A division by zero, a failed read, an `if` without an else:
  each gives a value in a state (`error`, `undef`, …) that travels on until something looks at
  it. Nothing is thrown, and nothing is dropped silently: a state that nobody looks at stops the
  program with its place.
- **Numbers are exact.** `1/3` stays a third, `2^100` a whole number without a size limit,
  and `sqrt(2)^2` is `2`, not `2.0000000000000004`. A rounded number appears only when you ask
  for one, as with `"%.3f"`.
- **Dry by default.** Writing a file, starting a program: without `-w=1` such an effect is held
  and reported, not done. A script you have not read yet cannot change your files.

A taste, as the REPL shows it (`?` is its prompt, `>` a value):

```
? 1/3 + 1/6
> 0.5
? sqrt(2)^2
> 2
? 2^100 + 1
> 1267650600228229401496703205377
? [x^2 | x <- [1..10], !(x % 3)]
> [9,36,81]
? my(half(n)= if(!(n % 2), n // 2)); [half(10), guard(half(7), "odd")]
> [5,"odd"]
```

Why so strict? Because a mistake found by the compiler costs a minute, and the same mistake
found in production costs a day, and some blame.

Next: [step 2, install](rud1_learn_install.html).

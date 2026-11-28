# rud1: the bare modules

The language's core has the method forms and the `__CORE__` ones; the modules `bare_0*`, rud1's own, give the short spellings over them. Each is loaded by default, so every other document is written with them; a program skips one with `no("bare_002")`, to the end of its block, or with `-p.bare.skip=bare_002` for its source. Trudi loads every one. Each table shows a form with the module and without it. Made from the modules' doc comments.

## `bare_000`: the declaration and the program's end (A98.1)

The core has `__CORE__.my(…)`, with its chain (`__CORE__.my.mut(…)`, `__CORE__.my.sint(…)`, …), and `__CORE__.exit(n)`; this module gives their short spellings, `my(…)` and `exit(n)`. `my` stays a reserved word, one fixed meaning.

A scope's rules come from the core, from where they stand to the end of the block and in the blocks inside it, tightened only (`mut= True` below a `False` is a compile error): `__CORE__.my.words(mut= False)` forbids a word of a binding (`mut`, `once`, `alias`), the error "'.mut' is forbidden in this scope"; `mut= False` forbids `.once` too, a `.once` being a change, so a scope without `mut` is pure. `__CORE__.exit.allowed(False)` refuses the program's end there: an `exit(n)` written in the scope gives the error "exit is refused in this scope" back instead, as a library's scope wants. rud1's own startup and modules are not bound by a program's rules. Naming rules (a prefix, a case per kind of name) are style, left to a site's `tidy` check outside the compiler (A98.2).

Skipped, `my(x= 1)` gives "undeclared 'my'", `exit(1)` "undeclared 'exit'".

| With `bare_000` | Without |
|---|---|
| `my(x= 1)` | `__CORE__.my(x= 1)` |
| `my.mut(i= 0)` | `__CORE__.my.mut(i= 0)` |
| `my(.alias up= str.to_uppercase)` | `__CORE__.my(.alias up= str.to_uppercase)` |
| `exit(n)` | `__CORE__.exit(n)` |

## `bare_001`: the bare I/O on the standard handles (A105)

The core has the standard handles' methods only: `stdout._say(…)`, `stdout._print(…)`, `stdout._write(s)`, `stdin._read()`, `stdin._read_line()`, and `stdout._flush()`, `stdout._buffer(m)`; this module gives the bare spellings, each another way of writing its method. Inside a DEBUG block `say` and `print` are the debug handle's (A76.2).

A leading `._` names the language's own (2026-11-26): `._self`, `._leave`, `._timeout`, `._now`, …, and the core's and this module's top names, `._say(…)` this module's `say` even where a program binds its own; skipped, `._say(1)` gives "undeclared '._say'".

Skipped, `say(1)` gives "undeclared 'say'"; a program may still bind one of the names itself: `my(say(@v)= stdout._say("> ", @v))`.

| With `bare_001` | Without |
|---|---|
| `say(a, b)` | `stdout._say(a, b)` |
| `print(a, b)` | `stdout._print(a, b)` |
| `write(s)` | `stdout._write(s)` |
| `read()` | `stdin._read()` |
| `read_line()` | `stdin._read_line()` |

## `bare_002`: the bare control forms (A87.1, A87.6, A87.7, A105)

The core has the methods only; this module gives their bare spellings, each another way of writing its method, read by the compiler with the method's laziness (`and(a, b)` evaluates `b` only where `a` is True).

Skipped, `if(c, a, b)` gives "undeclared 'if'"; a program may still bind one of the names itself: `my(for(a, b, s)= [a .. b]._for(s))`.

| With `bare_002` | Without |
|---|---|
| `if(c, a, b)` | `c._if(a, b)` |
| `if(c1, a, c2, b, e)` | `c1._if(a, c2, b, e)` (flat, as `elsif`; AQ) |
| `while(c, s)` | `{c}._while(s)` |
| `until(c, s)` | `{c}._until(s)` |
| `for(x <- L, s)` | `L._for((x) -> s)` (a lambda assigns no outer `mut`: a loop that does is a `{…}.while` or a fold) |
| `for(i= a, b, s)` | `[a .. b]._for((i) -> s)` |
| `and(a, b, c)` | `a._and(b, c)` (short-circuit on the first) |
| `or(a, b, c)` | `a._or(b, c)` (short-circuit on the first) |
| `not(a)` | `a._not()` (or `!a`) |
| `xor(a, b)` | `a._xor(b)` |
| `guard(x, h)` | `x._guard(h)` |

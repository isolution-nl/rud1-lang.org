# rud1: the bare modules

<small>(v0.5.80ah; released: 0.4.0)</small>

The language's core has the method forms and the `__CORE__` ones, and every method its bare name, made from its definition: `f(x, …)` is `x._f(…)`. The modules `bare_0*`, rud1's own, give the few short names no definition of a method says. Each is loaded by default, so every other document is written with them; a program skips one with `no(bare_002)`, to the end of its block, or with `-p.bare.skip=bare_002` for its source. Trudi loads every one. Each table shows a form with the module and without it. Made from the modules' doc comments.

## `bare_000`: embed and the name spaces env, fs, process, sys (A98.1; queue 175)

Every method of the language has its bare name by itself (ASH addition 104): `f(x, …)` is `x._f(…)`, the value first, `sort(L)` is `L._sort()`, `fold(L, f, a)` is `L._fold(f, a)`, `exit(n)` ends the program. No list says so, the definitions do. The bare modules give only what no method of a value says: this one `embed(…)` (with `embed.dir(…)`), the core's `._embed(…)`, and the name spaces `env`, `fs`, `process` and `sys`. `my(…)`, with its chain (`my.mut(…)`, `my.sint(…)`, …), `use(…)` and `no(…)` are the core's own names (T04, batch 111): reserved, one fixed meaning, there whether this module is loaded or not. So are the types, `str`, `uint`, `list`, the short `int`, `nat`, `rat`, the native `s8` to `s128` and `u1` to `u128` (batch 117).

A scope's rules come from the core, from where they stand to the end of the block and in the blocks inside it, tightened only (`mut= True` below a `False` is a compile error): `._my.words(mut= False)` forbids a word of a binding (`mut`, `once`, `alias`), the error "'.mut' is forbidden in this scope"; `mut= False` forbids `.once` too, a `.once` being a change, so a scope without `mut` is pure. `__CORE__.exit.allowed(False)` refuses the program's end there: an `exit(n)` written in the scope gives the error "exit is refused in this scope" back instead, as a library's scope wants. rud1's own startup and modules are not bound by a program's rules. Naming rules (a prefix, a case per kind of name) are style, left to a site's style check outside the compiler, `rud1 --check-style` (A98.2).

Skipped, `embed("f")` gives "undeclared 'embed'"; `._embed("f")` names it for sure.

| With `bare_000` | Without |
|---|---|
| `embed("data.txt")` | `._embed("data.txt")` |
| `embed.dir("data")` | `._embed.dir("data")` |
| `env.get(k)` | `._env.get(k)` (as [key](._env)) |
| `fs.read(p)` | `._fs.read(p)` (as the other fs. functions) |
| `process.[start:]` | `._process.[start:]` |
| `sys.arg` | `._sys.arg` (the program's arguments; the same for sys.program, sys.exit.max, sys.signal.kill, sys.fd.max and the clock, sys.now()) |

## `bare_001`: the bare I/O on the standard handles (A105)

The core has the standard handles' methods only: `._stdout._say(…)`, `._stdout._print(…)`, `._stdout._write(s)`, `._stdin._read()`, `str(stdin)` (its next item, ASH 97; the items to the end are `[str](stdin)`, ASH 87), and `._stdout._flush()`; this module gives the bare spellings, each another way of writing its method; `sayf` and `printf` too, for `._stdout._sayf(f, …)` and `._stdout._printf(f, …)` (ALS, 2026-12-09, the author: "Where our bare say exists, our bare sayf should always also exist."). Inside a DEBUG block `say`, `print`, `sayf` and `printf` are the debug handle's (A76.2).

A leading `._` names the language's own (2026-11-26): `._self`, `._leave`, `._timeout`, `._now`, …, and the core's and this module's top names, `._say(…)` this module's `say` even where a program binds its own; skipped, `._say(1)` gives "undeclared '._say'".

The standard handles themselves, `stdin`, `stdout`, `stderr`, are this module's too (queue 175, the author, 2026-12-02), the core's `._stdin`, `._stdout`, `._stderr`; and `pipe()` (AOD addition 4, queue 363), the core's `._pipe()`.

Skipped, `say(1)` gives "undeclared 'say'", `stdout._say(1)` "undeclared 'stdout'"; `._stdout._say(1)` names it for sure, and a program may still bind one of the names itself: `my(say(@v)= ._stdout._say("> ", @v))`.

| With `bare_001` | Without |
|---|---|
| `say(a, b)` | `._stdout._say(a, b)` |
| `print(a, b)` | `._stdout._print(a, b)` |
| `sayf(f, a)` | `._stdout._sayf(f, a)` |
| `printf(f, a)` | `._stdout._printf(f, a)` |
| `write(s)` | `._stdout._write(s)` |
| `read()` | `._stdin._read()` |
| `stdout` | `._stdout` (the standard handles, as stdin, stderr) |
| `pipe()` | `._pipe()` (a fresh anonymous pipe at a child-process's start, cmd._run(out: pipe()) (AOD addition 4, queue 363); in a task's fd: list a two-way one; at 3 and up a plain pipe() is a pipe the child reads, the starter writing, ._pipe.writer() one the child writes, ._pipe.reader() the default written out (APP, queue 431)) |

## `bare_002`: the loops and the jumps (A87.1, A87.6, A87.7, A105)

The core has the methods only; this module gives the bare spellings no definition of a method says: `for(x <- L, s)` binds a name, `while(c, s)` takes its condition again each round, and a jump belongs to no value. The other forms, `if(c, a, b)`, `and(a, b)`, `guard(x, h)`, `is_defined(x)`, are methods and have their bare names by themselves (ASH addition 104), with the method's laziness (`and(a, b)` evaluates `b` only where `a` is True).

Skipped, `while(c, s)` gives "undeclared 'while'", `defer(e)` "undeclared 'defer'"; a program may still bind one of the names itself: `my(for(a, b, s)= [a .. b]._for(s))`.

| With `bare_002` | Without |
|---|---|
| `while(c, s)` | `{c}._while(s)` |
| `do {e} until c` | `{e}._do.until(c)` (the block first, its own scope, then the stop condition c, outside it (APY); gp's until(c, s) went) |
| `for(x <- L, s)` | `L._for((x) -> s)` (a lambda assigns no outer `mut`: a loop that does is a `{…}.while` or a fold) |
| `for(i= a, b, s)` | `[a .. b]._for((i) -> s)` |
| `defer(e)` | `._defer(e)` (the jumps and the block's end (queue 175, the author, 2026-12-02), the core's) |
| `leave(n, v)` | `._leave(n, v)` (the n-th block out left with v, the count first as next(n) (AGW B, the author, 2026-12-03: "B ok"): leave() the innermost, leave(2) two, leave(, v) with v) |
| `next(n)` | `._next(n)` (the n-th loop out goes to its next round) |
| `leave.loop(n, v)` | `._leave.loop(n, v)` (loops only, a { … } not counted (AHF, the author, 2026-12-03: "it needs at least leave.loop, to ignore a block")) |
| `leave.for(n, v)` | `._leave.for(n, v)` (for loops only; leave.while, leave.until the same (AHF: "mentions the (type of) loop")) |
| `next.for(n)` | `._next.for(n)` (for loops only; next.while, next.until the same) |
| `return(v)` | `._return(v)` (the function's end with v (AID, 2026-12-04): a leave never crosses a function boundary (AIB)) |

## `bare_003`: words for a text, lower, upper and splitw (AVC, 2026-12-28)

Three short names for what every filter does: a text in lower or in upper case, and its words. They are no more than convenience, so they stand here and not in the core: `lower(s)` is `str.[case: lower](s)`, and what else there is to say of a case, `case.first:`, `form:`, stays with `str.[…]`. Of a `[byte]`, `lower` and `upper` change the letters A to Z only, as the protocols written in bytes mean them; `splitw` cuts it at ASCII white space.

A program may define `lower`, `upper` or `splitw` anew, and `str.[case: lower]` keeps its meaning beside it. Skipped, `lower(s)` gives "undeclared 'lower'", `s._splitw()` "undeclared '_splitw'".

| With `bare_003` | Without |
|---|---|
| `lower(x)` | `str.[case: lower](x)` (of a [byte] A to Z only) |
| `upper(x)` | `str.[case: upper](x)` (of a [byte] a to z only) |
| `splitw(s)` | `[w | w <- split(s, re"\s+"), "" != w]` (the parts between white space, none empty) |

# rud1: the bare modules

<small>(v0.3.79b; released: 0.2.0)</small>

The language's core has the method forms and the `__CORE__` ones; the modules `bare_0*`, rud1's own, give the short spellings over them. Each is loaded by default, so every other document is written with them; a program skips one with `no("bare_002")`, to the end of its block, or with `-p.bare.skip=bare_002` for its source. Trudi loads every one. Each table shows a form with the module and without it. Made from the modules' doc comments.

## `bare_000`: the declaration, the program's end, use and embed, the types (A98.1; queue 175, 177)

The core has `._my(…)`, with its chain (`._my.mut(…)`, `._my.sint(…)`, …), also written `__CORE__.my(…)`, and `._exit(n)`, also written `__CORE__.exit(n)`; this module gives their short spellings, `my(…)` and `exit(n)`. `my` stays a reserved word, one fixed meaning.

The core keeps no bare name (the user, 2026-12-02: "Even use can be created (early) in bare_000, etc. Yes, get rid of anything feasible."): this module gives early, so that modules can still be loaded, `use(…)` and `embed(…)` (with `embed.dir(…)`), the core's `._use(…)` and `._embed(…)`; and the types with their name spaces (the user, 2026-12-02: "All types can probably live under ._types. Then all base-type-bare-names probably also get set up in bare_000."): `str(x)` is `._types.str(x)`, `str()` the type, `str.to_uppercase(s)` is `._types.str.to_uppercase(s)`, the same for `bool`, `bytes`, `sint`, `uint`, `srat`, `urat`, `list`, `f64`, the short names `int`, `nat`, `rat`, and the native types `s8` to `s128`, `u8` to `u128` (queue 177, none built yet); `decimal(x, d)` and `contfrac(x)`, no types, are `._decimal(x, d)` and `._contfrac(x)`.

A scope's rules come from the core, from where they stand to the end of the block and in the blocks inside it, tightened only (`mut= True` below a `False` is a compile error): `._my.words(mut= False)` forbids a word of a binding (`mut`, `once`, `alias`), the error "'.mut' is forbidden in this scope"; `mut= False` forbids `.once` too, a `.once` being a change, so a scope without `mut` is pure. `__CORE__.exit.allowed(False)` refuses the program's end there: an `exit(n)` written in the scope gives the error "exit is refused in this scope" back instead, as a library's scope wants. rud1's own startup and modules are not bound by a program's rules. Naming rules (a prefix, a case per kind of name) are style, left to a site's style check outside the compiler, `rud1 --check-style` (A98.2).

Skipped, `my(x= 1)` gives "undeclared 'my'", `exit(1)` "undeclared 'exit'", `use("csv")` "undeclared 'use'", `str(1)` "undeclared 'str'"; `._my(x= 1)`, `._use("csv")` and `._types.str(1)` name them for sure.

| With `bare_000` | Without |
|---|---|
| `my(x= 1)` | `._my(x= 1)` |
| `my.mut(i= 0)` | `._my.mut(i= 0)` |
| `my(.alias up= str.to_uppercase)` | `._my(.alias up= ._types.str.to_uppercase)` |
| `exit(n)` | `._exit(n)` |
| `use("csv")` | `._use("csv")` |
| `embed("data.txt")` | `._embed("data.txt")` |
| `embed.dir("data")` | `._embed.dir("data")` |
| `str(x)` | `._types.str(x)` (the view of x as a str (AQP), uint(s) the other way; str() the type, as bool, bytes, sint, uint, srat, urat, list, f64, int, nat, rat) |
| `str.to_uppercase(s)` | `._types.str.to_uppercase(s)` (a type's name space, as str.splitw(s), uint.sum(L)) |
| `s128()` | `._types.s128()` (the native types s8, s16, s32, s64, s128, u1, u8, u16, u32, u64, u128 (queue 177; u1 AQQ: u1(b) a bool's one cast to a number)) |
| `decimal(x, d)` | `._decimal(x, d)` (decimal(s, d) reads a str (AQP)) |
| `contfrac(x)` | `._contfrac(x)` (as contfrac.nearest(x)) |

## `bare_001`: the bare I/O on the standard handles (A105)

The core has the standard handles' methods only: `._stdout._say(…)`, `._stdout._print(…)`, `._stdout._write(s)`, `._stdin._read()`, `._stdin._line()` (one item, AJD), `._stdin._lines()` (the items to the end, ANS), and `._stdout._flush()`; this module gives the bare spellings, each another way of writing its method; `sayf` and `printf` too, for `._stdout._sayf(f, …)` and `._stdout._printf(f, …)` (ALS, 2026-12-09, the user: "Where our bare say exists, our bare sayf should always also exist."). Inside a DEBUG block `say`, `print`, `sayf` and `printf` are the debug handle's (A76.2).

A leading `._` names the language's own (2026-11-26): `._self`, `._leave`, `._timeout`, `._now`, …, and the core's and this module's top names, `._say(…)` this module's `say` even where a program binds its own; skipped, `._say(1)` gives "undeclared '._say'".

The standard handles themselves, `stdin`, `stdout`, `stderr`, are this module's too (queue 175, the user, 2026-12-02), the core's `._stdin`, `._stdout`, `._stderr`; and `pipe()` (AOD addition 4, queue 363), the core's `._pipe()`.

Skipped, `say(1)` gives "undeclared 'say'", `stdout._say(1)` "undeclared 'stdout'"; `._stdout._say(1)` names it for sure, and a program may still bind one of the names itself: `my(say(@v)= ._stdout._say("> ", @v))`.

| With `bare_001` | Without |
|---|---|
| `say(a, b)` | `._stdout._say(a, b)` |
| `print(a, b)` | `._stdout._print(a, b)` |
| `sayf(f, a)` | `._stdout._sayf(f, a)` |
| `printf(f, a)` | `._stdout._printf(f, a)` |
| `write(s)` | `._stdout._write(s)` |
| `read()` | `._stdin._read()` |
| `line()` | `._stdin._line()` (one item, its separator kept unless does_chomp is set (ANS, batch 65)) |
| `lines()` | `._stdin._lines()` (the items to the end, a list) |
| `stdout` | `._stdout` (the standard handles, as stdin, stderr) |
| `pipe()` | `._pipe()` (a fresh anonymous pipe at a child-process's start, cmd._run(out: pipe()) (AOD addition 4, queue 363); in a task's fd: list a two-way one; at 3 and up a plain pipe() is a pipe the child reads, the starter writing, ._pipe.writer() one the child writes, ._pipe.reader() the default written out (APP, queue 431)) |

## `bare_002`: the bare control forms and the tests of a state (A87.1, A87.6, A87.7, A105)

The core has the methods only; this module gives their bare spellings, each another way of writing its method, read by the compiler with the method's laziness (`and(a, b)` evaluates `b` only where `a` is True).

Skipped, `if(c, a, b)` gives "undeclared 'if'", `defer(e)` "undeclared 'defer'"; a program may still bind one of the names itself: `my(for(a, b, s)= [a .. b]._for(s))`.

| With `bare_002` | Without |
|---|---|
| `if(c, a, b)` | `c._if(a, b)` |
| `if(c1, a, c2, b, e)` | `c1._if(a, c2, b, e)` (flat, as `elsif`; AQ) |
| `while(c, s)` | `{c}._while(s)` |
| `do {e} until c` | `{e}._do.until(c)` (the block first, its own scope, then the stop condition c, outside it (APY); gp's until(c, s) went) |
| `for(x <- L, s)` | `L._for((x) -> s)` (a lambda assigns no outer `mut`: a loop that does is a `{…}.while` or a fold) |
| `for(i= a, b, s)` | `[a .. b]._for((i) -> s)` |
| `and(a, b, c)` | `a._and(b, c)` (short-circuit on the first) |
| `or(a, b, c)` | `a._or(b, c)` (short-circuit on the first) |
| `not(a)` | `a._not()` (or `!a`) |
| `xor(a, b)` | `a._xor(b)` |
| `guard(x, h)` | `x._guard(h)` |
| `is_defined(x)` | `x._is_defined()` (the tests of a state, lazy as guard (the user, 2026-11-28)) |
| `is_assigned(x)` | `x._is_assigned()` (x a variable) |
| `is_missing(p)` | `p._is_missing()` (p a parameter with a default) |
| `defer(e)` | `._defer(e)` (the jumps and the block's end (queue 175, the user, 2026-12-02), the core's) |
| `leave(n, v)` | `._leave(n, v)` (the n-th block out left with v, the count first as next(n) (AGW B, the user, 2026-12-03: "B ok"): leave() the innermost, leave(2) two, leave(, v) with v) |
| `next(n)` | `._next(n)` (the n-th loop out goes to its next round) |
| `leave.loop(n, v)` | `._leave.loop(n, v)` (loops only, a { … } not counted (AHF, the user, 2026-12-03: "it needs at least leave.loop, to ignore a block")) |
| `leave.for(n, v)` | `._leave.for(n, v)` (for loops only; leave.while, leave.until the same (AHF: "mentions the (type of) loop")) |
| `next.for(n)` | `._next.for(n)` (for loops only; next.while, next.until the same) |
| `return(v)` | `._return(v)` (the function's end with v (AID, 2026-12-04): a leave never crosses a function boundary (AIB)) |

## `bare_003`: the eager builtins (the user, 2026-11-28: "let's move those to the bare-modules-side as well.")

The core keeps no bare name: this module gives the bare spellings of the eager builtins, of the core's and of the startup module's, each another way of writing its core name, `._abs(x)`; the arguments are evaluated before the call, as the core's are.

Skipped, `abs(-2)` gives "undeclared 'abs'"; `._abs(-2)` names it for sure (VY), and a program may still bind one of the names itself: `my(abs(x)= if(x < 0, -x, x))`. `repeat(s, n)` is the eager repetition `s ~* n`, no keyword.

| With `bare_003` | Without |
|---|---|
| `abs(x)` | `._abs(x)` |
| `panic(x)` | `._panic(x)` |
| `alert(x)` | `._alert(x)` |
| `abort(x)` | `._abort(x)` |
| `err(x)` | `._err(x)` |
| `warn(x)` | `._warn(x)` |
| `notice(x)` | `._notice(x)` |
| `info(x)` | `._info(x)` |
| `dbg(x)` | `._dbg(x)` |
| `error(x)` | `._error(x)` |
| `errorf(x)` | `._errorf(x)` |
| `len(x)` | `._len(x)` |
| `names(x)` | `._names(x)` |
| `violation(x)` | `._violation(x)` |
| `now(x)` | `._now(x)` |
| `pack(x)` | `._pack(x)` |
| `open(x)` | `._open(x)` |
| `signal(x)` | `._signal(x)` |
| `near(x)` | `._near(x)` |
| `repeat(x)` | `._repeat(x)` |
| `sqrt(x)` | `._sqrt(x)` |
| `exp(x)` | `._exp(x)` |
| `log(x)` | `._log(x)` |
| `named(x)` | `._named(x)` |
| `template(x)` | `._template(x)` |
| `time(x)` | `._time(x)` |
| `today(x)` | `._today(x)` |
| `unpack(x)` | `._unpack(x)` |
| `task(x)` | `._task(x)` |
| `timer(s)` | `._timer(s)` (a wait, a task that is awaited (AQJ, batch 84): ._timer(s)._await() s seconds, ._timer(steps: n)._await() n rounds of the tasks (pure)) |
| `apply(f, L)` | `L._apply(f)` (the list is the receiver (the user, 2026-11-28: "The dot-underscore-names should be their base form."); `._apply(f, L)` keeps gp's order) |
| `await(x)` | `._await(x)` |
| `binand(x)` | `._binand(x)` |
| `binnot(x)` | `._binnot(x)` |
| `binor(x)` | `._binor(x)` |
| `binxor(x)` | `._binxor(x)` |
| `bitand(x)` | `._bitand(x)` |
| `bitclear(x)` | `._bitclear(x)` |
| `bitflip(x)` | `._bitflip(x)` |
| `bitneg(x)` | `._bitneg(x)` |
| `bitnegimply(x)` | `._bitnegimply(x)` |
| `bitor(x)` | `._bitor(x)` |
| `bitset(x)` | `._bitset(x)` |
| `bittest(x)` | `._bittest(x)` |
| `bitxor(x)` | `._bitxor(x)` |
| `call(f, L)` | `L._call(f)` |
| `ceil(x)` | `._ceil(x)` |
| `cmp(x)` | `._cmp(x)` |
| `col(x)` | `._col(x)` |
| `convert(x)` | `._convert(x)` |
| `currency(x)` | `._currency(x)` |
| `currency_read(x)` | `._currency_read(x)` |
| `currency_text(x)` | `._currency_text(x)` |
| `dict(x)` | `._dict(x)` |
| `dot(x)` | `._dot(x)` |
| `exit_status(x)` | `._exit_status(x)` |
| `floor(x)` | `._floor(x)` |
| `fold(f, a, L)` | `L._fold(f, a)` |
| `max(x)` | `._max(x)` |
| `min(x)` | `._min(x)` |
| `parapply(f, L)` | `L._parapply(f)` |
| `parselect(p, L)` | `L._parselect(p)` |
| `parsum(x)` | `._parsum(x)` |
| `parvector(x)` | `._parvector(x)` |
| `prod(x)` | `._prod(x)` |
| `round(x)` | `._round(x)` |
| `scan(f, a, L)` | `L._scan(f, a)` |
| `select(p, L)` | `L._select(p)` |
| `set(x)` | `._set(x)` |
| `shift(x)` | `._shift(x)` |
| `sort(L, f)` | `L._sort(f)` |
| `sum(x)` | `._sum(x)` |
| `swap(x)` | `._swap(x)` |
| `t(x)` | `._t(x)` |
| `transpose(x)` | `._transpose(x)` |
| `truncate(x)` | `._truncate(x)` |
| `gcd(x, y)` | `._gcd(x, y)` (the number theory of gp, AHO (the user, 2026-12-03), and Mod with lift and centerlift, AHP) |
| `lcm(x, y)` | `._lcm(x, y)` |
| `valuation(x, p)` | `._valuation(x, p)` |
| `logint(x, b)` | `._logint(x, b)` |
| `sqrtint(x)` | `._sqrtint(x)` |
| `sqrtnint(x, k)` | `._sqrtnint(x, k)` |
| `binomial(n, k)` | `._binomial(n, k)` |
| `Mod(a, n)` | `._Mod(a, n)` |
| `lift(m)` | `._lift(m)` |
| `centerlift(m)` | `._centerlift(m)` |
| `num(s)` | `._num(s)` (the views named by their target type (AQP, batch 86): the number a str writes, a number as it is) |
| `real(x)` | `._real(x)` (a number with a real value, as it is) |
| `grapheme(s)` | `._grapheme(s)` (the characters of a str, a list of str) |
| `unicode(c)` | `._unicode(c)` (what Unicode says of a code point; the code point of a name) |
| `NFC(s)` | `._NFC(s)` (s in a Unicode normalization form, as NFD, NFKC, NFKD, NF1C) |
| `NFD(s)` | `._NFD(s)` |
| `NFKC(s)` | `._NFKC(s)` |
| `NFKD(s)` | `._NFKD(s)` |
| `NF1C(s)` | `._NF1C(s)` |
| `round.half_to_even(x)` | `._round.half_to_even(x)` (round's name space, as the other round.half_…) |
| `mark(x)` | `._mark(x)` (the marks, field, unset, oo and the name spaces env, fs, process (queue 175, the user, 2026-12-02), the core's) |
| `mark_once(x)` | `._mark_once(x)` |
| `mark_once_if(c, x)` | `._mark_once_if(c, x)` |
| `field(r, k)` | `._field(r, k)` |
| `unset(x)` | `._unset(x)` |
| `oo` | `._oo` |
| `Pi` | `._Pi` (as oo, the constants Pi and Euler (no name binds them) and the state null, written ∅ too (decision 710), the core's) |
| `Euler` | `._Euler` |
| `null` | `._null` |
| `env.get(k)` | `._env.get(k)` (as env.names()) |
| `fs.read(p)` | `._fs.read(p)` (as the other fs. functions) |
| `process.start_time()` | `._process.start_time()` |

## `bare_004`: reverse and opts, for filters (queue 155; the user, 2026-12-01: "AFO: OK")

The startup module has `reverse(L)` and `opts(args, spec)`; this module gives their bare spellings, each another way of writing its core name, as `bare_003` does. Beside them the startup module has `str.contains(s, t)`, `str.index(s, t)`, `str.splitw(s)` and `str.chomp(s)`, in the name space `str`, which no bare module gives.

A handle is a stream of its items (AHU, 2026-12-03), each line with its end, walked by `for(line <- stdin, …)` and `while(stdin, …)`; `str.chomp(line)` takes the LF off. `opts(._sys.args, [n: [short: "n", type: uint(), default: 10]], ["WORD"])` gives the options by name and the operands as `args:`; a wrong argument writes the usage line on standard error and ends the program with status 2.

Skipped, `reverse(L)` gives "undeclared 'reverse'"; `._reverse(L)` names it for sure, and a program may still bind one of the names itself: `my(reverse(s)= s)`.

| With `bare_004` | Without |
|---|---|
| `reverse(L)` | `._reverse(L)` |
| `opts(a, s, o)` | `._opts(a, s, o)` |
| `opts.usage(s, o)` | `._opts.usage(s, o)` (opts' name space (queue 175)) |

## `bare_005`: regex, match, matchall and subst (AFW A; the user, 2026-12-01: "Are we postponing having regex-functionality? grep has -E.")

The startup module has the regular expressions of the spec: `regex(s)` and the literal `re"…"`, `match(r, s)`, `matchall(r, s)` and `subst(r, s, t)`, RE2's syntax and semantics on a str by grapheme clusters, on bytes by bytes; this module gives their bare spellings, each another way of writing its core name, as `bare_003` does. A split by a regex is no function of its own (queue 173, 2026-12-02): `str.split(s, r)`, `s._split(r)`, the pieces and each match's groups between them.

Skipped, `match(re"a", "a")` gives "undeclared 'match'"; `._match(re"a", "a")` names it for sure, and a program may still bind one of the names itself: `my(match(s)= s)`.

| With `bare_005` | Without |
|---|---|
| `regex(s)` | `._regex(s)` |
| `match(r, s)` | `._match(r, s)` |
| `matchall(r, s)` | `._matchall(r, s)` |
| `subst(r, s, t)` | `._subst(r, s, t)` |

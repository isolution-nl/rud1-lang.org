# Reference

<small>(v0.5.80bd; released: 0.5.80az)</small>

Every function of the library with a doc comment and every operator, method and type function of the language, made from the doc comments and the help beside the runtime's tables (the REPL shows the same: `?NAME`, `??NAME`, `???NAME`). The examples are checked.

## The names of a module

A module binds a name in one of three ways. *Lands* is what `use(m, __MAIN__)` makes a bare name of; plain `use(m)` lands nothing.

| in the module m | lands as `f` | reached as `m.f` | why |
|---|:-:|:-:|---|
| `my(f(x)= …)` | X | X | a name you may want bare, as `sha256(b)` of `hash` |
| `my.hide(f(x)= …)` | | X | it reads best with its module, as `csv.row` |
| `my.private(f(x)= …)` | | | the module's own: it may change it and break nobody |

A name never lands on one you have, nor on a bare one such as `line`: that is a compile error naming both.

## By area

- **_perlish**: [`_perlish`](#_perlish)
- **bare_000**: [`bare_000`](#bare_000)
- **bare_001**: [`bare_001`](#bare_001)
- **bare_002**: [`bare_002`](#bare_002)
- **bare_003**: [`bare_003`](#bare_003)
- **bit**: [`binand`](#binand), [`binnot`](#binnot), [`binor`](#binor), [`binxor`](#binxor), [`bit`](#bit), [`bitand`](#bitand), [`bitclear`](#bitclear), [`bitflip`](#bitflip), [`bitneg`](#bitneg), [`bitnegimply`](#bitnegimply), [`bitor`](#bitor), [`bitset`](#bitset), [`bittest`](#bittest), [`bitxor`](#bitxor), [`shift`](#shift)
- **bool.mode**: [`bool.mode`](#bool.mode)
- **ccy**: [`ccy`](#ccy)
- **control**: [`.self`](#.self), [`BEGIN`](#BEGIN), [`END`](#END), [`INIT`](#INIT), [`alias`](#alias), [`and`](#and), [`defer`](#defer), [`do`](#do), [`for`](#for), [`guard`](#guard), [`if`](#if), [`leave`](#leave), [`leave.for`](#leave.for), [`leave.loop`](#leave.loop), [`leave.until`](#leave.until), [`leave.while`](#leave.while), [`mut`](#mut), [`my`](#my), [`next`](#next), [`next.for`](#next.for), [`next.until`](#next.until), [`next.while`](#next.while), [`not`](#not), [`or`](#or), [`return`](#return), [`while`](#while), [`xor`](#xor)
- **csv**: [`csv`](#csv), [`csv.column`](#csv.column), [`csv.field`](#csv.field), [`csv.line`](#csv.line), [`csv.number`](#csv.number), [`csv.record`](#csv.record), [`csv.row`](#csv.row), [`csv.table`](#csv.table)
- **data**: [`convert`](#convert), [`lower`](#lower), [`pack`](#pack), [`splitw`](#splitw), [`template`](#template), [`unpack`](#unpack), [`upper`](#upper)
- **format**: [`format.format`](#format.format), [`format.sprintf`](#format.sprintf)
- **fs.tree**: [`fs.tree`](#fs.tree), [`fs.tree.copy`](#fs.tree.copy), [`fs.tree.glob`](#fs.tree.glob), [`fs.tree.remove`](#fs.tree.remove), [`fs.tree.walk`](#fs.tree.walk), [`fs.tree.which`](#fs.tree.which)
- **hash**: [`hash`](#hash), [`hash.sha256`](#hash.sha256), [`hash.str`](#hash.str)
- **html**: [`html`](#html), [`html.html`](#html.html), [`html.str`](#html.str)
- **io**: [`.buffer`](#.buffer), [`.buffer.mode`](#.buffer.mode), [`.buffer.size`](#.buffer.size), [`.chunk`](#.chunk), [`.close`](#.close), [`.default`](#.default), [`.does_chomp`](#.does_chomp), [`.dup2`](#.dup2), [`.flush`](#.flush), [`.print`](#.print), [`.read`](#.read), [`.read.max`](#.read.max), [`.say`](#.say), [`.sep`](#.sep), [`.write`](#.write), [`fs`](#fs), [`fs.can_read`](#fs.can_read), [`fs.can_run`](#fs.can_run), [`fs.can_write`](#fs.can_write), [`fs.cat`](#fs.cat), [`fs.chmod`](#fs.chmod), [`fs.cwd`](#fs.cwd), [`fs.exists`](#fs.exists), [`fs.list`](#fs.list), [`fs.mkdir`](#fs.mkdir), [`fs.read`](#fs.read), [`fs.remove`](#fs.remove), [`fs.rename`](#fs.rename), [`fs.stat`](#fs.stat), [`fs.temp`](#fs.temp), [`fs.write`](#fs.write), [`open`](#open), [`print`](#print), [`printf`](#printf), [`read`](#read), [`say`](#say), [`sayf`](#sayf), [`stderr`](#stderr), [`stdin`](#stdin), [`stdout`](#stdout), [`str._print`](#str._print), [`str._say`](#str._say), [`write`](#write)
- **lists**: [`.[…]`](#op-2e-5b-2026-5d), [`.delete`](#.delete), [`apply`](#apply), [`call`](#call), [`cmp`](#cmp), [`col`](#col), [`delete`](#delete), [`dot`](#dot), [`except`](#except), [`fold`](#fold), [`has`](#has), [`int.max`](#int.max), [`int.min`](#int.min), [`int.prod`](#int.prod), [`int.sort`](#int.sort), [`int.sum`](#int.sum), [`intersect`](#intersect), [`len`](#len), [`named`](#named), [`nat.max`](#nat.max), [`nat.min`](#nat.min), [`nat.prod`](#nat.prod), [`nat.sort`](#nat.sort), [`nat.sum`](#nat.sum), [`rat.max`](#rat.max), [`rat.min`](#rat.min), [`rat.prod`](#rat.prod), [`rat.sort`](#rat.sort), [`rat.sum`](#rat.sum), [`repeat`](#repeat), [`reverse`](#reverse), [`scan`](#scan), [`select`](#select), [`set`](#set), [`sint.max`](#sint.max), [`sint.min`](#sint.min), [`sint.prod`](#sint.prod), [`sint.sort`](#sint.sort), [`sint.sum`](#sint.sum), [`sort`](#sort), [`srat.max`](#srat.max), [`srat.min`](#srat.min), [`srat.prod`](#srat.prod), [`srat.sort`](#srat.sort), [`srat.sum`](#srat.sum), [`swap`](#swap), [`transpose`](#transpose), [`uint.max`](#uint.max), [`uint.min`](#uint.min), [`uint.prod`](#uint.prod), [`uint.sort`](#uint.sort), [`uint.sum`](#uint.sum), [`union`](#union), [`urat.max`](#urat.max), [`urat.min`](#urat.min), [`urat.prod`](#urat.prod), [`urat.sort`](#urat.sort), [`urat.sum`](#urat.sum)
- **numbers**: [`.shift`](#.shift), [`Euler`](#Euler), [`Mod`](#Mod), [`Pi`](#Pi), [`abs`](#abs), [`binomial`](#binomial), [`ceil`](#ceil), [`centerlift`](#centerlift), [`contfrac`](#contfrac), [`contfrac.nearest`](#contfrac.nearest), [`exp`](#exp), [`floor`](#floor), [`gcd`](#gcd), [`lcm`](#lcm), [`lift`](#lift), [`log`](#log), [`logint`](#logint), [`max`](#max), [`min`](#min), [`near`](#near), [`oo`](#oo), [`prod`](#prod), [`random`](#random), [`round`](#round), [`round.half.away`](#round.half.away), [`round.half.down`](#round.half.down), [`round.half.even`](#round.half.even), [`round.half.odd`](#round.half.odd), [`round.half.random`](#round.half.random), [`round.half.up`](#round.half.up), [`round.half.zero`](#round.half.zero), [`sqrt`](#sqrt), [`sqrtint`](#sqrtint), [`sqrtnint`](#sqrtnint), [`sum`](#sum), [`truncate`](#truncate), [`valuation`](#valuation)
- **operators**: [`!`](#op-21), [`!=`](#op-21-3d), [`!==`](#op-21-3d-3d), [`#`](#op-23), [`%`](#op-25), [`%=`](#op-25-3d), [`()`](#op-28-29), [`*`](#op-2a), [`*=`](#op-2a-3d), [`+`](#op-2b), [`+=`](#op-2b-3d), [`-`](#op-2d), [`-=`](#op-2d-3d), [`->`](#op-2d-3e), [`..`](#..), [`/`](#op-2f), [`//`](#op-2f-2f), [`//=`](#op-2f-2f-3d), [`/=`](#op-2f-3d), [`<`](#op-3c), [`<-`](#op-3c-2d), [`<<`](#op-3c-3c), [`<<=`](#op-3c-3c-3d), [`<=`](#op-3c-3d), [`<=>`](#op-3c-3d-3e), [`=`](#op-3d), [`==`](#op-3d-3d), [`===`](#op-3d-3d-3d), [`>`](#op-3e), [`>=`](#op-3e-3d), [`>>`](#op-3e-3e), [`>>=`](#op-3e-3e-3d), [`>>[j]`](#op-3e-3e-5b-6a-5d), [`>>op`](#op-3e-3e-6f-70), [`>>op<<`](#op-3e-3e-6f-70-3c-3c), [`[]`](#op-5b-5d), [`\`](#op-5c), [`^`](#op-5e), [`^=`](#op-5e-3d), [`_1`](#_1), [`_n`](#_n), [`op<<`](#op-6f-70-3c-3c), [`~`](#op-7e), [`~*`](#op-7e-2a), [`~*=`](#op-7e-2a-3d), [`~=`](#op-7e-3d)
- **parallel**: [`await`](#await)
- **program**: [`.default.task`](#.default.task), [`.env`](#.env), [`.id2msg`](#.id2msg), [`.sys`](#.sys), [`cat`](#cat), [`embed`](#embed), [`embed.dir`](#embed.dir), [`env`](#env), [`env.get`](#env.get), [`error`](#error), [`errorf`](#errorf), [`exit`](#exit), [`exit.status`](#exit.status), [`logger`](#logger), [`mark`](#mark), [`opt`](#opt), [`opt.usage`](#opt.usage), [`process`](#process), [`sys`](#sys), [`sys.now`](#sys.now), [`today`](#today), [`use`](#use), [`violation`](#violation), [`warn`](#warn)
- **reference**: [`reference`](#reference), [`reference.split`](#reference.split), [`reference.splitw`](#reference.splitw), [`reference.subst`](#reference.subst), [`reference.walk`](#reference.walk)
- **rfc3986**: [`rfc3986`](#rfc3986)
- **sql**: [`sql`](#sql), [`sql.join`](#sql.join), [`sql.sql`](#sql.sql), [`sql.str`](#sql.str)
- **states**: [`.data`](#.data), [`.id`](#.id), [`.origin`](#.origin), [`.state`](#.state), [`.text`](#.text), [`ifnull`](#ifnull), [`is_assigned`](#is_assigned), [`is_defined`](#is_defined), [`is_missing`](#is_missing), [`is_null`](#is_null), [`null`](#null), [`unset`](#unset)
- **tasks**: [`.alarm`](#.alarm), [`.alive`](#.alive), [`.await`](#.await), [`.deadline`](#.deadline), [`.heritage`](#.heritage), [`.job`](#.job), [`.left`](#.left), [`.miss`](#.miss), [`.now`](#.now), [`.pipe`](#.pipe), [`.report`](#.report), [`.run`](#.run), [`.signal`](#.signal), [`.signal.clear`](#.signal.clear), [`.signal.hup`](#.signal.hup), [`.signal.int`](#.signal.int), [`.signal.term`](#.signal.term), [`.signal.usr1`](#.signal.usr1), [`.signal.usr2`](#.signal.usr2), [`.signal.wait`](#.signal.wait), [`.task`](#.task), [`.ticker`](#.ticker), [`.tid`](#.tid), [`.timeout`](#.timeout), [`.try`](#.try), [`.yield`](#.yield), [`pipe`](#pipe), [`signal`](#signal), [`task`](#task), [`timer`](#timer)
- **text**: [`.case`](#.case), [`.case.first`](#.case.first), [`NF1C`](#NF1C), [`NFC`](#NFC), [`NFD`](#NFD), [`NFKC`](#NFKC), [`NFKD`](#NFKD), [`codepoint`](#codepoint), [`grapheme`](#grapheme), [`match`](#match), [`regex`](#regex), [`split`](#split), [`str.chomp`](#str.chomp), [`str.contains`](#str.contains), [`str.fc`](#str.fc), [`str.index`](#str.index), [`str.is_cased`](#str.is_cased), [`str.is_casefolded`](#str.is_casefolded), [`str.is_lowercase`](#str.is_lowercase), [`str.is_titlecase`](#str.is_titlecase), [`str.is_uppercase`](#str.is_uppercase), [`str.join`](#str.join), [`str.lc`](#str.lc), [`str.lcfirst`](#str.lcfirst), [`str.lower`](#str.lower), [`str.split`](#str.split), [`str.splitw`](#str.splitw), [`str.substr`](#str.substr), [`str.uc`](#str.uc), [`str.ucfirst`](#str.ucfirst), [`str.upper`](#str.upper), [`subst`](#subst), [`tr`](#tr), [`unicode`](#unicode), [`unicode.version`](#unicode.version)
- **types**: [`.count`](#.count), [`.sym`](#.sym), [`UTF_16`](#UTF_16), [`UTF_16BE`](#UTF_16BE), [`UTF_16LE`](#UTF_16LE), [`UTF_32`](#UTF_32), [`UTF_32BE`](#UTF_32BE), [`UTF_32LE`](#UTF_32LE), [`UTF_8`](#UTF_8), [`[byte]`](#op-5b-62-79-74-65-5d), [`ber`](#ber), [`bool`](#bool), [`decimal`](#decimal), [`dict`](#dict), [`f64`](#f64), [`format`](#format), [`int`](#int), [`int16`](#int16), [`int16be`](#int16be), [`int16le`](#int16le), [`int24`](#int24), [`int24be`](#int24be), [`int24le`](#int24le), [`int32`](#int32), [`int32be`](#int32be), [`int32le`](#int32le), [`int64`](#int64), [`int64be`](#int64be), [`int64le`](#int64le), [`int8`](#int8), [`key`](#key), [`key.value`](#key.value), [`nat`](#nat), [`num`](#num), [`rat`](#rat), [`re.capture`](#re.capture), [`re.match`](#re.match), [`real`](#real), [`record`](#record), [`s128`](#s128), [`s16`](#s16), [`s16be`](#s16be), [`s16le`](#s16le), [`s24`](#s24), [`s24be`](#s24be), [`s24le`](#s24le), [`s32`](#s32), [`s32be`](#s32be), [`s32le`](#s32le), [`s64`](#s64), [`s64be`](#s64be), [`s64le`](#s64le), [`s8`](#s8), [`sint`](#sint), [`sleb128`](#sleb128), [`srat`](#srat), [`str`](#str), [`type`](#type), [`u1`](#u1), [`u128`](#u128), [`u16`](#u16), [`u16be`](#u16be), [`u16le`](#u16le), [`u24`](#u24), [`u24be`](#u24be), [`u24le`](#u24le), [`u32`](#u32), [`u32be`](#u32be), [`u32le`](#u32le), [`u64`](#u64), [`u64be`](#u64be), [`u64le`](#u64le), [`u8`](#u8), [`uint`](#uint), [`uint1`](#uint1), [`uint16`](#uint16), [`uint16be`](#uint16be), [`uint16le`](#uint16le), [`uint2`](#uint2), [`uint24`](#uint24), [`uint24be`](#uint24be), [`uint24le`](#uint24le), [`uint32`](#uint32), [`uint32be`](#uint32be), [`uint32le`](#uint32le), [`uint4`](#uint4), [`uint64`](#uint64), [`uint64be`](#uint64be), [`uint64le`](#uint64le), [`uint8`](#uint8), [`uleb128`](#uleb128), [`urat`](#urat), [`utf16`](#utf16), [`utf16be`](#utf16be), [`utf16le`](#utf16le), [`utf32`](#utf32), [`utf8`](#utf8), [`value`](#value), [`varint`](#varint), [`zigzag`](#zigzag)
- **url**: [`url`](#url), [`url.fragment`](#url.fragment), [`url.query`](#url.query), [`url.str`](#url.str), [`url.url`](#url.url)

## Entries

<a id="op-21"></a>
### `!e` (operators)

not(e), the negation of the bool e; before another prefix too, !\#v; a signed operand takes parentheses, !(-x)

<a id="op-21-3d"></a>
### `a != b` (operators)

whether a and b differ, the negation of ==; it does not chain

<a id="op-21-3d-3d"></a>
### `a !== b` (operators)

whether a and b are not identical, the negation of ===; it does not chain

<a id="op-23"></a>
### `#v` (operators)

the length of v, len(v): the elements of a list (oo for an endless one), the characters (grapheme clusters) of a str, the bytes of a \[byte\]

<a id="op-25"></a>
### `a % b` (operators)

the Euclidean remainder of whole numbers, from 0 to below \|b\|, as gp's %: -7 % 3 is 2; in the REPL %N, % and %` name its values

<a id="op-25-3d"></a>
### `x%= e` (operators)

x= x % e: x a mut name or a place, evaluated once

<a id="op-28-29"></a>
### `f(x)` (operators)

the call of f, all that can be called: a function, a format, a value of a type of your own that gives the case, .line. { \_(\_)(rat x)= … }; in a chain .(x), so that f"%d days".(3) is "3 days" and g.(3) is g(3); after a setup, sort.\[by: -\_1\](), the () says to do it now

<a id="op-2a"></a>
### `a * b` (operators)

the product of a and b; a list and a number each element times the number, two matrices (lists of rows) the matrix product

<a id="op-2a-3d"></a>
### `x*= e` (operators)

x= x \* e: x a mut name or a place, evaluated once

<a id="op-2b"></a>
### `a + b` (operators)

the sum of the numbers a and b, exact; +a, the prefix, the number a as it is; a str is joined by \~, never by +

<a id="op-2b-3d"></a>
### `x+= e` (operators)

x= x + e: x a mut name or a place, evaluated once

<a id="op-2d"></a>
### `a - b` (operators)

the difference of the numbers a and b; -a, the prefix, the negation of a (below \^: -x\^2 is -(x\^2))

<a id="op-2d-3d"></a>
### `x-= e` (operators)

x= x - e: x a mut name or a place, evaluated once

<a id="op-2d-3e"></a>
### `(x) -> e` (operators)

a lambda, a function without a name: ((x) -\> x \* 2)(3) is 6

<a id=".."></a>
### `[a .. b]` (operators)

the whole numbers from a to b, as an element of a list or an index only: \[1 .. 4\] is \[1,2,3,4\]; \[a .. b; +=s\] by steps s, \[1 .. oo\] endless

<a id="op-2e-5b-2026-5d"></a>
### `x.[name: v, …]` (lists)

a link of a chain for parts, settings and options: x.\[city:\] a part, x.\[name:, city:\] the record of those two, x.\[(k):\] the part whose name is in k, x.\[2\] an element; x.\[city: "Rome"\] a new value with that part changed, x itself as it was, x.\[city:\]= "Rome" the name x changed; of a handle its settings, stdin.\[sep: null\]; before the (…) of a word of the language's its options, L.\_sort.\[by: -\_1.v, size: 10\](), str.\[case: upper\](s), open.\[mode: append\](p); cmd.\[mode: daemon\].run() the terms of a start

<a id=".alarm"></a>
### `._alarm(s)` (tasks)

a SIGTERM to the process itself s seconds on; a later one replaces it

<a id=".alive"></a>
### `t._alive()` (tasks)

whether the task t still runs

<a id=".await"></a>
### `t._await()` (tasks)

waits for the task t to end: of a do: task its value, of a child-process its exit value, the error \[child.signal\] when a signal ended it

<a id=".buffer"></a>
### `h.[buffer:]` (io)

the bytes the handle h holds now: read ahead and not yet read (stdin), written and not yet written out (stdout, stderr)

<a id=".buffer.mode"></a>
### `h.[buffer.mode: m]` (io)

how the handle h holds what is written, by its name: none (at once), line (up to a line end), block (until buffer.size: bytes); the host's rule by default (a terminal by line, a pipe or file by block, stderr none); a new handle on the same stream, h unchanged (stdout and stderr): stdout.\[buffer.mode: line\]; h.\[buffer.mode:\] reads it

<a id=".buffer.size"></a>
### `h.[buffer.size: n]` (io)

the bytes of a block of the handle h, 8192 for stdout and stderr, the read ahead (65536) for stdin; a new handle on the same stream, h unchanged (stdout and stderr); h.\[buffer.size:\] reads it

<a id=".case"></a>
### `str.[case: c](x)` (text)

the text of x in the case c, by Unicode's full case mappings: upper ("ß" gives "SS"), lower, fold (for comparing without case: "Straße" gives "strasse"), title (waits for the word boundaries of UAX \#29, not built yet); s.\_str.\[case: upper\](); of a list of texts each one

<a id=".case.first"></a>
### `str.[case.first: c](x)` (text)

the text of x with its first character alone in the case c, title (Perl's ucfirst) or lower (lcfirst), after a case: given beside it: str.\[case: lower, case.first: title\]("OSLO") is "Oslo"

<a id=".chunk"></a>
### `h.[chunk: n]` (io)

the handle h with items of n characters each, the last one shorter, for input without lines: for(c \<- h.\[chunk: 65536\], …); a new handle on the same stream, h unchanged; a read.max: given bounds what the chunks give together; h.\[chunk:\] reads it, null where none is set

<a id=".close"></a>
### `h._close()` (io)

closes the handle h; L.\_close() each handle of the list L; .\_close() with no handle is refused

<a id=".count"></a>
### `T._count()` (types)

the number of values of the type T, as T.count()

<a id=".data"></a>
### `e.[data:]` (states)

the payload of the state e, the values given with it

<a id=".deadline"></a>
### `._deadline` (tasks)

the time of the nearest deadline, oo with none

<a id=".default"></a>
### `h._default` (io)

a handle on the same stream as h with the default settings (separator "\\n", no chomp, the host's buffering, a read maximum of 4 MiB): what one reads, the others never see again; .\_default with no handle before it the record of the defaults of a start, ?.\_default.task

<a id=".default.task"></a>
### `._default.task` (program)

the record of the defaults a start takes, .\_default.task.timeout and the rest; .\_default.task.timeout= 5 sets one to the end of the block; .\_default the record of the kinds

<a id=".delete"></a>
### `r.[city:].delete()` (lists)

takes the part (or L.\[2\].delete() the element) out of the my.mut name it stands in and gives its value; delete(r.\[city:\]) the same; of a part that is not there the error, the name as it was

<a id=".does_chomp"></a>
### `h.[does_chomp: True]` (io)

whether the items of the handle h come without their separator, False by default; a new handle on the same stream, h unchanged; h.\[does\_chomp:\] reads it

<a id=".dup2"></a>
### `._dup2(h1, h2)` (io)

h2 then reads or writes where h1 does (dup2), both flushed first; the old target of h2 comes back as a handle, so .\_dup2(old, h2) undoes it: my(old= .\_dup2(stdout, stderr))

<a id=".env"></a>
### `._env` (program)

the process's environment variables, a record of str; read by the top task

<a id=".flush"></a>
### `h._flush()` (io)

writes out what the handle h holds back; .\_flush() standard output's

<a id=".heritage"></a>
### `._heritage` (tasks)

the head of the task id a detached child cut off, \[\] where nothing was cut; reading it is an effect

<a id=".id"></a>
### `e.[id:]` (states)

the message id of the state e, as an error shows it, \[E08aec0\]

<a id=".id2msg"></a>
### `._id2msg(id)` (program)

the text of the message id id

<a id=".job"></a>
### `t._job(rec)` (tasks)

gives the task t new work: its job-record replaced whole, its HUP bit set, so its .\_signal.hup() finds .\_task.job new

<a id=".left"></a>
### `._left` (tasks)

the seconds before the nearest deadline, oo with none

<a id=".miss"></a>
### `t._miss()` (tasks)

the heartbeats the child-process t has missed

<a id=".now"></a>
### `._now` (tasks)

a reading of the nearest ticker, which moves it (-p.ticker=count: the same on every machine)

<a id=".origin"></a>
### `e.[origin:]` (states)

where the state e arose, its place

<a id=".pipe"></a>
### `._pipe()` (tasks)

a new pipe for the ends of child-processes, as .\_pipe.new(); bare, pipe(): cmd.\_run(out: pipe())

<a id=".print"></a>
### `h._print(@v)` (io)

the texts of v to the handle h, no newline; .\_print(…) standard output's

<a id=".read"></a>
### `h._read(timeout)` (io)

the rest of the handle h, read to its end, at most h.\[read.max:\] bytes (past it an error, never a cut); .\_read() standard input's; null when nothing came within timeout seconds

<a id=".read.max"></a>
### `h.[read.max: n]` (io)

the most bytes h.\_read(), \[str\](h) and str(h.\[sep: null\]) take, 4 MiB (4194304) by default, past it an error naming the way out (read in parts, for(x \<- h, …) or for(c \<- h.\[chunk: n\], …)); a new handle on the same stream, h unchanged; h.\[read.max:\] reads it

<a id=".report"></a>
### `._report(v)` (tasks)

a report v in the queue of the task's starter; without v, .\_report(), whether a report of a task this one started waits; .\_report.take() the oldest one

<a id=".run"></a>
### `t._run()` (tasks)

starts the task t (task(\[do: f\]), task(\[clone: …\])); its value t; on a list of str, cmd.\_run(out: pipe(), err: out), starts the program cmd, a child-process, and gives its handle; in: s (a str, bytes or a list of lines) is its whole input, fed while its output is read

<a id=".say"></a>
### `h._say(@v)` (io)

the texts of v and a newline to the handle h; .\_say(…) standard output's (inside DEBUG the debug handle's)

<a id=".self"></a>
### `._self` (control)

the function (or the lambda) that runs, for a recursion without a name

<a id=".sep"></a>
### `h.[sep: p]` (io)

the separator p of the items of the handle h, "\\n" by default: str(h) reads up to and including its next match; a str or a template, re"…" or t{…} (one that matches empty too: re"(?m)\^"; no item is empty), or null: no separator, one item, all the rest, so that str(h.\[sep: null\]) is a whole file; a new handle on the same stream, h unchanged: stdin.\[sep: re"(?m)\^"\]; h.\[sep:\] reads it, h.\[sep:\]= p sets it on the name h; several settings at once, h.\[sep: "\\r\\n", does\_chomp: True\]

<a id=".shift"></a>
### `r._shift(n)` (numbers)

the next n draws of the source r, a list; r.\_shift() the next one: \[1 .. 6\].\_random(seed: 42).\_shift(10)

<a id=".signal"></a>
### `t._signal(n)` (tasks)

sends the signal n (signal.term, signal.hup, …) to the task or child-process t; .\_signal with no task before it the signals word of the task that runs: .\_signal.hup() the bit tested and cleared, .\_signal.wait(signal.term) a wait for it

<a id=".signal.clear"></a>
### `._signal.clear(n)` (tasks)

clears the bit n of the task's signals word

<a id=".signal.hup"></a>
### `._signal.hup()` (tasks)

whether the task's HUP bit is set, the bit cleared by the look; an effect, refused in a task claimed pure

<a id=".signal.int"></a>
### `._signal.int()` (tasks)

whether the INT bit of the process (the top task, a clone) is set, the bit cleared by the look; inside a do: task the runtime's, a compile error \[signal.process\]

<a id=".signal.term"></a>
### `._signal.term()` (tasks)

whether the TERM bit of the process (the top task, a clone) is set, the bit cleared by the look; inside a do: task the runtime's, a compile error \[signal.process\]

<a id=".signal.usr1"></a>
### `._signal.usr1()` (tasks)

whether the task's USR1 bit is set, the bit cleared by the look

<a id=".signal.usr2"></a>
### `._signal.usr2()` (tasks)

whether the task's USR2 bit is set, the bit cleared by the look

<a id=".signal.wait"></a>
### `._signal.wait(n)` (tasks)

sleeps until the signal n comes, n named where it is written (signal.hup, signal.int, signal.usr1, signal.usr2, signal.term): .\_signal.wait(signal.term); the process's alone, not inside a do: task

<a id=".state"></a>
### `e.[state:]` (states)

the name of the state e (in a guard's handler, the state taken): "error", "eod", "inf", …; several parts at once, e.\[state:, text:\], a record

<a id=".sym"></a>
### `x._sym()` (types)

the text of the expression x as written, known when compiled; of a sym parameter the text of its argument in the call

<a id=".sys"></a>
### `._sys` (program)

what the system gives, read only: \[exit, signal, fd, arg, program\]; sys.arg the program's arguments; sys.fd.max the highest descriptor number the process may open (the soft RLIMIT\_NOFILE less one), sys.fd.max\_hard the hard limit's (an unlimited one capped by the kernel's most for a process), each read when asked

<a id=".task"></a>
### `._task` (tasks)

the record of the task that runs, its job among its parts

<a id=".text"></a>
### `e.[text:]` (states)

the message of the state e

<a id=".ticker"></a>
### `._ticker(e)` (tasks)

e under a child ticker that starts at its parent's value; .\_ticker("wall", e) with the other mode

<a id=".tid"></a>
### `t._tid()` (tasks)

the id of the task t, a list of ints; .\_tid, the noun, the id of the task that runs

<a id=".timeout"></a>
### `._timeout(s, e)` (tasks)

e under a deadline s seconds on, never later than an outer one; past it the error \[timeout.expired\]; oo no deadline of its own; of a handle the setting h.\[timeout: s\], a new handle on the same stream whose reads are null when nothing came within s seconds: str(stdin.\[timeout: 5\])

<a id=".try"></a>
### `t._try()` (tasks)

the tries of the child-process t so far, its retries counted

<a id=".write"></a>
### `h._write(x)` (io)

the bytes (or the text) x to the handle h as they are; .\_write(x) standard output's

<a id=".yield"></a>
### `t.[yield: n]` (tasks)

the task t with n steps between its turns, given before its run: task(f).\[yield: 1\].run() turns at every round; 250 by default, -p.task.yield=N

<a id="op-2f"></a>
### `a / b` (operators)

the quotient of a and b, exact: 7 / 2 is 7/2, shown 3.5; by 0 an error

<a id="op-2f-2f"></a>
### `a // b` (operators)

the Euclidean quotient of whole numbers, as gp's \\: a = b \* (a // b) + a % b, a % b from 0 to below \|b\|: -7 // 2 is -4, 7 // -2 is -3

<a id="op-2f-2f-3d"></a>
### `x//= e` (operators)

x= x // e: x a mut name or a place, evaluated once

<a id="op-2f-3d"></a>
### `x/= e` (operators)

x= x / e: x a mut name or a place, evaluated once

<a id="op-3c"></a>
### `a < b` (operators)

whether a is less than b, comparable items only (a str and a number never: an operator never converts); it chains, 1 \< x \< 9

<a id="op-3c-2d"></a>
### `x <- L` (operators)

a generator: x takes each element of L in turn, in for(x \<- L, …) and \[f(x) \|x \<- L\]; of a dictionary an element is key and value together, x.k and x.v: \[x.v \|x \<- \[a: 1, b: 2\]\] is \[1,2\], and \[k, v\] \<- d names both; x\<-1 lexes as one, x \< -1 is the comparison

<a id="op-3c-3c"></a>
### `x << n` (operators)

x shifted left by n bits, x \* 2\^n as gp's shift(x, n); \<\< ends a hyper operator too, \>\>+\<\<

<a id="op-3c-3c-3d"></a>
### `x<<= e` (operators)

x= x \<\< e: x a mut name or a place, evaluated once

<a id="op-3c-3d"></a>
### `a <= b` (operators)

whether a is less than or equal to b, comparable items only; it chains, as \<

<a id="op-3c-3d-3e"></a>
### `a <=> b` (operators)

-1, 0 or 1 as a is below, equal to or above b, as cmp(a, b); it does not chain

<a id="op-3d"></a>
### `x= e` (operators)

binds or assigns: inside my(…) a declaration, my(x= 1), f(x)= …; elsewhere an assignment to a mut name or a place, v\[i\]= e

<a id="op-3d-3d"></a>
### `a == b` (operators)

whether a and b are equal, comparable items only (1 == 1.0 is True, a str and a number are refused), two dictionaries by key, whatever the order (\[a: 1, b: 2\] == \[b: 2, a: 1\] is True); it chains, 1 == x == y

<a id="op-3d-3d-3d"></a>
### `a === b` (operators)

whether a and b are identical, as a set keeps one of them: of different kinds never, two dictionaries in the same order only, and never an error (spec §8); it chains

<a id="op-3e"></a>
### `a > b` (operators)

whether a is greater than b, comparable items only; it chains, as \<

<a id="op-3e-3d"></a>
### `a >= b` (operators)

whether a is greater than or equal to b, comparable items only; it chains, as \<

<a id="op-3e-3e"></a>
### `x >> n` (operators)

x shifted right by n bits, towards 0 as gp's shift(x, -n): -5 \>\> 1 is -2; \>\> starts a hyper operator too, \>\>+\<\<

<a id="op-3e-3e-3d"></a>
### `x>>= e` (operators)

x= x \>\> e: x a mut name or a place, evaluated once

<a id="op-3e-3e-5b-6a-5d"></a>
### `M >>[j]` (operators)

the element j of each row of the matrix M, \[r\[j\] \|r \<- M\]: \[\[1,2\], \[3,4\]\] \>\>\[1\] is \[2,4\]; j an index as v\[j\] takes, a range too

<a id="op-3e-3e-6f-70"></a>
### `a >>op s` (operators)

op of each element of the list a and s, recursive on nested lists: \[1,2\] \>\>\* 2 is \[2,4\]

<a id="op-3e-3e-6f-70-3c-3c"></a>
### `a >>op<< b` (operators)

op place by place on the lists a and b, of one length, recursive on nested lists: \[1,2\] \>\>+\<\< \[3,4\] is \[4,6\]; op one of + - \* / // % \^ \~ \~\* and the comparisons

<a id="BEGIN"></a>
### `BEGIN{…}` (control)

runs first, before the program and the INITs (phase "START"); sees the startup's names only; stands for its value, my(sep= BEGIN{ … })

<a id="END"></a>
### `END{…}` (control)

at the top level, a defer of the program: runs when the program ends (its last part, an error, exit) if the program got to it, the last met first

<a id="Euler"></a>
### `Euler` (numbers)

Euler's constant γ (gp's Euler), exact; e is exp(1)

<a id="INIT"></a>
### `INIT{…}` (control)

runs before the program, after the BEGINs, each in the order met; sees the startup's names only; stands for its value

<a id="Mod"></a>
### `Mod(a, num n)` (numbers)

a modulo n, a value carrying its modulus, as gp's Mod: + - \* / and \^ stay modular (Mod(3, 7)\^200 by modular powering), a whole number with a Mod joins its modulus, == with a whole number compares within it, no order (lift(m) \< 3); Mods with different moduli make a pending value, known modulo their gcd: what that knowledge answers is answered, else an error names why

```
? Mod(3, 7)^200
> Mod(2, 7)
? Mod(10, 7) == 3
> True
? (Mod(1, 6) + Mod(1, 4)) == Mod(0, 2)
> True
```

<a id="NF1C"></a>
### `NF1C(str s)` (text)

s in NF1C: each cluster in NFKC where that is shorter in code points and one cluster, else in NFC

<a id="NFC"></a>
### `NFC(str s)` (text)

s in Unicode normalization form C, composed

<a id="NFD"></a>
### `NFD(str s)` (text)

s in Unicode normalization form D, decomposed

<a id="NFKC"></a>
### `NFKC(str s)` (text)

s in Unicode normalization form KC, compatibility composed

<a id="NFKD"></a>
### `NFKD(str s)` (text)

s in Unicode normalization form KD, compatibility decomposed

<a id="Pi"></a>
### `Pi` (numbers)

the number π, exact: a symbolic form, shown as Pi, its digits on demand

<a id="UTF_16"></a>
### `UTF_16` (types)

an alias of the aspect UTF\_16LE (spec §7a.1)

<a id="UTF_16BE"></a>
### `UTF_16BE` (types)

the aspect of bytes as the code points of UTF-16, big-endian, strict

<a id="UTF_16LE"></a>
### `UTF_16LE` (types)

the aspect of bytes as the code points of UTF-16, little-endian, strict

<a id="UTF_32"></a>
### `UTF_32` (types)

an alias of the aspect UTF\_32LE (spec §7a.1)

<a id="UTF_32BE"></a>
### `UTF_32BE` (types)

the aspect of bytes as the code points of UTF-32, big-endian, strict

<a id="UTF_32LE"></a>
### `UTF_32LE` (types)

the aspect of bytes as the code points of UTF-32, little-endian, strict

<a id="UTF_8"></a>
### `UTF_8` (types)

the aspect of bytes as the code points of UTF-8, strict: a byte sequence that is no scalar value refused

<a id="op-5b-5d"></a>
### `v[i]` (operators)

the element i of v, from 0, a negative i from the end: \[1,2,3\]\[-1\] is 3; v\[i .. j\] the elements i to j; v\[\<n\] the first n, an error where there are fewer; v\[\<n?\] at most n, a ? after a limit taking what is there, so a short list needs no test: \[1,2\]\[\<5?\] is \[1,2\], v\[(\# - n)? .. \# - 1\] the last n; a str by characters; of a record the item there with its key, \[a: 1, b: 2\]\[1\] is b:2, r\[a:\] its part a, r\[:\] its keys by cmp and r\[:\#\] each key once with its count; of a type of your own what its case gives, my(\#\_(road r)= …, \_\[\_\](road r, nat n)= …), and of a key \_\[\_:\](road r, str k)= …; its value form \_\[\_\], (v, i) -\> v\[i\], and \_\[\_:\]

<a id="op-5b-62-79-74-65-5d"></a>
### `[byte](x[, form])` (types)

the UTF-8 bytes of the str x (of its form), \#\[byte\]("é") is 2; of a list its numbers from -128 to 255; a list of byte, printed b"…", kept as small as the bytes are; str(b) the str of the bytes b, well-formed UTF-8

<a id="op-5c"></a>
### `M\` (operators)

the transpose of the matrix M (a list of rows), as transpose(M): \[1,2,3\]\\ is \[\[1\], \[2\], \[3\]\]; its value form \_\\

<a id="op-5e"></a>
### `a ^ b` (operators)

a to the power b, exact, right-associative: 2\^3\^2 is 2\^9; its right operand binds the prefix -: 2\^-3/8 is (2\^-3)/8

<a id="op-5e-3d"></a>
### `x^= e` (operators)

x= x \^ e: x a mut name or a place, evaluated once

<a id="_1"></a>
### `_1, _2, …` (operators)

the arguments of the function without a name around it, where a function is asked for: select(\[1, 2, 3\], \_1 \> 1), fold(\[1, 2, 3\], \_1 + \_2, 0); in a method and a caster the value it is for, in a walk the item, \[\_1 \* 2 \|\[1, 2, 3\]\]; \^\_1 the \_1 one function further out

<a id="_n"></a>
### `_n` (operators)

the count of the items a walk has read, 1 at the first: for(line \<- stdin, print(\_n, "\\t", line)), \[\[\_n, \_1\] \|\["a", "b"\]\]; of a handle all that was read from it; \^\_n that of the walk around

<a id="_perlish"></a>
### `_perlish` (_perlish)

Perl's case names as aliases of rud1's

`use(_perlish)`, a statement, gives to the end of its block each alias as a dot-underscore name, `s._ucfirst()` and `.ucfirst` in a `._` chain, and in the name space `str`, `str.ucfirst(s)`; the canonical names stay, and the normalized form shows them. Each takes a str or a list of str, as its canonical name does.

- uc → str.\[case: upper\]
- lc → str.\[case: lower\]
- ucfirst → str.\[case.first: title\] -- Perl's ucfirst maps to titlecase too: "ǆemal" gives "ǅemal"
- lcfirst → str.\[case.first: lower\]
- fc → str.\[case: fold\]

```
? use(_perlish); [" "._join("a red fox"._splitw.ucfirst()), str.uc("ß"), "ABC"._lcfirst()]
> ["A Red Fox","SS","aBC"]
? use(_perlish); [["Ab", "cD"]._lc(), str.fc("Straße")]
> [["ab","cd"],"strasse"]
```

<a id="abs"></a>
### `abs(num x)` (numbers)

the absolute value of the number x, exact

<a id="alias"></a>
### `alias` (control)

a word of a declaration: my(.alias a= b), a is another name of b (gp's alias(a, b))

<a id="and"></a>
### `and(a, b)` (control)

True when both bools are, b evaluated only when a is True

<a id="apply"></a>
### `apply(L, f)` (lists)

f of each element of L, lazily, as \[f(x) \|x \<- L\]; an element with a key is its key and value together, .k and .v, and the result keeps the keys (gp's apply)

```
? my(L= [1, 2, 3]); apply(L, (x) -> x^2)
> [1,4,9]
? my(L= [1, 2, 3]); [x^2 |x <- L]
> [1,4,9]
? my(d= [b: 2, a: 1]); apply(d, (e) -> e.v + 1)
> [b:3,a:2]
? my(d= [b: 2, a: 1]); [e.v + 1 |e <- d]
> [3,2]
```

Calls: [`__CORE__.walked`](#__CORE__.walked)

<a id="await"></a>
### `await(L, @mode[...1])` (parallel)

a run's result, or a list's by its mode (spec §9a): L.\_await(), L.\_await("first\_ok")

```
? my(r= task(() -> 1 + 2)._run()); r._await()
> 3
? my(L= [task(() -> 1 + 2)._run(), task(() -> 2 * 3)._run()]); L._await()
> [3,6]
```

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.named_last`](#__CORE__.named_last), [`and`](#and), [`error`](#error), [`if`](#if), [`str`](#str)

<a id="bare_000"></a>
### `bare_000` (bare_000)

embed and the name spaces env, fs, process, sys

Every method of the language has its bare name by itself: `f(x, …)` is `x._f(…)`, the value first, `sort(L)` is `L._sort()`, `fold(L, f, a)` is `L._fold(f, a)`, `exit(n)` ends the program. No list says so, the definitions do. The bare modules give only what no method of a value says: this one `embed(…)` (with `embed.dir(…)`), the core's `._embed(…)`, and the name spaces `env`, `fs`, `process` and `sys`. `my(…)`, with its chain (`my.mut(…)`, `my.sint(…)`, …), `use(…)` and `no(…)` are the core's own names: reserved, one fixed meaning, there whether this module is loaded or not. So are the types, `str`, `uint`, the short `int`, `nat`, `rat`, the native `s8` to `s128` and `u1` to `u128`.

A scope's rules come from the core, from where they stand to the end of the block and in the blocks inside it, tightened only (`mut= True` below a `False` is a compile error): `._my.words(mut= False)` forbids a word of a binding (`mut`, `alias`), the error "'.mut' is forbidden in this scope", so a scope without `mut` is pure. `__CORE__.exit.allowed(False)` refuses the program's end there: an `exit(n)` written in the scope gives the error "exit is refused in this scope" back instead, as a library's scope wants. rud1's own startup and modules are not bound by a program's rules. Naming rules (a prefix, a case per kind of name) are style, left to a site's style check outside the compiler, `rud1 --check-style`.

Skipped, `embed("f")` gives "undeclared 'embed'"; `._embed("f")` names it for sure.

- embed("data.txt") → .\_embed("data.txt")
- embed.dir("data") → .\_embed.dir("data")
- env.get(k) → .\_env.get(k) -- as \[key\](.\_env)
- fs.read(p) → .\_fs.read(p) -- as the other fs. functions
- process.\[start:\] → .\_process.\[start:\]
- sys.arg → .\_sys.arg -- the program's arguments; the same for sys.program, sys.exit.max, sys.signal.kill, sys.fd.max and the clock, sys.now()

<a id="bare_001"></a>
### `bare_001` (bare_001)

the bare I/O on the standard handles

The core has the standard handles' methods only: `._stdout._say(…)`, `._stdout._print(…)`, `._stdout._write(s)`, `._stdin._read()`, `str(stdin)` (its next item; the items to the end are `[str](stdin)`), and `._stdout._flush()`; this module gives the bare spellings, each another way of writing its method; `sayf` and `printf` too, for `._stdout._sayf(f, …)` and `._stdout._printf(f, …)`: where there is a bare `say`, there is a bare `sayf`. Inside a DEBUG block `say`, `print`, `sayf` and `printf` are the debug handle's.

A leading `._` names the language's own: `._self`, `._leave`, `._timeout`, `._now`, …, and the core's and this module's top names, `._say(…)` this module's `say`; skipped, `._say(1)` gives "undeclared '.\_say'".

The standard handles themselves, `stdin`, `stdout`, `stderr`, are this module's too, the core's `._stdin`, `._stdout`, `._stderr`; and `pipe()`, the core's `._pipe()`.

Skipped, `say(1)` gives "undeclared 'say'", `stdout._say(1)` "undeclared 'stdout'"; `._stdout._say(1)` names it for sure, and the names are then the program's to bind: `my(say(@v)= ._stdout._say("> ", @v))`.

- say(a, b) → .\_stdout.\_say(a, b)
- print(a, b) → .\_stdout.\_print(a, b)
- sayf(f, a) → .\_stdout.\_sayf(f, a)
- printf(f, a) → .\_stdout.\_printf(f, a)
- write(s) → .\_stdout.\_write(s)
- read() → .\_stdin.\_read()
- stdout → .\_stdout -- the standard handles, as stdin, stderr
- pipe() → .\_pipe() -- a fresh anonymous pipe at a child-process's start, cmd.\_run(out: pipe()); in a task's fd: list a two-way one; at 3 and up a plain pipe() is a pipe the child reads, the starter writing, .\_pipe.writer() one the child writes, .\_pipe.reader() the default written out

<a id="bare_002"></a>
### `bare_002` (bare_002)

the loops and the jumps

The core has the methods only; this module gives the bare spellings no definition of a method says: `for(x <- L, s)` binds a name, `while(c, s)` takes its condition again each round, and a jump belongs to no value. The other forms, `if(c, a, b)`, `and(a, b)`, `guard(x, h)`, `is_defined(x)`, are methods and have their bare names by themselves, with the method's laziness (`and(a, b)` evaluates `b` only where `a` is True).

Skipped, `while(c, s)` gives "undeclared 'while'", `defer(e)` "undeclared 'defer'"; the words stay reserved, no program binds one: who reads `while` knows what it is.

- while(c, s) → {c}.\_while(s)
- do {e} until c → {e}.\_do.until(c) -- the block first, its own scope, then the stop condition c, outside it
- for(x \<- L, s) → L.\_for((x) -\> s) -- a lambda assigns no outer `mut`: a loop that does is a `{…}.while` or a fold
- for(i= a, b, s) → \[a .. b\].\_for((i) -\> s)
- defer(e) → .\_defer(e) -- the jumps and the block's end
- leave(n, v) → .\_leave(n, v) -- the n-th block out left with v, the count first as next(n): leave() the innermost, leave(2) two, leave(, v) with v
- next(n) → .\_next(n) -- the n-th loop out goes to its next round
- leave.loop(n, v) → .\_leave.loop(n, v) -- loops only, a { … } not counted
- leave.for(n, v) → .\_leave.for(n, v) -- for loops only; leave.while, leave.until the same
- next.for(n) → .\_next.for(n) -- for loops only; next.while, next.until the same
- return(v) → .\_return(v) -- the function's end with v: a leave never crosses a function boundary

<a id="bare_003"></a>
### `bare_003` (bare_003)

words for a text, lower, upper and splitw

Three short names for what every filter does: a text in lower or in upper case, and its words. They are no more than convenience, so they stand here and not in the core: `lower(s)` is `str.[case: lower](s)`, and what else there is to say of a case, `case.first:`, `form:`, stays with `str.[…]`. Of a `[byte]`, `lower` and `upper` change the letters A to Z only, as the protocols written in bytes mean them; `splitw` cuts it at ASCII white space.

Skipped, `lower(s)` gives "undeclared 'lower'", `s._splitw()` "undeclared '\_splitw'", and the names are the program's to bind.

- lower(x) → str.\[case: lower\](x) -- of a \[byte\] A to Z only
- upper(x) → str.\[case: upper\](x) -- of a \[byte\] a to z only
- splitw(s) → \[w \|w \<- split(s, re"\\s+"), "" != w\] -- the parts between white space, none empty

<a id="ber"></a>
### `ber` (types)

the aspect of bytes as ASN.1's BER compressed integers (Perl's w), the high group first

<a id="binand"></a>
### `binand(num a, num b)` (bit)

the bits of a and b both set; a negative number as in two's complement

```
? ._binand(12, 10)
> 8
```

<a id="binnot"></a>
### `binnot(num a)` (bit)

every bit flipped, two's complement

```
? ._binnot(5)
> -6
```

<a id="binomial"></a>
### `binomial(num n, num k)` (numbers)

the binomial coefficient of whole numbers n and k, n negative too, 0 for k below 0 (gp's binomial)

```
? binomial(5, 2)
> 10
? binomial(-1, 3)
> -1
```

<a id="binor"></a>
### `binor(num a, num b)` (bit)

the bits of a or b set

```
? ._binor(12, 10)
> 14
```

<a id="binxor"></a>
### `binxor(num a, num b)` (bit)

the bits set in one of a and b

```
? ._binxor(12, 10)
> 6
```

<a id="bit"></a>
### `bit` (bit)

the bit functions as bare names ("yes")

use(bit, \_\_MAIN\_\_) gives binand, binnot, binor, binxor, bitand, bitclear, bitflip, bitneg, bitnegimply, bitor, bitset, bittest and bitxor to the program, each another name of the language's .\_bitand(a, b), …; a list lands a part: use(bit, \_\_MAIN\_\_, \[bitand, bitor\]). After a plain use(bit), bit.bitand(a, b) is .\_bitand(a, b). Without either, a.\_bitand(b) and .\_bitand(a, b) work. Why a module: the bare modules stay small, and few programs work on bits.

```
? use(bit, __MAIN__); [bitand(6, 3), bitor(6, 3), bitxor(6, 3)]
> [2,7,5]
```

<a id="bitand"></a>
### `bitand(num a, num b)` (bit)

the same as [`binand`](#binand) (gp's name)

```
? ._bitand(12, 10)
> 8
```

<a id="bitclear"></a>
### `bitclear(num x, num n)` (bit)

x with bit n off; [`binxor`](#binxor), for no number of all but one bit

```
? ._bitclear(15, 1)
> 13
```

Calls: [`__CORE__.bit`](#__CORE__.bit), [`__CORE__.bit_sign`](#__CORE__.bit_sign), [`if`](#if)

<a id="bitflip"></a>
### `bitflip(num x, num n)` (bit)

x with bit n the other way

```
? ._bitflip(8, 0)
> 9
```

Calls: [`__CORE__.bit`](#__CORE__.bit), [`binxor`](#binxor)

<a id="bitneg"></a>
### `bitneg(num x, num @n[...1])` (bit)

every bit flipped; of n\[0\] \>= 0 only the low n\[0\] bits are kept (gp)

```
? ._bitneg(5, 4)
> 10
```

Calls: [`__CORE__.bit`](#__CORE__.bit), [`binand`](#binand), [`binnot`](#binnot), [`if`](#if), [`or`](#or)

<a id="bitnegimply"></a>
### `bitnegimply(num x, num y)` (bit)

the bits of x not in y

```
? ._bitnegimply(12, 10)
> 4
```

Calls: [`binand`](#binand), [`binnot`](#binnot)

<a id="bitor"></a>
### `bitor(num a, num b)` (bit)

the same as [`binor`](#binor) (gp's name)

```
? ._bitor(12, 10)
> 14
```

<a id="bitset"></a>
### `bitset(num x, num n)` (bit)

x with bit n on

```
? ._bitset(8, 1)
> 10
```

Calls: [`__CORE__.bit`](#__CORE__.bit), [`__CORE__.bit_sign`](#__CORE__.bit_sign), [`if`](#if)

<a id="bittest"></a>
### `bittest(num x, num n)` (bit)

whether bit n of x is on

```
? [._bittest(5, 0), ._bittest(5, 1)]
> [True,False]
```

Calls: [`__CORE__.bit`](#__CORE__.bit), [`__CORE__.bit_sign`](#__CORE__.bit_sign), [`if`](#if)

<a id="bitxor"></a>
### `bitxor(num a, num b)` (bit)

the same as [`binxor`](#binxor) (gp's name)

```
? ._bitxor(12, 10)
> 6
```

<a id="bool"></a>
### `bool(x)` (types)

x as a bool: bool() the type, bool(1) True; of a str the bool it writes, bool("False") is False

<a id="bool.mode"></a>
### `bool.mode` (bool.mode)

what a condition takes

The mode is on the policy scale: dflt (0, rud1's own and the default), strict (1), lax (2). Under dflt and lax a condition (of if, while, !, and, or, a guard) takes a value of any type by that type's view bool(x) (a view named by its target type): False for the type's zero or empty (0, "", \[\], an empty record, set or \[byte\]), True for everything else ("0", \[0\], \[\[\]\] are True); a type of the program's by the caster its block gives, .bool. { T= … }; under strict a condition takes a bool only, and bool(x) is written. From outside, -p.bool.mode=strict, it binds the code; in code use(bool.mode).strict() asks strict conditions to the end of the block, and use(bool.mode).lax() lax ones, written out where a company policy (a file of an overlay's \_\_h/init\_leave/ with use(bool.mode).strict();) moves the default to strict. The normalized code shows each condition under use(bool.mode).lax() as its comparison (n != 0, \#L != 0), or as bool(x) where the type is not seen in the code; a text or \[byte\] literal as written. A literal condition is fixed when compiled, the compile error "this branch never runs", and so is a list written out. The module itself binds nothing: the two switches are all there is to it.

```
? use(bool.mode).lax(); my(f(L)= if(L, "y", "n")); f([0])
> "y"
```

<a id="call"></a>
### `call(f, L)` (lists)

f with the elements of L as its arguments, f(@L)

```
? call(max, [2, 9])
> 9
```

<a id="cat"></a>
### `cat(L)` (program)

one handle over the files the list L names, read one after the other, as the shells' cat reads them: "-" is standard input, cat(\[,\]) reads nothing, cat("a") is one file; also fs.cat(L). Each file is opened when its turn comes, so an endless one before it is no harm; its last line stays a line of its own, with or without a line end, and a read to the end joins the files as they are. A file that does not open is told on standard error, the program's name before the error's own text, the others are read all the same, and the program's status is then 1 where it would have been 0 (exit(0) written out stays 0): a filter need not write that out each time. Who handles a missing file otherwise opens each one: \[h \<- \[open(p) \|p \<- L\], line \<- h\]

```
? #[str](cat([,]))
> 0
```

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.handle`](#__CORE__.handle), [`__CORE__.has_name`](#__CORE__.has_name), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined), [`split`](#split)

<a id="ccy"></a>
### `ccy` (ccy)

currencies of ISO 4217, each a type of decimals of its own

A module: use(ccy) gives the enum ccy, the currencies by their codes: ccy.EUR is one, str(ccy.EUR) its code "EUR", uint(ccy.EUR) its number 978, ccy() all of them in the order of the table. And for the amounts a type per currency, of the same name: ccy.EUR("12.34"), str(ccy.JPY(1500)) is "1500". They are ccy.CNY, ccy.EUR, ccy.GBP, ccy.USD (2 decimals), ccy.JPY (0), ccy.KWD (3), ccy.CLF (4), ccy.XTS (the code for tests) and ccy.XXX (no currency), these two without a minor unit: exact, any number of decimals. ccy.EUR.decimals is 2 (oo for XTS and XXX). Two currencies never mix: ccy.EUR(1) + ccy.USD(1) is an error; a program converts by the number and its own rate, ccy.EUR(srat(x) \* rate). The table below is written as a generator (to come) from SIX's list-one.xml (ISO 4217, the current codes) would write it: a type and a presentation for each alphabetic code, by its minor units (CcyMnrUnts; N.A. as %s), and its numeric code in the enum.   ? use(ccy); \[ccy.EUR("12.34"), str(ccy.JPY(1500)), str(ccy.EUR), uint(ccy.EUR), ccy.KWD.decimals\]   \> \[12.34,"1500","EUR",978,3\]   ? use(ccy); \[str(c) \|c \<- ccy()\]   \> \["CNY","EUR","GBP","JPY","KWD","CLF","USD","XTS","XXX"\]   ? use(ccy); str(ccy.XTS("0.125") + ccy.XTS(1))   \> "1.125"

<a id="ceil"></a>
### `ceil(real x, num step= 1)` (numbers)

the least whole number not below x; with a step, the least multiple of it

```
? ceil(-1/2)
> 0
? ceil(7/2, 2)
> 4
```

Calls: [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="centerlift"></a>
### `centerlift(m)` (numbers)

the residue of the Mod m nearest 0, in (-n/2, n/2\]; a whole number as it is; of a list each element (gp's centerlift)

```
? centerlift(Mod(6, 7))
> -1
```

<a id="cmp"></a>
### `cmp(a, b)` (lists)

-1, 0 or 1 by the order of comparable items, 0 exactly when a === b; two kinds, or two numbers not told apart, are an error

```
? cmp(1, 2)
> -1
? cmp("b", "a")
> 1
```

<a id="codepoint"></a>
### `codepoint(x[, form])` (text)

the code points of the str x in order (of its form, "NFC", "NFD", "NFKC" or "NFKD"), a list of codepoint, \# of it their number; str(L) the str of the code points L, str(\[65\]) is "A"

<a id="col"></a>
### `col(v)` (lists)

the column of v: a list of one-element rows (spec §7)

```
? my(v= [1, 2]); col(v)
> [[1], [2]]
```

<a id="contfrac"></a>
### `contfrac(num x)` (numbers)

the regular continued fraction of x: contfrac(1/3) is \[0,3\]

<a id="contfrac.nearest"></a>
### `contfrac.nearest(num x)` (numbers)

the continued fraction of the nearest of x's convergents: contfrac.nearest(1/3) is \[0,3\]

<a id="convert"></a>
### `convert(x, p)` (data)

x through the pair p= \[r, w\]: read by r, written by w, its named fields passed on; x a str or a \[byte\], the result a \[byte\]

```
? my(s= "2026-31"); convert(s, [t{y:$uint "-" d:$uint}, t{d:$uint "/" y:$uint}])
> b"31/2026"
```

Calls: [`if`](#if), [`named`](#named), [`pack`](#pack), [`unpack`](#unpack)

<a id="csv"></a>
### `csv` (csv)

CSV and TSV text as rows of fields, RFC 4180

A module: use(csv); [`csv.row`](#csv.row)(s, ",") reads the str s as rows, each a list of its fields (str); [`csv.table`](#csv.table)(s, ",") the same rows, checked against the first, the header; [`csv.record`](#csv.record)(s, ",") each row after the header as a record by it, a column that stands there twice a name twice; [`csv.column`](#csv.column)(h, "2,name") the columns a list names in the header h; [`csv.line`](#csv.line)(fs, ",") writes a row back, [`csv.field`](#csv.field)(f, ",") one field of it, and [`csv.number`](#csv.number)(s) reads a field as a number where it is one. The separator is "," for CSV, "\\t" for TSV, or another one character (not ", CR or LF); TSV is quoted as CSV is (as csvkit's -t). A field is quoted where it holds the separator, a ", a CR or a LF; inside quotes "" is one ", and the separator and line ends are the field's. A line ends with CRLF or LF; the last one may lack it. Spaces belong to the field. The bytes are read, not the characters, as every other program reads a CSV: a mark behind a separator or a quote leaves it one. Refused, never guessed: a " inside a field that is not quoted, anything but the separator or a line end after a closing quote, a quote not closed, a CR alone; for table and records a row with more or fewer fields than the header. Each error names the line where it is. Not here (the community is invited to deliver more): a separator of more than one character, other quote or escape characters, comments, the types of the fields (they stay str).

<a id="csv.column"></a>
### `csv.column(h, str cols)` (csv)

the columns that the str cols names in the header h, as indexes from 0 in the order named: a list split by ",", each a name of h, a number from 1, or a range of numbers, 2-4, 3- (to the last); a number that is also a name of h is refused, as is a name not in h

```
? use(csv); csv.column(["id", "name", "n"], "n,1-2,name")
> [2,0,1,1]
```

Calls: [`and`](#and), [`error`](#error), [`grapheme`](#grapheme), [`if`](#if), [`or`](#or), [`split`](#split), [`str`](#str), [`uint`](#uint)

<a id="csv.field"></a>
### `csv.field(str f, str sep)` (csv)

the field f (a str) as a CSV or TSV line writes it with the separator sep: in quotes, each " doubled, where it holds sep, a ", a CR or a LF

```
? use(csv); [csv.field("a", ","), csv.field("a,b", ","), csv.field("say \"hi\"", "\t")]
> ["a","\"a,b\"","\"say \"\"hi\"\"\""]
```

Calls: [`and`](#and), [`bool`](#bool), [`csv.check`](#csv.check), [`if`](#if), [`match`](#match), [`split`](#split), [`str`](#str), [`subst`](#subst)

<a id="csv.line"></a>
### `csv.line(part, str sep)` (csv)

the fields fs as one line of CSV or TSV with the separator sep, each written by field, without the line end

```
? use(csv); csv.line(["a", "b,c", ""], ",")
> "a,\"b,c\","
```

Calls: [`csv.field`](#csv.field)

<a id="csv.number"></a>
### `csv.number(str s)` (csv)

the str s read as a number when it is one, \[x\], else \[\]: an optional sign, digits, and a point with digits after it; exact, a rational (1.5 is 3/2)

```
? use(csv); [csv.number("-1.25"), csv.number("007.05"), csv.number("1e3"), csv.number("")]
> [[-1.25], [7.05], [,], [,]]
```

Calls: [`bool`](#bool), [`if`](#if), [`match`](#match), [`rat`](#rat)

<a id="csv.record"></a>
### `csv.record(str s, str sep)` (csv)

the rows of the CSV or TSV text s after its first, the header: each a record of its fields by the header's names, in their order; refused as table refuses

```
? use(csv); csv.record("name,n\nab,1\ncd,2\n", ",")
> [[name:"ab",n:"1"], [name:"cd",n:"2"]]
? use(csv); csv.record("name,phone,phone\nAda,12,34\n", ",")[0][phone:].v
> ["12","34"]
```

Calls: [`csv.table`](#csv.table), [`for`](#for), [`if`](#if)

<a id="csv.row"></a>
### `csv.row(str s, str sep)` (csv)

the rows of the CSV or TSV text s (RFC 4180) with the separator sep, each a list of its fields (str); an empty s has none

```
? use(csv); csv.row("a,\"b,c\"\r\n\"say \"\"hi\"\"\",2\n", ",")
> [["a","b,c"], ["say \"hi\"","2"]]
```

Calls: [`and`](#and), [`csv.check`](#csv.check), [`csv.parts`](#csv.parts), [`error`](#error), [`for`](#for), [`grapheme`](#grapheme), [`if`](#if), [`or`](#or), [`str`](#str)

<a id="csv.table"></a>
### `csv.table(str s, str sep)` (csv)

the rows of the CSV or TSV text s, as row gives them, its first the header: refused where a row has more or fewer fields than it

```
? use(csv); csv.table("name,n\nab,1\n", ",")
> [["name","n"], ["ab","1"]]
```

Calls: [`csv.row`](#csv.row), [`error`](#error), [`for`](#for), [`if`](#if), [`split`](#split), [`str`](#str)

<a id="decimal"></a>
### `decimal(x, num @n)` (types)

x as a decimal, exact: decimal(1/4) is 0.25, decimal("0.25") the str read; decimal(1/3, 2) is an error (no exact decimal)

<a id="defer"></a>
### `defer(e)` (control)

e runs when the block ends, however it ends (an error, a leave, an exit too), the last deferred first; its arguments evaluated where it stands

<a id="delete"></a>
### `delete(p)` (lists)

takes the part or the element p, r.\[city:\] or L.\[2\], out of the my.mut name it stands in and gives its value; r.\[city:\].delete() the same

<a id="dict"></a>
### `dict(m)` (types)

a record whose keys are all str, each there once, as a type: my(dict d= …); dict(m) is m as one, a \[:: …\] with one value for each key too

```
? my(m= [:: a: 1, b: 2]); dict(m)
> [a:1,b:2]
```

<a id="do"></a>
### `do {e} until c` (control)

e, then again and again until the bool c is True, tested after each round; {e} its own scope, c outside it; its normal form {e}.\_do.until(c)

<a id="dot"></a>
### `dot(v, w)` (lists)

the sum of the products of the elements of v and w at each place

```
? my(v= [1, 2, 3], w= [4, 5, 6]); dot(v, w)
> 32
```

Calls: [`__CORE__.call`](#__CORE__.call), [`error`](#error), [`if`](#if), [`sum`](#sum)

<a id="embed"></a>
### `embed("path")` (program)

the bytes of the file at path, read when the program is compiled, so the run needs no file

<a id="embed.dir"></a>
### `embed.dir("path")` (program)

the files of the folder at path, read when compiled: a list of \[name, bytes\]

<a id="env"></a>
### `env` (program)

the name space of the process's environment: env.get(name); .\_env the whole record, \[key\](.\_env) its names

<a id="env.get"></a>
### `env.get(str name)` (program)

the value of the environment variable name, a str; null where it is not set

<a id="error"></a>
### `error(msg, @v)` (program)

the error state with the message msg: the run ends with it unless a guard takes it

<a id="errorf"></a>
### `errorf(fmt, @v)` (program)

the error state with the message fmt filled in by v, as sayf: errorf("bad %d", 3)

<a id="except"></a>
### `except(s, t)` (lists)

the elements of the list s that are not in t, each once, in the order of s; of a set a set

```
? ["web", "db", "mail"]._except(["db"])
> ["web","mail"]
```

<a id="exit"></a>
### `exit(num n, str @msg[...1])` (program)

a message that is not defined: the host writes its dying message

Calls: [`if`](#if), [`is_defined`](#is_defined)

<a id="exit.status"></a>
### `exit.status()` (program)

the status of the exit under way, in a defer or in a function a defer calls; null while none is

<a id="exp"></a>
### `exp(num x)` (numbers)

e to the power x, exact: exp(0) is 1, exp(1) is e

<a id="f64"></a>
### `f64(x)` (types)

the type of IEEE 754 binary64 numbers, f64(); the cast f64(x) is not built yet

<a id="floor"></a>
### `floor(real x, num step= 1)` (numbers)

the greatest whole number not above x; with a step, the greatest multiple of it

```
? floor(-1/2)
> -1
? floor(-654, 100)
> -700
```

Calls: [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="fold"></a>
### `fold(L, f, @a[...1])` (lists)

f of the result so far and each element of L in turn, from the first element's value or from the start a; fold(L, f) of an empty list: null; of a record an element is its key and value together, .k and .v

```
? my(L= [1, 2, 3, 4]); fold(L, (a, b) -> a + b)
> 10
? my(L= [1, 2]); fold(L, (a, b) -> a - b, 10)
> 7
? my(d= [b: 2, a: 1]); fold(d, (s, e) -> s + e.v, 0)
> 3
```

Calls: [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.pure`](#__CORE__.pure), [`__CORE__.walked`](#__CORE__.walked), [`for`](#for), [`if`](#if)

<a id="for"></a>
### `for(x <- L, e)` (control)

e for each element x of the list (or the items of the handle) L, in order

<a id="format"></a>
### `format` (types)

a text with fields, f"…", called with the values that go into them, each taken by one; its value is the text.

A field is %d of a whole number, %s of any value, %.2f of a number with its decimals; %6d is six wide, %-6s too and to the left, %% writes a %. A plain "…" is one where a slot asks for it, format(s) makes one of a text

```
? f"%3d %s".(7, "swans")
> "  7 swans"
? my(row= f"%-6s|%5.2f"); [row(_1[item:].v, _1[price:].v) |[[item: "tea", price: 2.5], [item: "cake", price: 11/3]]]
> ["tea   | 2.50","cake  | 3.67"]
? apply([1, 2], f"%03d")
> ["001","002"]
```

<a id="format.format"></a>
### `format.format(s)` (format)

the template of parts that writes what Perl's sprintf(s, ...) writes;

it reads too, and its tree holds the padding: plain values go through sprintf

```
? use(format).format("%s|%s")
> t{(*policy.pack.unverified: 2) a* "|" a*}
? str(pack(["ab", "cd"], use(format).format("%s|%s")))
> "ab|cd"
? unpack(b"   42|ab", use(format).format("%5d|%s"))
> [[b"   ", [[42]]],b"|",b"ab"]
? str(pack([[b"   ", [[42]]], "ab"], use(format).format("%5d|%s")))
> "   42|ab"
```

Calls: [`format.fmt_pieces`](#format.fmt_pieces)

<a id="format.sprintf"></a>
### `format.sprintf(s0, @w0, all= False)` (format)

the text of the values w0 by the format s0, as Perl's sprintf writes it

A conversion not translated yet is an error that names it ("not yet"). %T writes the value's type name, with a width and - as %s, no precision: %N$ takes value N, a value as often as fields take it:

```
? use(format).sprintf("%5d|%-4s|", 42, "ab")
> "   42|ab  |"
? use(format).sprintf("%.3f %x %e", 2/3, 255, 12345)
> "0.667 ff 1.234500e+04"
? use(format).sprintf("%-6T|%s", 3, 3)
> "uint  |3"
? use(format).sprintf("%2$s %1$s %2$s", "a", "b")
> "b a b"
```

Calls: [`and`](#and), [`error`](#error), [`for`](#for), [`format.fmt_exact`](#format.fmt_exact), [`format.fmt_is_number`](#format.fmt_is_number), [`format.fmt_pieces`](#format.fmt_pieces), [`format.fmt_rational`](#format.fmt_rational), [`format.fmt_unindex`](#format.fmt_unindex), [`format.fmt_unstar`](#format.fmt_unstar), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or), [`pack`](#pack), [`set`](#set), [`str`](#str)

<a id="fs"></a>
### `fs` (io)

the name space of the file system: fs.read, fs.write, fs.list, fs.stat, fs.exists, …

<a id="fs.can_read"></a>
### `fs.can_read(str path)` (io)

whether this process may read path, access(2)

<a id="fs.can_run"></a>
### `fs.can_run(str path)` (io)

whether this process may run path (a folder: enter it), access(2)

<a id="fs.can_write"></a>
### `fs.can_write(str path)` (io)

whether this process may write path, access(2)

<a id="fs.cat"></a>
### `fs.cat(L)` (io)

one handle over the files the list L names, read one after the other, cat(L): "-" is standard input, a file that does not open is told on standard error and passed over, the status 1 at the end

<a id="fs.chmod"></a>
### `fs.chmod(str path, num mode)` (io)

sets the permission bits of path to mode (0 .. \\o{7777}), chmod(2)

<a id="fs.cwd"></a>
### `fs.cwd()` (io)

the path of the folder the process works in

<a id="fs.exists"></a>
### `fs.exists(str path)` (io)

whether there is something at path

<a id="fs.list"></a>
### `fs.list(str path)` (io)

the names in the folder at path, sorted, without . and ..

<a id="fs.mkdir"></a>
### `fs.mkdir(str path)` (io)

makes the folder path, 0770 cut by the umask

<a id="fs.read"></a>
### `fs.read(str path)` (io)

the bytes of the file at path, read whole

<a id="fs.remove"></a>
### `fs.remove(str path)` (io)

removes the file (or the empty folder) at path

<a id="fs.rename"></a>
### `fs.rename(str from, str to)` (io)

renames from to to, rename(2)

<a id="fs.stat"></a>
### `fs.stat(str path)` (io)

what stat(2) tells of path: \[kind: "file" or "dir" or …, size:, modified: seconds since 1970, mode:\]

<a id="fs.temp"></a>
### `fs.temp()` (io)

makes a new folder under the system's temporary folder (TMPDIR, else /tmp), its name unguessable, made exclusively, mkdtemp(3): its path

<a id="fs.tree"></a>
### `fs.tree` (fs.tree)

folders as trees, on fs.list and fs.stat. The bare

use.\[grant: \[fs\]\](fs.tree) joins it to the language's name space fs, as fs.tree; fs.list and the rest stay the language's. A path is the names fs.list gives joined by "/"; a list of paths is sorted as fs.list sorts names (by their bytes). A link is not followed into: walk lists it, remove removes the link, copy copies what it names. [`fs.tree.walk`](#fs.tree.walk)(d) every path below the folder d; [`fs.tree.glob`](#fs.tree.glob)(p) the paths the pattern p names; [`fs.tree.remove`](#fs.tree.remove)(p) removes p and all below it; [`fs.tree.copy`](#fs.tree.copy)(a, b) copies the file or the tree a to b, a new path, the modes kept; [`fs.tree.which`](#fs.tree.which)(name, path) the file this process may run that the search path path (PATH's form) finds for name.

<a id="fs.tree.copy"></a>
### `fs.tree.copy(str a, str b)` (fs.tree)

copies the file a, or the folder a with all below it, to b, a path not

there yet, each with its mode (cp -Rp a b, the times not kept; a folder's mode set after what it holds is copied, so a folder without w copies too): True

Calls: [`for`](#for), [`fs.tree.tree_join`](#fs.tree.tree_join), [`if`](#if)

<a id="fs.tree.glob"></a>
### `fs.tree.glob(str p)` (fs.tree)

the paths the pattern p names, sorted: in each part between / a \* any

characters, ? one, \[…\] one of a set, \[a-f\] a range too, \[!…\] one not in it, and a part \*\* any number of folders (none too), each path below there when it ends p; a name with a dot first only where the part has one (the shell's rule): fs.tree.glob("doc/fpov/\*.tex")

Calls: [`and`](#and), [`bool`](#bool), [`for`](#for), [`fs.tree.tree_join`](#fs.tree.tree_join), [`fs.tree.tree_kind`](#fs.tree.tree_kind), [`fs.tree.tree_part_re`](#fs.tree.tree_part_re), [`fs.tree.tree_shown`](#fs.tree.tree_shown), [`if`](#if), [`match`](#match), [`not`](#not), [`or`](#or), [`set`](#set), [`split`](#split)

<a id="fs.tree.remove"></a>
### `fs.tree.remove(str p)` (fs.tree)

removes p and all below it, a link itself (rm -r p): True

Calls: [`for`](#for), [`fs.tree.tree_join`](#fs.tree.tree_join), [`fs.tree.tree_kind`](#fs.tree.tree_kind), [`if`](#if)

<a id="fs.tree.walk"></a>
### `fs.tree.walk(str d)` (fs.tree)

every path below the folder d, sorted (find d -mindepth 1, its order by

bytes): fs.tree.walk("doc")

Calls: [`fs.tree.tree_below`](#fs.tree.tree_below), [`sort`](#sort)

<a id="fs.tree.which"></a>
### `fs.tree.which(str name, str path)` (fs.tree)

the first file in the folders of the search path path (PATH's

form, split by ":", an empty one the folder the process works in) named name that this process may run, null where none; a name with a / is itself: fs.tree.which("perl", env.get("PATH"))

Calls: [`and`](#and), [`for`](#for), [`fs.tree.tree_join`](#fs.tree.tree_join), [`fs.tree.tree_runs`](#fs.tree.tree_runs), [`if`](#if), [`split`](#split)

<a id="fs.write"></a>
### `fs.write(str path, b)` (io)

writes the bytes (or the str) b to the file at path, whole, replacing what was there: a new file beside the end of its links, renamed over it; fs.write.\[mode: in\_place\](path, b) writes the file itself, mode: append adds to its end; a new file 0660, cut by the umask, permission: n the permission bits, \\o{600}, in place of the old mode too. Replace / in\_place: other symlinks see it X / X, other hard links see it - / X (in\_place warns, \[file.hard\_links\]), mode kept X / X, owner kept - / X, atomic X / -

<a id="gcd"></a>
### `gcd(num x, num y)` (numbers)

the greatest common divisor of whole numbers, in two cases: gcd(num x, num y) of two, gcd(\[num\] L) of a list's elements; never negative, gcd(0, 0) 0 (gp's gcd)

```
? gcd(12, 18)
> 6
? gcd([12, -18, 8])
> 2
```

<a id="grapheme"></a>
### `grapheme(s)` (text)

the characters (grapheme clusters) of the str s, a list of str; "".\_join(L) the str of them; split(s) the same

<a id="guard"></a>
### `guard(e, h)` (control)

the value of e, or, where e is an error (or another state), h applied to it: guard(1/x, e -\> 0)

<a id="has"></a>
### `has(s, x)` (lists)

whether x is an element of the list or the set s, == to one of them; a value of another kind never is

```
? [[1, 2]._has(2), [1, 2]._has("2"), set(["a", "b"])._has("b")]
> [True,False,True]
```

<a id="hash"></a>
### `hash` (hash)

the hashes of a str or a \[byte\], each the runtime's own behind a \_\_CORE\_\_

function: use(hash); str(hash.sha256("abc")). [`hash.sha256`](#hash.sha256)(x) the SHA-256 of x, a hash.digest: a type of its own, so a digest is never taken for any other bytes. Written, say(d), str(d), it is lower-case hex digits, as sha256sum writes them; its bytes are d\[byte:\].v. Two of them compare, d == e.   ? use(hash); str(hash.sha256("abc"))   \> "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad"

<a id="hash.sha256"></a>
### `hash.sha256(x)` (hash)

the SHA-256 (FIPS 180-4) of the str x (its UTF-8 bytes) or of the bytes x, a hash.digest of 32 bytes

```
? use(hash); #hash.sha256("abc")[byte:].v
> 32
```

Calls: [`__CORE__.sha256`](#__CORE__.sha256)

<a id="hash.str"></a>
### `hash.str(hash.digest x)` (hash)

a digest as lower-case hex digits, two a byte

```
? use(hash); hash.sha256(b"abc") == hash.sha256("abc")
> True
```

Calls: [`grapheme`](#grapheme), [`uint`](#uint)

<a id="html"></a>
### `html` (html)

HTML by types, each value kept as it is and written at its place when rendered: type the values, much higher quality code

A module: use(html) gives the type html. An element is a record, plain data as any other: tag: its tag, the standard's attributes by their names, part: what is inside, a str, a number, an element, or a list of them (a list in it is read as if it stood open). html(x) casts it, and str(html(x)), say, %s and write give its text. The words are known when compiled: tag: p is the enum html.tag's, dir: rtl that of html.dir, disabled: True a bool; a tag, an attribute or a word that doesn't exist is an error before the program runs. A record made from data (tag: "p") is checked when html(…) takes it. A name of the program's own that is a tag too is an error there, as in every slot: write html.tag.i. An attribute of your own has a name that starts with data-, "data-price": 12. The places write each value once, when the page is rendered, from the inside out: between tags a value's text with & and \< escaped (an html is rendered, never escaped twice); in an attribute in double quotes with & \< " ' escaped; a name only when it is the standard's, or data- and then a..z, 0..9 or - (nothing can be escaped in a name: another is refused); an address only as an url whose scheme is http, https, mailto or none (a javascript: address is refused, however disguised). A 0 byte is refused at every place. There is no raw door: nothing takes markup as text, and the tags script and style, whose text no place escapes, are none of it, nor is the attribute style.   ? use(html); my(name= "Tom & Jerry"); str(html(\[tag: p, class: "cast", part: \["Hi ", \[tag: b, part: name\]\]\]))   \> "\<p class=\\"cast\\"\>Hi `b`Tom &amp; Jerry\</b\>\</p\>"   ? use(html); use(url); str(html(\[tag: a, href: url("/").query("page", 2).query("size", 10), part: "next"\]))   \> "\<a href=\\"/?page=2&amp;size=10\\"\>next\</a\>" Not here yet: what may stand within what (no p within a p), and html read from outside.

<a id="html.html"></a>
### `html.html(html h)` (html)

an html as it is; an element, a list of them, or any other value, as the parts of a page, checked and kept

```
? use(html); str(html(["1 < 2 ", [tag: i, part: "x"]]))
> "1 &lt; 2 <i>x</i>"
? use(html); my(L= [2, 3.5]); str(html([tag: ul, part: [[tag: li, part: x] |x <- L]]))
> "<ul><li>2</li><li>3.5</li></ul>"
```

<a id="html.str"></a>
### `html.str(html x)` (html)

the view of html, its rendering, each value written at its place, from the inside out

```
? use(html); str(html([tag: b, id: "x\"y", part: "a<b"]))
> "<b id=\"x&quot;y\">a&lt;b</b>"
```

Calls: [`html.in_text`](#html.in_text)

<a id="if"></a>
### `if(c, a, b)` (control)

a when the bool c is True, else b, only the arm taken evaluated; if(c1, a1, c2, a2, …, else) for more; c.if(a, b) the same

<a id="ifnull"></a>
### `ifnull(x, y)` (states)

x, or y where x is null, y evaluated only then; ifnull(x, y, z, …) is the first that is not null: ifnull(max(L), 0); x.\_ifnull(y) the same

<a id="int"></a>
### `int(x)` (types)

an alias of sint (spec §7a): int(x) is sint(x)

<a id="int.max"></a>
### `int.max(@v[1...])` (lists)

the greatest of v (or of the one list v) cast to int, max(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="int.min"></a>
### `int.min(@v[1...])` (lists)

the least of v (or of the one list v) cast to int, min(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="int.prod"></a>
### `int.prod(L, @f[...1])` (lists)

the product of the list L cast to int, prod(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="int.sort"></a>
### `int.sort(L, @f[...1])` (lists)

the list L cast to int, sorted as sort sorts, sort(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="int.sum"></a>
### `int.sum(L, @f[...1])` (lists)

the sum of the list L cast to int, sum(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="int16"></a>
### `int16` (types)

an alias of the aspect int16le (spec §7a.1)

<a id="int16be"></a>
### `int16be` (types)

the aspect of bytes as 16-bit two's complement whole numbers, big-endian

<a id="int16le"></a>
### `int16le` (types)

the aspect of bytes as 16-bit two's complement whole numbers, little-endian

<a id="int24"></a>
### `int24` (types)

an alias of the aspect int24le (spec §7a.1)

<a id="int24be"></a>
### `int24be` (types)

the aspect of bytes as 24-bit two's complement whole numbers, big-endian

<a id="int24le"></a>
### `int24le` (types)

the aspect of bytes as 24-bit two's complement whole numbers, little-endian

<a id="int32"></a>
### `int32` (types)

an alias of the aspect int32le (spec §7a.1)

<a id="int32be"></a>
### `int32be` (types)

the aspect of bytes as 32-bit two's complement whole numbers, big-endian

<a id="int32le"></a>
### `int32le` (types)

the aspect of bytes as 32-bit two's complement whole numbers, little-endian

<a id="int64"></a>
### `int64` (types)

an alias of the aspect int64le (spec §7a.1)

<a id="int64be"></a>
### `int64be` (types)

the aspect of bytes as 64-bit two's complement whole numbers, big-endian

<a id="int64le"></a>
### `int64le` (types)

the aspect of bytes as 64-bit two's complement whole numbers, little-endian

<a id="int8"></a>
### `int8` (types)

the aspect of bytes as signed bytes, -128 to 127

<a id="intersect"></a>
### `intersect(s, t)` (lists)

the elements in both the list s and t, each once, in the order of s; of a set a set

```
? [3, 1, 2, 1]._intersect([1, 2, 7])
> [1,2]
```

<a id="is_assigned"></a>
### `is_assigned(x)` (states)

whether the name x has been assigned, unset otherwise

<a id="is_defined"></a>
### `is_defined(x)` (states)

whether x has a value, a bool: False for a slot none was given yet, my.mut(nat n), and past the end of an input; null is a value, x === null asks for it; an error is passed on (is\_defined(1/0) is the error)

<a id="is_missing"></a>
### `is_missing(p)` (states)

whether the optional parameter p was left out of the call

<a id="is_null"></a>
### `is_null(x)` (states)

whether x is null, a bool, as x === null says it; an error where the type of x is known and has no null in it: select(L, is\_null) the nulls of a list

<a id="key"></a>
### `key(x)` (types)

the key of an element of a record, or of a record of one part, e.k for short; as a type any value that can be a key, one that tells its equals; \[key\](r) is the keys of a record

```
? my(r= [a: 1, 5: 2]); [key](r)
> ["a",5]
? key([city: "Oslo"])
> "city"
```

Calls: [`__CORE__.item_part`](#__CORE__.item_part)

<a id="key.value"></a>
### `key.value` (types)

the type of an element of a record, its key and its value together, e.k and e.v: for(e \<- \[key.value\](r), say(e.k, e.v)), f(key.value e)= …

<a id="lcm"></a>
### `lcm(num x, num y)` (numbers)

the least common multiple of whole numbers, in two cases: lcm(num x, num y) of two, lcm(\[num\] L) of a list's elements; never negative, 0 with a 0 (gp's lcm)

```
? lcm(4, 6)
> 12
? lcm([2, 3, 4])
> 12
```

<a id="leave"></a>
### `leave(v)` (control)

ends the nearest loop (leave.for, leave.while, … a loop of that kind), its value v

<a id="leave.for"></a>
### `leave.for(n, v)` (control)

leave counting for loops only: leave.for() ends the nearest for, leave.for(, v) with the value v; no for around it is a compile error

<a id="leave.loop"></a>
### `leave.loop(n, v)` (control)

leave counting loops only, past every { … } block: leave.loop() the nearest loop, leave.loop(2, v) two, with the value v

<a id="leave.until"></a>
### `leave.until(n, v)` (control)

leave counting until loops only: leave.until() ends the nearest until, leave.until(, v) with the value v; no until around it is a compile error

<a id="leave.while"></a>
### `leave.while(n, v)` (control)

leave counting while loops only: leave.while() ends the nearest while, leave.while(, v) with the value v; no while around it is a compile error

<a id="len"></a>
### `len(v)` (lists)

the length of v, as \#v: the elements of a list, the characters (grapheme clusters) of a str, the bytes of a \[byte\]; inside v\[ … \] a bare \# is that of v, v\[\# - 1\] its last element

<a id="lift"></a>
### `lift(m)` (numbers)

the residue of the Mod m, in \[0, n); a whole number as it is; of a list each element (gp's lift)

```
? lift(Mod(-1, 7))
> 6
```

<a id="log"></a>
### `log(num x)` (numbers)

the natural logarithm of x, exact: log(1) is 0, log(8) stays log(8)

<a id="logger"></a>
### `logger` (program)

a line of a log on standard error, by its level: logger.trace(…), logger.debug(…), logger.info(…), logger.warn(…), logger.error(…), logger.fatal(…): the time, the level, the place, the text on one line; its value the last argument, f(logger.debug(x)); a line below the level (info) is not written and what is only for it not worked out; logger.\[name: "shop.order", level: debug, to: h\] a logger of its own, with a name shown in each line, a level, and the handle or the list of handles it writes to; -p.logger.level=debug from outside, for those that set none; error(…) stops the run, logger.error(…) only writes

<a id="logint"></a>
### `logint(num x, num b)` (numbers)

the greatest whole e with b\^e \<= x, x above 0, b a whole number from 2, exact (gp's logint)

```
? logint(1000, 10)
> 3
? logint(999, 10)
> 2
```

<a id="lower"></a>
### `lower(str s)` (data)

the str s in lower case, as str.\[case: lower\](s); of a \[byte\] the letters A to Z only; a word of bare\_003, so a program may define its own

```
? lower("MÜNCHEN")
> "münchen"
```

<a id="mark"></a>
### `mark(v)` (program)

a fire-and-forget line with v to the marks' write-handle (-p.mark.fd=N), allowed in pure code; its value v; mark.\[once: True\]("key", @v): the first call at this place writes its mark, the later ones nothing: it flags the unexpected without stopping; its value is 0 the first time, and only compared with 0; mark.\[once: True, if: c\]("key", @v) the same when the bool c is True; once it has written, c is not evaluated

<a id="match"></a>
### `re.match match(s, r)` (text)

where the template r, a regex or a t{…}, matches first in the str or \[byte\] s: a re.match, of the same shape on a hit and on a miss

\| in a condition it is True where it matched, so if(match(s, r), …) asks no more; m.pos and m.len are where, in characters on a str, in bytes on a \[byte\], null on a miss \| it is the list of its captures, the groups ( ) of a regex or the fields of a t{…}, in the order of their (: m\[0\] the first, also m.\_1, and m\[name:\].v the one named so; a group that took no part is null; no \\0, as s is there: s\[m.pos .. \# - 1\]\[\<m.len\] is what matched \| a capture has pos, len and text, and where a str is asked for it is its text; one that repeats is its last round, and all of them where a \[str\] is asked for \| m.reached is how far it came, its end, on a miss the furthest place where a beginning of one ended; m.group the groups (?:…), a list for each with its rounds, \[pos, len\], and m.group.\[all: True\]() of every group  ? if(match("ab", re"a$"), "yes", "no")  \> "no"  ? my(\[year, month\]= match("on 2024-12", re"(\\d+)-(\\d+)")); \[month.text, year.text\]  \> \["12","2024"\]  ? my(m= match("port=80", re"\^(?`name`\\w+)=(?[`value`](#value)\\d+)$")); \[m\[name:\].v.text, m\[value:\].v.pos, m.len\]  \> \["port",5,7\]  ? match("on 2024-12", t{y:&digit+ "-" m:&digit+})\[y:\].v.text  \> "2024"  ? match("2024-1x", re"\^(\\d+)-(\\d+)$").reached  \> 6  ? my(\[str\] dir= match("/usr/local/bin", re"\^(?:/(\[\^/\]+))\*$").\_1); dir  \> \["usr","local","bin"\]

<a id="max"></a>
### `max(@v[1...])` (numbers)

the greatest of the arguments, or of the elements of a single list, all of one kind

```
? max(3, 7, 5)
> 7
```

Calls: [`__CORE__.extreme`](#__CORE__.extreme), [`if`](#if), [`ifnull`](#ifnull), [`is_defined`](#is_defined)

<a id="min"></a>
### `min(@v[1...])` (numbers)

the least of the arguments, or of the elements of a single list, all of one kind

```
? min([3, 7, 5])
> 3
```

Calls: [`__CORE__.extreme`](#__CORE__.extreme), [`if`](#if), [`ifnull`](#ifnull), [`is_defined`](#is_defined)

<a id="mut"></a>
### `mut` (control)

a word of a declaration: my.mut(i= 0) or my(.mut i= 0), a name that may be assigned again

<a id="my"></a>
### `my(x= e, …)` (control)

declares names for the rest of the block: my(x= 1), my(f(x)= x + 1), my.mut(i= 0) a name that changes; the words mut and alias

<a id="named"></a>
### `named(p)` (lists)

the named elements of the list p only: named(\[1, b: 2\]) is \[b:2\]

<a id="nat"></a>
### `nat(x)` (types)

an alias of uint (spec §7a): nat(x) is uint(x)

<a id="nat.max"></a>
### `nat.max(@v[1...])` (lists)

the greatest of v (or of the one list v) cast to nat, max(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="nat.min"></a>
### `nat.min(@v[1...])` (lists)

the least of v (or of the one list v) cast to nat, min(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="nat.prod"></a>
### `nat.prod(L, @f[...1])` (lists)

the product of the list L cast to nat, prod(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="nat.sort"></a>
### `nat.sort(L, @f[...1])` (lists)

the list L cast to nat, sorted as sort sorts, sort(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="nat.sum"></a>
### `nat.sum(L, @f[...1])` (lists)

the sum of the list L cast to nat, sum(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="near"></a>
### `near(num x, num y, num e)` (numbers)

whether the numbers x and y differ by at most e

<a id="next"></a>
### `next()` (control)

ends the round of the nearest loop and starts its next (next.for, next.while, … a loop of that kind)

<a id="next.for"></a>
### `next.for(n)` (control)

next counting for loops only: next.for() starts the next round of the nearest for; no for around it is a compile error

<a id="next.until"></a>
### `next.until(n)` (control)

next counting until loops only: next.until() starts the next round of the nearest until; no until around it is a compile error

<a id="next.while"></a>
### `next.while(n)` (control)

next counting while loops only: next.while() starts the next round of the nearest while; no while around it is a compile error

<a id="not"></a>
### `not(a)` (control)

the negation of the bool a, as !a

<a id="null"></a>
### `null` (states)

the one value of the type null: there is nothing here, on purpose; a list, a record and a name of any type hold it, computing with it gives null, and x === null asks

<a id="num"></a>
### `num(x)` (types)

the number the str x writes, of the kind it writes, num("1/3") a rational, num("7") a whole number; of a number x itself, checked; num.NAME the name space of the numbers of any kind

<a id="oo"></a>
### `oo` (numbers)

the state inf, the size of what has no end: \#\[1 .. oo\] is oo; a bound of a range

<a id="op-6f-70-3c-3c"></a>
### `op<< a` (operators)

op on each element of the list a, a prefix op (-\<\< \[1,2\] is \[-1,-2\]); s op\<\< a, op of s and each element: 2 \*\<\< \[1,2\] is \[2,4\]; recursive on nested lists

<a id="open"></a>
### `open(str path)` (io)

a handle on the file at path, for reading; open.\[mode: k\](path) another kind, a file\_mode by its name: write, append, read\_write or new, open.\[mode: k, permission: n\](path) with n the permission bits of a file it makes, \\o{600}, cut by the umask (0660 by default); h.\_close() closes it; open(fd: n) a handle on the descriptor n the program was started with (3 and up), its mode the descriptor's; open(tcp: \[host: h, port: n\]) a connection, open(listen: \[port: n\]) a listening socket on 127.0.0.1 (host: for another address) whose reads are connections, each a handle

<a id="opt"></a>
### `opt(args, spec, @operands[...1])` (program)

the options in args by spec, a record of options by their long names, each \[short: "n", type: uint(), default: 10\], or its default alone, \[n: 10\] (a one-letter name its own short option, the type from the value: uint, sint, str, False a bool); short: and default: may be left out, type: is a type by its name, str (when left out), uint, sint or bool, or a native type, s8 to u128 (a value outside its range is a wrong argument); one without default: is required, a bool one takes no value and is False when not given. The value: spec's names with their values, and the names of the operands with theirs. Written -n V, -nV, --name V, --name=V, a bool one -v or --name, bool ones bundled, -lw for -l -w; "--" ends the options, and so does the first operand ("-" is one). operands: a record too, each operand by its name: its type, \[file: str\], for one that must be there; its default, \[out: "-"\], for one that may be left out; a list of its type, \[file: \[str\]\], for any number, last; none when left out. A wrong argument (an unknown option, one given twice, one without its value, a value not of its type, a valued one in a bundle, a required one missing, an operand too many or too few): on standard error the program's name and what is wrong, then the usage line (opt.usage), and the program ends with status 2

```
? opt(["-n", "5", "x"], [n: 10], [word: str])
> [n:5,word:"x"]
? opt(["-n", "5"], [n: [short: "n", type: uint], count: 7])
> [n:5,count:7]
? opt(["-lw", "a", "b"], [l: False, w: False], [file: [str]])
> [l:True,w:True,file:["a","b"]]
? opt(["4"], [], [size: uint, seed: 1])
> [size:4,seed:1]
```

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.opt_prog`](#__CORE__.opt_prog), [`__CORE__.opt_spec`](#__CORE__.opt_spec), [`__CORE__.opt_usage_line`](#__CORE__.opt_usage_line), [`__CORE__.opt_value`](#__CORE__.opt_value), [`__CORE__.opt_word`](#__CORE__.opt_word), [`__CORE__.str_upper`](#__CORE__.str_upper), [`and`](#and), [`error`](#error), [`for`](#for), [`grapheme`](#grapheme), [`if`](#if), [`or`](#or), [`split`](#split), [`while`](#while)

<a id="opt.usage"></a>
### `opt.usage(spec, @operands[...1])` (program)

the usage line opt writes for spec and operands, for a program's own checks of its arguments, which then write it on standard error and end with status 2

```
? opt.usage([n: 10, v: False], [file: [str]])
> "usage: -e [-n uint] [-v] [FILE...]"
```

<a id="or"></a>
### `or(a, b)` (control)

True when either bool is, b evaluated only when a is False; int.\_or(a, b, …) is the first of the numbers that is not 0, else 0, for an order by more than one thing: int.\_or(cmp(b.v, a.v), cmp(a.k, b.k))

<a id="pack"></a>
### `pack(v, t)` (data)

the bytes the template t writes of the value v (Perl's pack, as a tree): pack(\[\[65, 66\]\], t{C\*}); it takes what unpack(b, t) gave back, texts as they were read; a template that reads text only writes a str as one: pack(\["é"\], t{a}), its counts and padding in characters: pack(\["é"\], t{a\[3\]}) is b"\\x{c3}\\x{a9}\\x{00}\\x{00}"

<a id="pipe"></a>
### `pipe()` (tasks)

a fresh anonymous pipe at a child-process's start, its starter's end the handle's: my(c= cmd.\_run(out: pipe())); c.out.\_read()

<a id="print"></a>
### `print(@v)` (io)

print(…), standard output's print; with the options of say, print.\[sep: x\](…)

x = 3

```
? print("x = ", 3)
x = 3
```

Calls: [`__CORE__.h_output`](#__CORE__.h_output)

<a id="printf"></a>
### `printf(fmt, @v)` (io)

the text of fmt filled in by v to standard output, no newline, as Perl's printf

<a id="process"></a>
### `process` (program)

process.\[start:\] the time the process started, seconds since 1970-01-01 UTC, a real

<a id="prod"></a>
### `prod(L, @f[...1])` (numbers)

the product of the elements of L, or of f\[0\] of each; 1 for none

```
? prod([1, 2, 3, 4])
> 24
? prod([])
> 1
```

Calls: [`__CORE__.total`](#__CORE__.total)

<a id="random"></a>
### `random(L, seed= oo, num grid= oo)` (numbers)

one element of the list L, each as likely: random(\[1 .. 6\]) a throw of a die, random(\["red", "blue"\]) a colour. For more than one, or for draws that can be repeated, take a source and draw from it: L.\_random(seed: 1), whose .\_shift() is the next draw and .\_shift(n) the next n

```
? random(["red", "red"])
> "red"
```

Calls: [`__CORE__.random`](#__CORE__.random)

<a id="rat"></a>
### `rat(x)` (types)

an alias of srat (spec §7a): rat(x) is srat(x)

<a id="rat.max"></a>
### `rat.max(@v[1...])` (lists)

the greatest of v (or of the one list v) cast to rat, max(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="rat.min"></a>
### `rat.min(@v[1...])` (lists)

the least of v (or of the one list v) cast to rat, min(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="rat.prod"></a>
### `rat.prod(L, @f[...1])` (lists)

the product of the list L cast to rat, prod(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="rat.sort"></a>
### `rat.sort(L, @f[...1])` (lists)

the list L cast to rat, sorted as sort sorts, sort(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="rat.sum"></a>
### `rat.sum(L, @f[...1])` (lists)

the sum of the list L cast to rat, sum(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="re.capture"></a>
### `re.capture` (types)

one capture of a match: m.\_1.pos and m.\_1.len its place and length in the text, m.\_1.text what it took; a

slot that asks for a str takes that text by itself, and two captures compare by it

```
? my(m= match("host=rome", re"(\w+)=(\w+)")); [m._2.pos, m._2.len, m._2.text]
> [5,4,"rome"]
```

<a id="re.match"></a>
### `re.match` (types)

what match(s, r) gives, of one shape on a hit and on a miss: True where r matched, m.pos and m.len its

place and length in s, m.reached how far it came, m\[0\] or m.\_1 the first capture, m\[name:\].v one by its name, m.group the rounds of each (?:…)

```
? my(m= match("host=rome", re"(\w+)=(\w+)")); [m.pos, m.len, str(m[0]), str(m._2)]
> [0,9,"host","rome"]
```

<a id="read"></a>
### `read()` (io)

the rest of standard input, stdin.\_read()

<a id="real"></a>
### `real(x)` (types)

the number x, checked to have a real value

<a id="record"></a>
### `record(x)` (types)

a list whose every element has a key, as a type: my(record r= …); record(x) is x as one, an empty list the empty record \[:\]

```
? my(L= []); record(L)
> [:]
? record([a: 1])
> [a:1]
```

<a id="reference"></a>
### `reference` (reference)

what split, splitw and subst mean, written in rud1

The words run in the runtime itself, as they stand in many a loop. Here each is a few lines of rud1 on a more general word, so what it does at an edge, an empty match or a separator at the end, can be read and tried. scripts/check\_reference.rud compares them with the runtime's own, on a str and on a \[byte\]. splitw rests on split, split and subst on walk, and walk on the match of the language, which finds one. They are slow: for reading, not for use.

```
? use(reference); reference.splitw(" to be  or ")
> ["to","be","or"]
? use(reference); reference.split("a1b22c", re"(\d+)")
> ["a","1","b","22","c"]
? use(reference); reference.split([1, 0, 2, 0], [0])
> [[1], [2], [,]]
```

<a id="reference.split"></a>
### `reference.split(s, by)` (reference)

the parts of s between the places where by stands. By a template, a regex or a t{…}: between its matches, the

groups of each match between the parts, no part before an empty match at the start nor behind one at the end; a group that took no part is null. A text is the template that reads it, t{\[by\]}. By a list: between the first places, one behind the other, where s holds its elements  ? use(reference); reference.split("aaa", "aa")  \> \["","a"\]

Calls: [`for`](#for), [`if`](#if), [`reference.cut`](#reference.cut), [`reference.walk`](#reference.walk), [`while`](#while)

<a id="reference.splitw"></a>
### `reference.splitw(s)` (reference)

split at white space, without the empty parts

```
? use(reference); reference.splitw("one\ttwo\r\n")
> ["one","two"]
```

Calls: [`reference.split`](#reference.split)

<a id="reference.subst"></a>
### `reference.subst(s, r, f)` (reference)

s with f(m) in the place of each match m of the template r

```
? use(reference); reference.subst("a1b22", re"(\d+)", (m) -> "<" ~ m._1.text ~ ">")
> "a<1>b<22>"
```

Calls: [`for`](#for), [`reference.cut`](#reference.cut), [`reference.walk`](#reference.walk)

<a id="reference.walk"></a>
### `reference.walk(s, r)` (reference)

each match of the template r in s, a regex or a t{…}, by its place, its length and its captures: from place i

on, the first one that match finds behind at least i units; an empty one right behind the last match is none. By a regex for an s of at most 1000 units, as many as a regex counts  ? use(reference); \[\[m.pos, m.len\] \|m \<- reference.walk("caaba", re"a\*")\]  \> \[\[0,0\], \[1,2\], \[4,1\]\]  ? use(reference); \[m.\_1.text \|m \<- reference.walk("ab, cd", re"(\\w+)")\]  \> \["ab","cd"\]

Calls: [`if`](#if), [`match`](#match), [`or`](#or), [`regex`](#regex), [`str`](#str), [`template`](#template), [`while`](#while)

<a id="regex"></a>
### `regex(s)` (text)

the str s as a regular expression, compiled at run time, an invalid one an error; re"…" is one compiled when compiled. RE2's syntax and semantics: no backreferences, no lookaround, linear time, leftmost-first; on a str by grapheme clusters (. is one cluster, a class takes one), on a \[byte\] by bytes. A regex is a template written otherwise, as both say how a text reads: what takes a t{…} takes it too

White space outside a set \[…\] is layout and \# begins a comment to the end of its line, always, as with Perl's x: a pattern is read more often than written, so it may be laid out over lines and explained. A space that is meant is \\ , a space or a tab \[\[:blank:\]\], any white space \\s, a \# is \\\#; between \\Q and \\E each character is itself re"…" uses a pattern bound outside it by its name, a regex or a template, (?&name), (?&module.name): as a whole, its \| and its flags its own, its groups not counted, so that no pattern is glued from texts

```
? my(pet= re"cat|dog"); my([bool] whole= [match("catalog", re"^(?&pet)$"), match("dog", re"^(?&pet)$")]); whole
> [False,True]
? regex("[0..9]+")
> re"[0..9]+"
? unpack("12-34", regex("(\\d+)-(\\d+)"))
> [1:"12",2:"34"]
? my([name, age]= match("Ada: 36", re"(\w+) : [[:blank:]]+ (\d+)  # a name, a number")); [age.text, name.text]
> ["36","Ada"]
? regex("\\Q" ~ "a #1" ~ "\\E")
> re"\Qa #1\E"
```

<a id="repeat"></a>
### `repeat(s, num n)` (lists)

s repeated n times, a str, a list or a \[byte\], as s \~\* n

<a id="return"></a>
### `return(v)` (control)

ends the function that runs, its value v

<a id="reverse"></a>
### `reverse(L)` (lists)

the items of the list L from the last to the first, each with its name, or the characters of the str L

```
? [reverse([1, 2, 3]), reverse("abc"), reverse([a: 1, b: 2])]
> [[3,2,1],"cba", [b:2,a:1]]
```

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.never_ends`](#__CORE__.never_ends), [`error`](#error), [`grapheme`](#grapheme), [`if`](#if)

<a id="rfc3986"></a>
### `rfc3986` (rfc3986)

patterns for templates, RFC 3986, URI Generic Syntax, January 2005 (Appendix A.  Collected ABNF for URI)

Made by tools/abnf.rud from the grammar in the standard's own text, not by hand: what is wrong is mended there, and it is made again: rud1 -w=1 tools/abnf.rud rfc3986.txt URI-reference absolute-URI path reserved \> rfc3986.rud ALPHA, DIGIT, HEXDIG are RFC 5234's (B.1).

<a id="round"></a>
### `round(num x, num step= 1)` (numbers)

to the nearest whole number, a half to the even one; with a step, to the nearest multiple of it

```
? round(5/2)
> 2
? round(7/2)
> 4
? round(1234, 100)
> 1200
```

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="round.half.away"></a>
### `round.half.away(num x, num step= 1)` (numbers)

x rounded to the nearest whole number (or multiple of step), a half away from 0

<a id="round.half.down"></a>
### `round.half.down(num x, num step= 1)` (numbers)

x rounded to the nearest whole number (or multiple of step), a half down, towards -oo

<a id="round.half.even"></a>
### `round.half.even(num x, num step= 1)` (numbers)

x rounded to the nearest whole number (or multiple of step), a half to the even one

<a id="round.half.odd"></a>
### `round.half.odd(num x, num step= 1)` (numbers)

x rounded to the nearest whole number (or multiple of step), a half to the odd one

<a id="round.half.random"></a>
### `round.half.random(num x, num step= 1)` (numbers)

x rounded to the nearest whole number (or multiple of step), a tie up or down as the process's random stream says, the stream keyed by the system's entropy; other values as round; impure: a lazy context refuses it, a task claimed pure too \[async.impure\]

<a id="round.half.up"></a>
### `round.half.up(num x, num step= 1)` (numbers)

x rounded to the nearest whole number (or multiple of step), a half up, towards oo

<a id="round.half.zero"></a>
### `round.half.zero(num x, num step= 1)` (numbers)

x rounded to the nearest whole number (or multiple of step), a half towards 0

<a id="s128"></a>
### `s128(x)` (types)

the native type of whole numbers from -2\^127 to 2\^127 - 1: s128(x) x checked into it

<a id="s16"></a>
### `s16(x)` (types)

the native type of whole numbers from -2\^15 to 2\^15 - 1: s16(x) x checked into it

<a id="s16be"></a>
### `s16be` (types)

an alias of the aspect int16be (spec §7a.1)

<a id="s16le"></a>
### `s16le` (types)

an alias of the aspect int16le (spec §7a.1)

<a id="s24"></a>
### `s24(x)` (types)

the native type of whole numbers from -2\^23 to 2\^23 - 1 (MySQL's MEDIUMINT): s24(x) x checked into it

<a id="s24be"></a>
### `s24be` (types)

an alias of the aspect int24be (spec §7a.1)

<a id="s24le"></a>
### `s24le` (types)

an alias of the aspect int24le (spec §7a.1)

<a id="s32"></a>
### `s32(x)` (types)

the native type of whole numbers from -2\^31 to 2\^31 - 1: s32(x) x checked into it

<a id="s32be"></a>
### `s32be` (types)

an alias of the aspect int32be (spec §7a.1)

<a id="s32le"></a>
### `s32le` (types)

an alias of the aspect int32le (spec §7a.1)

<a id="s64"></a>
### `s64(x)` (types)

the native type of whole numbers from -2\^63 to 2\^63 - 1: s64(x) x checked into it

<a id="s64be"></a>
### `s64be` (types)

an alias of the aspect int64be (spec §7a.1)

<a id="s64le"></a>
### `s64le` (types)

an alias of the aspect int64le (spec §7a.1)

<a id="s8"></a>
### `s8(x)` (types)

the native type of whole numbers from -2\^7 to 2\^7 - 1: s8(x) x checked into it

<a id="say"></a>
### `say(@v)` (io)

say(…), standard output's say; sep: stands between the items of the one list given, or between several values, around: about them, quoted: False writes a text without its quotes: a line of a table, a list in signs of its own

x = 3 \<1; "b"\> \[ab \| 12\]

```
? say("x = ", 3)
x = 3
? say.[sep: "; ", around: ["<", ">"]]([1, "b"])
<1; "b">
? say.[sep: " | ", quoted: False](["ab", 12])
[ab | 12]
```

Calls: [`__CORE__.h_output`](#__CORE__.h_output)

<a id="sayf"></a>
### `sayf(fmt, @v)` (io)

the text of fmt filled in by v and a newline to standard output, as Perl's printf with \\n: sayf("%d items", n); sayf(@L) takes the format out of L too, its first element

<a id="scan"></a>
### `scan(L, f, @a[...1])` (lists)

the values a [`fold`](#fold) passes through, one per element of L

```
? scan([1, 2, 3], (a, b) -> a + b)
> [1,3,6]
? my(d= [b: 2, a: 1]); scan(d, (s, e) -> s + e.v, 0)
> [b:2,a:3]
```

Calls: [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.pure`](#__CORE__.pure), [`__CORE__.walked`](#__CORE__.walked), [`and`](#and), [`for`](#for), [`if`](#if)

<a id="select"></a>
### `select(L, f)` (lists)

the elements of L for which f holds, lazily, as \[x \|x \<- L, f(x)\]; apply(select(L, f), g) as \[g(x) \|x \<- L, f(x)\] (gp's select)

```
? my(L= [1, 2, 3, 4]); select(L, (x) -> 0 == x % 2)
> [2,4]
? my(L= [1, 2, 3, 4]); [x |x <- L, 0 == x % 2]
> [2,4]
? my(L= [1, 2, 3, 4]); apply(select(L, (x) -> 0 == x % 2), (x) -> x^2)
> [4,16]
? my(L= [1, 2, 3, 4]); [x^2 |x <- L, 0 == x % 2]
> [4,16]
? my(d= [a: 1, b: 2]); select(d, (e) -> 1 < e.v)
> [b:2]
? my(d= [a: 1, b: 2]); [e |e <- d, 1 < e.v]
> [b:2]
```

Calls: [`__CORE__.packed`](#__CORE__.packed), [`__CORE__.walked`](#__CORE__.walked), [`and`](#and), [`if`](#if), [`is_defined`](#is_defined), [`use`](#use)

<a id="set"></a>
### `set(L)` (lists)

L sorted by [`cmp`](#cmp), each element once, the widest kind of === ones; its elements comparable; a dictionary by key, then value, the keys kept, so the order its keys came in does not count

```
? set([2, 1, 2])
> set([1,2])
? set([b: 1, a: 2])
> set([a:2,b:1])
```

Calls: [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.seq`](#__CORE__.seq)

<a id="shift"></a>
### `shift(num x, num n)` (bit)

x times 2\^n, as in gp; of a whole x a negative n cuts towards 0

```
? shift(5, 2)
> 20
? shift(-5, -1)
> -2
```

<a id="signal"></a>
### `signal()` (tasks)

the name of the signal that cancelled the run ("TERM", "INT", "HUP"), null before; read in a defer

<a id="sint"></a>
### `sint(x)` (types)

x as a whole number with a sign, sint("-12") -12 (the str read), of bytes the signed bytes; sint() the type; int its alias

<a id="sint.max"></a>
### `sint.max(@v[1...])` (lists)

the greatest of v (or of the one list v) cast to sint, max(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="sint.min"></a>
### `sint.min(@v[1...])` (lists)

the least of v (or of the one list v) cast to sint, min(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="sint.prod"></a>
### `sint.prod(L, @f[...1])` (lists)

the product of the list L cast to sint, prod(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="sint.sort"></a>
### `sint.sort(L, @f[...1])` (lists)

the list L cast to sint, sorted as sort sorts, sort(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="sint.sum"></a>
### `sint.sum(L, @f[...1])` (lists)

the sum of the list L cast to sint, sum(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="sleb128"></a>
### `sleb128` (types)

the aspect of bytes as the signed LEB128, two's complement, the low group first

<a id="sort"></a>
### `sort(L, @f[...1])` (lists)

L in order; without a comparison any values in one line: null, bool, numbers, str, \[byte\], lists, records, functions, handles, each kind by its values; with f by f\[0\], which decides alone; stable: equal elements (1 and 1.0) keep their order; a dictionary by key, then value, the keys kept; f gets its elements, .k and .v; the value is a list of its own, L stays as it is; as a statement, sort(L); or L.\_sort();, the my.mut name L gets it. Options stand before the list: sort.\[by: -\_1.v\](L) by what each element gives, computed once, (\>) before a key downward, of any type: sort.\[by: \[(\>)\#\_1, \_1\]\](L) the longest first, then by the alphabet, sort.\[size: n\](L) the first n at most, which costs less than sorting all and of a stream keeps only those in memory, sort.\[size: n, tie: True\](L) also those equal to the last one, so that nothing is left out by chance (tie.column: k, equal in the first k things of by:, -k: in all but the last k); also L.\_sort.\[by: …\]()

```
? sort([3, 1, 2])
> [1,2,3]
? my(L= [3, "a", True, 2.5]); sort(L)
> [True,2.5,3,"a"]
? sort([b: 1, a: 2])
> [a:2,b:1]
? my(d= [a: 2, b: 1]); sort(d, (x, y) -> x.v <=> y.v)
> [b:1,a:2]
? my.mut(L= [3, 1, 2]); my(first= L._sort()[0]); sort(L); [first, L]
> [1, [1,2,3]]
? sort.[by: [(>)#_1, _1]](["b", "aa", "c"])
> ["aa","b","c"]
? my(d= [a: 1, b: 3, c: 3, d: 2]); [sort.[by: -_1.v, size: 1](d), sort.[by: -_1.v, size: 1, tie: True](d)]
> [[b:3], [b:3,c:3]]
```

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.h_all`](#__CORE__.h_all), [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.packed`](#__CORE__.packed), [`__CORE__.pure`](#__CORE__.pure), [`__CORE__.seq`](#__CORE__.seq), [`__CORE__.sort_le`](#__CORE__.sort_le), [`__CORE__.sorted_cmp`](#__CORE__.sorted_cmp), [`and`](#and), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="split"></a>
### `split(…)` (text)

an alias (spec §7a), by the number of arguments: with 1 argument grapheme, with 2 arguments str.split, with 3 arguments str.split

<a id="splitw"></a>
### `splitw(str s)` (data)

the words of the str s, what stands between its white space, none empty, one by one as they are asked for; a word of bare\_003, so a program may define its own

```
? splitw(" to be  or not ")
> ["to","be","or","not"]
```

<a id="sql"></a>
### `sql` (sql)

a statement of SQL, each value beside its text at a ?, never in it: type the values, much higher quality code

A module: use(sql) gives the type sql, a statement: a text known when compiled with a ? for each value, and the values beside it, which the database's driver binds; and the types of the names, sql.table and sql.column, each written in "…" with every " doubled when the statement is rendered (a 0 byte, or no name at all, refused). sql(text) is a statement without values, sql(text, \[values\]) one with a value for each ?, and sql(\[parts\]) one made of parts, each a text, a name or another sql (its values come along, in their places). A text that is only known when run is refused when compiled: no value from outside gets into a statement, so nothing needs escaping and nothing can be forgotten. Every ? of a text is a place. The number of places against the number of values is checked when compiled where both are known, else when the statement is made. str(q) is its text, q\[value:\].v its values, a list.   ? use(sql); my(who= "O'Brien"); my(q= sql("SELECT id, name FROM person WHERE name = ?", \[who\])); \[str(q), q\[value:\].v\]   \> \["SELECT id, name FROM person WHERE name = ?", \["O'Brien"\]\]   ? use(sql); my(t= "person"); str(sql(\["SELECT id FROM ", sql.table(t), sql(" WHERE year\_birth \< ?", \[1970\])\]))   \> "SELECT id FROM \\"person\\" WHERE year\_birth \< ?" To come: a statement is a tree of parts (the table, the columns, the conditions, the order), and its text is made only when rendered, by a module per database (its own quoting of names, LIMIT and the like).

<a id="sql.join"></a>
### `sql.join(sql word, [any] parts)` (sql)

one statement of the parts, each a name (sql.table, sql.column) or a sql, word between them; the values of each stay beside it, in their order; L.\_join(", ") of such a list is it

```
? use(sql); my(q= [sql("id = ?", [x]) |x <- [7, 9]]._join(" OR ")); [str(q), q[value:].v]
> ["id = ? OR id = ?", [7,9]]
? use(sql); str(sql.join(sql(", "), [sql.column("id"), sql.column("name")]))
> "\"id\", \"name\""
```

Calls: [`error`](#error), [`for`](#for), [`if`](#if), [`sql.made`](#sql.made), [`sql.part`](#sql.part)

<a id="sql.sql"></a>
### `sql.sql(x, [any] beside)` (sql)

a statement: a text known when compiled with a ? for each value, the values beside it; or one made of parts, each a text, a name (sql.table, sql.column) or a sql

```
? use(sql); str(sql("SELECT 1"))
> "SELECT 1"
? use(sql); my(q= sql(["SELECT name FROM ", sql.table("my \"t\""), sql(" WHERE id = ?", [7])])); [str(q), q[value:].v]
> ["SELECT name FROM \"my \"\"t\"\"\" WHERE id = ?", [7]]
```

Calls: [`sql.form`](#sql.form)

<a id="sql.str"></a>
### `sql.str(sql x)` (sql)

the views of the module's types: a statement its text, each name in "…" (its values go beside it, q\[value:\].v); a name in "…", each " doubled; a script for the mysql program

sql.script(\[statement: \[s, …\]\]): for the mysql program, statements within a statement: DELIMITER d, each statement then d, DELIMITER ; at the end; d the first of $$, $$1, $$2 … that no statement holds (as a MIME boundary); a statement with values is none of it (the program sends no values)

```
? use(sql); str(sql.column("year_birth"))
> "\"year_birth\""
? use(sql); my(event= sql(["CREATE TRIGGER person_added AFTER INSERT ON ", sql.table("person"), " FOR EACH ROW BEGIN INSERT INTO person_log (person, name) VALUES (NEW.id, NEW.name); END"])); split(str(sql.script([statement: [event]])), "\n")
> ["DELIMITER $$","CREATE TRIGGER person_added AFTER INSERT ON \"person\" FOR EACH ROW BEGIN INSERT INTO person_log (person, name) VALUES (NEW.id, NEW.name); END $$","DELIMITER ;",""]
```

<a id="sqrt"></a>
### `sqrt(num x)` (numbers)

the square root of x, exact: sqrt(4) is 2, sqrt(2) stays sqrt(2), its digits on demand

<a id="sqrtint"></a>
### `sqrtint(num x)` (numbers)

the greatest whole number whose square is not above x, x not below 0 (gp's sqrtint)

```
? sqrtint(99)
> 9
? sqrtint(10^20)
> 10^10
```

<a id="sqrtnint"></a>
### `sqrtnint(num x, num k)` (numbers)

the whole k-th root of x, the greatest whole number whose k-th power is not above x, x not below 0, k from 1 (gp's sqrtnint)

```
? sqrtnint(1000, 3)
> 10
? sqrtnint(2^100 - 1, 10)
> 1023
```

<a id="srat"></a>
### `srat(x)` (types)

x as a rational with a sign, exact, srat("-1/2") -0.5 (the str read); srat() the type

<a id="srat.max"></a>
### `srat.max(@v[1...])` (lists)

the greatest of v (or of the one list v) cast to srat, max(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="srat.min"></a>
### `srat.min(@v[1...])` (lists)

the least of v (or of the one list v) cast to srat, min(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="srat.prod"></a>
### `srat.prod(L, @f[...1])` (lists)

the product of the list L cast to srat, prod(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="srat.sort"></a>
### `srat.sort(L, @f[...1])` (lists)

the list L cast to srat, sorted as sort sorts, sort(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="srat.sum"></a>
### `srat.sum(L, @f[...1])` (lists)

the sum of the list L cast to srat, sum(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="stderr"></a>
### `stderr` (io)

the handle of standard error: stderr.\_say(…)

<a id="stdin"></a>
### `stdin` (io)

the handle of standard input: str(stdin) its next item, a line with its "\\n", also where a str is wanted, my(str s= stdin), "\<" \~ stdin; \[str\](stdin) all of them, for(line \<- stdin, …) one a round; stdin.\_read() the rest

<a id="stdout"></a>
### `stdout` (io)

the handle of standard output: stdout.\_say(…), stdout.\_flush()

<a id="str"></a>
### `str(x)` (types)

the text of x, as say writes it: str(12) is "12"; str() the type; the name space of the text functions, str.NAME(s)

<a id="str._print"></a>
### `str._print(@v)` (io)

the memory handle's print: the texts of v joined, what print writes (spec §7a.1)

<a id="str._say"></a>
### `str._say(@v)` (io)

the memory handle's say: the texts of v joined and a newline, what say writes

<a id="str.chomp"></a>
### `str.chomp(str s)` (text)

s without the line end it ends in, if any: an LF, or a CR LF, which is one grapheme cluster (never a grapheme cut in two); nothing else taken off

```
? [str.chomp("one\n"), str.chomp("two"), str.chomp("three\r\n"), str.chomp("\n\n")]
> ["one","two","three","\u{0a}"]
```

<a id="str.contains"></a>
### `str.contains(str s, str t)` (text)

whether s holds t, as str.index finds it

```
? [str.contains("banana", "nan"), str.contains("banana", "nab")]
> [True,False]
```

<a id="str.fc"></a>
### `str.fc` (text)

after use(\_perlish): an alias of str.\[case: fold\] (spec §7a)

<a id="str.index"></a>
### `str.index(str s, str t)` (text)

the position of the first t in s, counted in characters as str.substr counts them, a match being whole characters each == its own (canonically equivalent); null when s has none

```
? [str.index("banana", "na"), str.index("banana", ""), str.index("banana", "x")]
> [2,0,null]
```

<a id="str.is_cased"></a>
### `str.is_cased(str s)` (text)

whether case mapping changes s: it is not both its own lower and its own upper case

<a id="str.is_casefolded"></a>
### `str.is_casefolded(str s)` (text)

whether s is its own case fold

<a id="str.is_lowercase"></a>
### `str.is_lowercase(str s)` (text)

whether s is its own lower case, str.\[case: lower\](s)

<a id="str.is_titlecase"></a>
### `str.is_titlecase(s)` (text)

whether s is its own title case

<a id="str.is_uppercase"></a>
### `str.is_uppercase(str s)` (text)

whether s is its own upper case, str.\[case: upper\](s)

<a id="str.join"></a>
### `str.join(sep, L)` (text)

the str of the list L, each element through str(x), sep between each two: str.join("-", \["a", 1\]) is "a-1"; "-".\_join(L) and L.\_join("-") the same; without a separator the straight cat of texts, of \[byte\]s or of lists: \["ab", "c"\].\_join() is "abc", \[\[1, 2\], \[3\]\].\_join() is \[1, 2, 3\], and of an empty list an error, for what it would give is not told

<a id="str.lc"></a>
### `str.lc` (text)

after use(\_perlish): an alias of str.\[case: lower\] (spec §7a)

<a id="str.lcfirst"></a>
### `str.lcfirst` (text)

after use(\_perlish): an alias of str.\[case.first: lower\] (spec §7a)

<a id="str.lower"></a>
### `str.lower(str s)` (text)

s in lower case, str.\[case: lower\](s); of a \[byte\] the letters A to Z only

```
? [lower("ÀB Σ"), lower(b"AB\x{c0}")]
> ["àb σ",b"ab\x{c0}"]
```

<a id="str.split"></a>
### `str.split(s, x)` (text)

the pieces of the str s as a list, bare split(s, x), s.\_split(x): x a separator, split("a,b", ",") is \["a","b"\]; a template, re"…" or t{…}, the pieces between its matches, each match's groups or fields between them, split("a1b", t{&digit+}) is \["a","b"\]; a whole number, the pieces of that many characters, all whole, split("abcde", 2, rest: True) the last one shorter; split(s) its characters. Lazy: a piece is cut when it is asked for, so split(s, x)\[0\] of a large text costs one piece; written out in rud1 it is reference.split of use(reference)

<a id="str.splitw"></a>
### `str.splitw(str s)` (text)

the parts of s between White\_Space characters (a line end one of them), none empty; a common helper beside str.split(s), the characters, and str.split(s, sep)

```
? [str.splitw("  one\ttwo  three "), str.splitw("1 2\n")]
> [["one","two","three"], ["1","2"]]
```

<a id="str.substr"></a>
### `str.substr(s, num i, num @n[...1])` (text)

Perl's rules: i \< 0 from the end; n clamped

<a id="str.uc"></a>
### `str.uc` (text)

after use(\_perlish): an alias of str.\[case: upper\] (spec §7a)

<a id="str.ucfirst"></a>
### `str.ucfirst` (text)

after use(\_perlish): an alias of str.\[case.first: title\] (spec §7a)

<a id="str.upper"></a>
### `str.upper(str s)` (text)

s in upper case, str.\[case: upper\](s); of a \[byte\] the letters a to z only

```
? [upper("àb ß"), upper(b"ab\x{e0}")]
> ["ÀB SS",b"AB\x{e0}"]
```

<a id="subst"></a>
### `subst(s, r, t= oo, count= oo)` (text)

s with each match of the template r, a regex or a t{…} (the first count of them) replaced by the rewrite t, in which \\0 is the whole match, \\1 to \\9 the groups of a regex and \\\\ a backslash (RE2's); t is of s's kind, str or \[byte\]; or t a function, called with each match, a re.match as match gives it (m\[0\] its first capture, m\[y:\].v the one named y), its value, of s's kind, put in as it is (as Python's re.sub with a function). With a record in the place of r, s with each key changed into its value, the longest key that stands there first, each place of s looked at once, so what is put in is not changed again: the "&" of "&lt;" stays as it is. A str is read by characters, a \[byte\] by bytes

```
? subst("ann@ bob@", re"(\w+)@", q"[\1]")
> "[ann] [bob]"
? subst("Ada Lovelace", re"(?P<first>\w+)\ (?P<last>\w+)", (m) -> m[last:].v.text ~ ", " ~ m[first:].v.text)
> "Lovelace, Ada"
? "a < b & c"._subst(["&": "&amp;", "<": "&lt;"])
> "a &lt; b &amp; c"
```

Calls: [`__CORE__.call`](#__CORE__.call), [`error`](#error), [`if`](#if)

<a id="sum"></a>
### `sum(L, @f[...1])` (numbers)

the sum of the elements of L, or of f\[0\] of each; 0 for none

```
? sum([1, 2, 3])
> 6
? sum([1, 2, 3], (x) -> x^2)
> 14
? my(d= [b: 2, a: 1]); sum(d, (e) -> e.v^2)
> 5
? sum([])
> 0
```

Calls: [`__CORE__.total`](#__CORE__.total)

<a id="swap"></a>
### `swap(v, r1, r2)` (lists)

v with the blocks at the ranges r1 and r2 traded (spec §5)

```
? my(v= [1, 2, 3, 4, 5]); swap(v, [0..1], [3..4])
> [4,5,3,1,2]
```

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.part`](#__CORE__.part), [`__CORE__.range_ends`](#__CORE__.range_ends), [`__CORE__.slices`](#__CORE__.slices), [`__CORE__.slices_why`](#__CORE__.slices_why), [`error`](#error), [`if`](#if)

<a id="sys"></a>
### `sys` (program)

what the system gives, read only: sys.arg the program's arguments, sys.program its path, sys.exit.max the largest exit value, sys.signal.kill the number of a signal, sys.fd.max the highest descriptor number, sys.now() the clock; the core's .\_sys, so a program may have a sys of its own

<a id="sys.now"></a>
### `sys.now()` (program)

the seconds since 1970-01-01 UTC, exact, a rat with every digit the clock gave, so a difference below 0 is one too: my(t= sys.now()); …; sayf("%.1d s", sys.now() - t); an error where the clock is coarser than a microsecond

<a id="task"></a>
### `task(r)` (tasks)

starts a task by the record r: \[do: f\] the code of a task of this process, \[clone: …\] a child-process going on with this program; t.\_await() waits for it; a program starts by cmd.\_run(…)

<a id="template"></a>
### `template(s)` (data)

the template of parts written in the str s, as the literal t{…} writes it: template("C\*") is t{C\*}

<a id="timer"></a>
### `timer(num s)` (tasks)

a task that waits: timer(s).\_await() ends True after s seconds, any number 0 or more (timer(0.25)), the corner asleep meanwhile; timer(step: n) after n rounds of the tasks, pure; awaited as any task

<a id="today"></a>
### `today()` (program)

today's date in UTC, a str, 2026-12-12

<a id="tr"></a>
### `tr(s, from, to)` (text)

s with each character that stands in from changed into the one at the same place in to; the others stay. Both are a text, or a list of characters, so a range is written as the language has it: \["a" .. "z"\]. The two are of one length. Of a \[byte\] s the bytes

```
? "banana"._tr("abn", "ABN")
> "BANANA"
? tr("Hello", ["a" .. "z", "A" .. "Z"], ["n" .. "z", "a" .. "m", "N" .. "Z", "A" .. "M"])
> "Uryyb"
```

Calls: [`error`](#error), [`for`](#for), [`grapheme`](#grapheme), [`if`](#if), [`or`](#or), [`str`](#str)

<a id="transpose"></a>
### `transpose(M)` (lists)

M\\ by name (gp mattranspose)

```
? my(M= [[1, 2], [3, 4]]); transpose(M)
> [[1,3], [2,4]]
```

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.transposed`](#__CORE__.transposed)

<a id="truncate"></a>
### `truncate(num x, num step= 1)` (numbers)

x without its fraction, towards 0; with a step, the multiple of it towards 0

```
? truncate(-7/2)
> -3
? truncate(-654, 100)
> -600
```

Calls: [`__CORE__.stepped`](#__CORE__.stepped), [`ceil`](#ceil), [`floor`](#floor), [`if`](#if), [`is_missing`](#is_missing)

<a id="type"></a>
### `type T= …` (types)

declares a type: type id= new uint one of its own, type point= new \[x: int, y: int\] a record, type name= int \| str either of two; type name= alias str another name for the same type, its values strs as before; type port= u16 \[http: 80, https: 443\] an enum, names for values, a value left out the next one: my(port p= http) takes a name where a port is asked for, port.http is it anywhere, \[port\] a list of them, p \<- port() walks all; a text is no name of an enum, a program that reads names writes the caster

```
? type port= u16 [http: 80, https: 443]; .port. { str= [p |p <- port(), str(p) == _1][0] }; my(s= "http"); [port(s), uint(port(s))]
> [http,80]
```

<a id="u1"></a>
### `u1(x)` (types)

the native type of the whole numbers 0 and 1: u1(b) is a bool's one cast to a number, 0 or 1; u1(True) + 1 is overflow

<a id="u128"></a>
### `u128(x)` (types)

the native type of whole numbers from 0 to 2\^128 - 1: u128(x) x checked into it

<a id="u16"></a>
### `u16(x)` (types)

the native type of whole numbers from 0 to 2\^16 - 1: u16(x) x checked into it

<a id="u16be"></a>
### `u16be` (types)

an alias of the aspect uint16be (spec §7a.1)

<a id="u16le"></a>
### `u16le` (types)

an alias of the aspect uint16le (spec §7a.1)

<a id="u24"></a>
### `u24(x)` (types)

the native type of whole numbers from 0 to 2\^24 - 1 (MySQL's MEDIUMINT UNSIGNED): u24(x) x checked into it, shown in hex, six digits

<a id="u24be"></a>
### `u24be` (types)

an alias of the aspect uint24be (spec §7a.1)

<a id="u24le"></a>
### `u24le` (types)

an alias of the aspect uint24le (spec §7a.1)

<a id="u32"></a>
### `u32(x)` (types)

the native type of whole numbers from 0 to 2\^32 - 1: u32(x) x checked into it

<a id="u32be"></a>
### `u32be` (types)

an alias of the aspect uint32be (spec §7a.1)

<a id="u32le"></a>
### `u32le` (types)

an alias of the aspect uint32le (spec §7a.1)

<a id="u64"></a>
### `u64(x)` (types)

the native type of whole numbers from 0 to 2\^64 - 1: u64(x) x checked into it

<a id="u64be"></a>
### `u64be` (types)

an alias of the aspect uint64be (spec §7a.1)

<a id="u64le"></a>
### `u64le` (types)

an alias of the aspect uint64le (spec §7a.1)

<a id="u8"></a>
### `u8(x)` (types)

the native type of whole numbers from 0 to 255: u8(300) is an error

<a id="uint"></a>
### `uint(x)` (types)

x as a whole number from 0: uint(-1) an error, uint("12") 12 (the str read); uint() the type; nat its alias

<a id="uint.max"></a>
### `uint.max(@v[1...])` (lists)

the greatest of v (or of the one list v) cast to uint, max(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="uint.min"></a>
### `uint.min(@v[1...])` (lists)

the least of v (or of the one list v) cast to uint, min(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="uint.prod"></a>
### `uint.prod(L, @f[...1])` (lists)

the product of the list L cast to uint, prod(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="uint.sort"></a>
### `uint.sort(L, @f[...1])` (lists)

the list L cast to uint, sorted as sort sorts, sort(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="uint.sum"></a>
### `uint.sum(L, @f[...1])` (lists)

the sum of the list L cast to uint, sum(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="uint1"></a>
### `uint1` (types)

the aspect of bytes as bits, the low bit of a byte first

<a id="uint16"></a>
### `uint16` (types)

an alias of the aspect uint16le (spec §7a.1)

<a id="uint16be"></a>
### `uint16be` (types)

the aspect of bytes as 16-bit unsigned whole numbers, big-endian: uint16be(b) the numbers of the bytes b

<a id="uint16le"></a>
### `uint16le` (types)

the aspect of bytes as 16-bit unsigned whole numbers, little-endian: uint16le(b) the numbers of the bytes b

<a id="uint2"></a>
### `uint2` (types)

the aspect of bytes as 2-bit fields, the low bits of a byte first

<a id="uint24"></a>
### `uint24` (types)

an alias of the aspect uint24le (spec §7a.1)

<a id="uint24be"></a>
### `uint24be` (types)

the aspect of bytes as 24-bit unsigned whole numbers, big-endian: uint24be(b) the numbers of the bytes b

<a id="uint24le"></a>
### `uint24le` (types)

the aspect of bytes as 24-bit unsigned whole numbers, little-endian: uint24le(b) the numbers of the bytes b

<a id="uint32"></a>
### `uint32` (types)

an alias of the aspect uint32le (spec §7a.1)

<a id="uint32be"></a>
### `uint32be` (types)

the aspect of bytes as 32-bit unsigned whole numbers, big-endian: uint32be(b) the numbers of the bytes b

<a id="uint32le"></a>
### `uint32le` (types)

the aspect of bytes as 32-bit unsigned whole numbers, little-endian: uint32le(b) the numbers of the bytes b

<a id="uint4"></a>
### `uint4` (types)

the aspect of bytes as 4-bit fields, the low bits of a byte first

<a id="uint64"></a>
### `uint64` (types)

an alias of the aspect uint64le (spec §7a.1)

<a id="uint64be"></a>
### `uint64be` (types)

the aspect of bytes as 64-bit unsigned whole numbers, big-endian: uint64be(b) the numbers of the bytes b

<a id="uint64le"></a>
### `uint64le` (types)

the aspect of bytes as 64-bit unsigned whole numbers, little-endian: uint64le(b) the numbers of the bytes b

<a id="uint8"></a>
### `uint8` (types)

the aspect of bytes as bytes' values 0 to 255: uint8(b"ab")

<a id="uleb128"></a>
### `uleb128` (types)

the aspect of bytes as DWARF's and WebAssembly's unsigned LEB128, the low group first

<a id="unicode"></a>
### `unicode(x)` (text)

the record of the code point x (its name:, …); of a str, the code point named so

<a id="unicode.version"></a>
### `unicode.version()` (text)

the version of Unicode the text functions follow, \[major, minor, update\]

<a id="union"></a>
### `union(s, t)` (lists)

the elements in the list s or in t, each once, those of s first, in their order; of a set a set. An element is one with another where they are == (1 and 1.0; two records with the same parts), a null with a null. Of a record the items, each with its name: \[a: 1\].\_union(\[b: 2\]) is \[a: 1, b: 2\]

```
? [1, 2]._union([3, 2, 5])
> [1,2,3,5]
? ["b", "a", "b"]._union([])
> ["b","a"]
```

<a id="unpack"></a>
### `unpack(b, t)` (data)

the value the template t reads from the bytes b, all it read kept: unpack(b"A", t{C}) is \[65\]; from a str by its grapheme clusters, its text fields str: unpack("e\\u{301}x", t{a1 a\*}) is \["é", "x"\]; a template bound to a name is a pattern in another, &name (&module.name): with my(ip= t{%\[0..9\]+ "." %\[0..9\]+}), unpack("10.2", t{at:&ip}) is \[at: "10.2"\], a pattern of texts gives the text it read, and so does a regex: with my(pet= re"cat\|dog"), unpack("dog:", t{at:&pet ":"}) is \[at: "dog", ":"\]; a repeat that took too much gives back by itself, and of the ways that fit the first comes out, more rounds before fewer: unpack("banal", t{%\[a..z\]\* "a" x\*}) is \["ban", "a", b"l"\]; a ? behind a repeat asks for fewer rounds first: unpack("`a``b`", t{"\<" n:a\*? "\>" r:a\*}) is \["\<", n: "a", "\>", r: "`b`"\]; a regex reads as well, all of the text, its groups by number and by name: unpack("12-34", re"(\\d+)-(\\d+)") is \[1: "12", 2: "34"\]; unpack.\[stats: True\](t, b) is the list of that value and what each item did (its tries, misses, bytes read, characters given back)

<a id="unset"></a>
### `unset()` (states)

the state unset, of a name not assigned yet: is\_assigned tells it

<a id="upper"></a>
### `upper(str s)` (data)

the str s in upper case, as str.\[case: upper\](s); of a \[byte\] the letters a to z only; a word of bare\_003, so a program may define its own

```
? upper("straße")
> "STRASSE"
```

<a id="urat"></a>
### `urat(x)` (types)

x as a rational from 0, exact, urat("0.5") 1/2 (the str read); urat() the type

<a id="urat.max"></a>
### `urat.max(@v[1...])` (lists)

the greatest of v (or of the one list v) cast to urat, max(urat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="urat.min"></a>
### `urat.min(@v[1...])` (lists)

the least of v (or of the one list v) cast to urat, min(urat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

<a id="urat.prod"></a>
### `urat.prod(L, @f[...1])` (lists)

the product of the list L cast to urat, prod(urat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="urat.sort"></a>
### `urat.sort(L, @f[...1])` (lists)

the list L cast to urat, sorted as sort sorts, sort(urat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="urat.sum"></a>
### `urat.sum(L, @f[...1])` (lists)

the sum of the list L cast to urat, sum(urat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

<a id="url"></a>
### `url` (url)

URLs by types, each part its raw text, percent-encoded when rendered (RFC 3986): type the values, much higher quality code

A module: use(url) gives the type url, a scheme, an authority, a path, a query and a fragment, each part raw, the query, param:, a record, in which a name may stand more than once. url(s) reads the str s as the program writes an address, its parts not encoded (url("/a b") is the segment "a b"); an url stays as it is. Its steps: u.query(k, v) adds a name and a value to the query (a number by its text), u.fragment(f) sets the fragment. Raw inside, encoded when rendered: say, str(x), %s and write give the URL, its parts' bytes (UTF-8) outside the set RFC 3986 allows there as %XX. Allowed as they are: in a segment the unreserved (A-Z a-z 0-9 - . \_ \~), the sub-delims (! $ & ' ( ) \* + , ; =), : and @; in the query and the fragment the unreserved and ! $ ' ( ) \* , ; : @ / ?, so & = + \# and a space are encoded. The scheme is read as a browser reads it (WHATWG URL): tabs and line breaks anywhere are dropped, the controls and spaces around are trimmed, and its letters are lowercased, so "JavaScript:", " javascript:" and "java\\tscript:" all have the scheme "javascript". A path without a scheme whose first segment holds a : renders that : as %3A, so it is never read as a scheme. An url inside HTML renders inside-out: html's address place writes the text the url gave.   ? use(url); str(url("/search").query("q", "café & tea").query("page", 2))   \> "/search?q=caf%C3%A9%20%26%20tea&page=2"   ? use(url); url("Java\\tScript:alert(1)")\[scheme:\].v   \> "javascript"

<a id="url.fragment"></a>
### `url.fragment(url u, f)` (url)

the url u with the fragment f (a str or a number), the one it had replaced

```
? use(url); str(url("/doc").fragment("part 2"))
> "/doc#part%202"
```

Calls: [`url.text`](#url.text)

<a id="url.query"></a>
### `url.query(url u, k, v)` (url)

the url u with the name k and the value v at the end of its query, each a str or a number (by its text)

```
? use(url); str(url("/files/my report.pdf").query("v", 2))
> "/files/my%20report.pdf?v=2"
```

Calls: [`url.text`](#url.text)

<a id="url.str"></a>
### `url.str(url x)` (url)

the url's view: each part encoded for its place, inside-out

```
? use(url); str(url("a:b/c"))
> "a:b/c"
? use(url); str(url("/x:y").query("a&b", "1=1"))
> "/x:y?a%26b=1%3D1"
```

Calls: [`url.encoded`](#url.encoded)

<a id="url.url"></a>
### `url.url(url u)` (url)

an url as it is; a str read as the program writes an address, its parts raw

```
? use(url); my(u= url("https://example.org/a b?x=1#top")); my([scheme:, authority:, path:, param:, anchor:]= u); [scheme, authority, path, param, anchor]
> ["https","example.org", ["","a b"], [x:"1"], ["top"]]
? use(url); url("/search?tag=red&page=2&tag=blue")[param:].v[tag:].v
> ["red","blue"]
```

<a id="use"></a>
### `use(MODULE)` (program)

loads the library's module MODULE (csv, format, ccy, \_perlish, …) for the rest of the block; its names as MODULE.NAME

<a id="utf16"></a>
### `utf16` (types)

an alias of the aspect utf16le (spec §7a.1)

<a id="utf16be"></a>
### `utf16be` (types)

the lax sibling of UTF\_16BE

<a id="utf16le"></a>
### `utf16le` (types)

the lax sibling of UTF\_16LE

<a id="utf32"></a>
### `utf32` (types)

an alias of the aspect uint32le (spec §7a.1)

<a id="utf8"></a>
### `utf8` (types)

the lax sibling of UTF\_8: what is no scalar value as policy.utf.nonscalar says

<a id="valuation"></a>
### `valuation(num x, num p)` (numbers)

the p-adic valuation of x, the exponent of p in it, p a whole number from 2 (the 2-adic valuation(x, 2) the common case), negative for a rational's denominator, oo of 0 (gp's valuation)

```
? valuation(48, 2)
> 4
? valuation(5/72, 3)
> -2
```

<a id="value"></a>
### `value(x)` (types)

the value of an element of a record, or of a record of one part, e.v for short; of a record of more parts the list of their values; as a type any value; \[value\](r) is the values of a record

```
? my(r= [a: 1, 5: 2]); [value](r)
> [1,2]
? value([city: "Oslo"])
> "Oslo"
```

Calls: [`__CORE__.item_part`](#__CORE__.item_part)

<a id="varint"></a>
### `varint` (types)

the aspect of bytes as unsigned varints, the low group first (as uleb128)

<a id="violation"></a>
### `violation(name, @v)` (program)

ends the run at once, status 70: nothing of the run is written, no guard or defer sees it; the report names name and the place

<a id="warn"></a>
### `warn(@v)` (program)

writes a line on standard error, whatever the level of a logger: 2026-11-11T10:20:00Z warn prog.rud:12:3: disk at 90%; its value the last argument

<a id="while"></a>
### `while(c, e)` (control)

e again and again as long as the bool c is True, tested before each round; while(h, e) reads the handle h until its end

<a id="write"></a>
### `write(@v)` (io)

the texts of v to standard output, no newline after them, stdout.\_write(…)

<a id="xor"></a>
### `xor(a, b)` (control)

True when exactly one of the bools a and b is True

<a id="zigzag"></a>
### `zigzag` (types)

the aspect of bytes as protobuf's zigzag varints

<a id="op-7e"></a>
### `a ~ b` (operators)

the concatenation of a and b: two str, two lists or two \[byte\]

<a id="op-7e-2a"></a>
### `s ~* n` (operators)

s repeated n times, a str, a list or a \[byte\]: "ab" \~\* 3 is "ababab", as repeat(s, n)

<a id="op-7e-2a-3d"></a>
### `x~*= e` (operators)

x= x \~\* e: x a mut name or a place, evaluated once

<a id="op-7e-3d"></a>
### `x~= e` (operators)

x= x \~ e: x a mut name or a place, evaluated once

## Internal

The core's functions (`__CORE__`), the REPL's and the modules' internal ones, which a program does not call.

<a id="__CORE__"></a>
### `__CORE__` (__CORE__)

the language's core: the functions the compiler builds the language on, each the core of a user form a program writes (str.chomp(s) of \_\_CORE\_\_.str\_chomp, M \>\>\[j\] of \_\_CORE\_\_.hyper\_index); ?NAME of one names its user form

<a id="__CORE__.apply_n"></a>
### `__CORE__.apply_n(L, f)` (__CORE__)

apply(L, f) with an f that reads \_n

Calls: [`__CORE__.walked`](#__CORE__.walked)

<a id="__CORE__.as_logger"></a>
### `__CORE__.as_logger(x)` (__CORE__)

x of x.\[…\].info(…), where it is a logger

Calls: [`__CORE__.is_logger`](#__CORE__.is_logger), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.as_part"></a>
### `__CORE__.as_part(v, x)` (__CORE__)

x as a part of v: of an aspect, an aspect of its type (spec §7a.1)

Calls: [`if`](#if)

<a id="__CORE__.as_record"></a>
### `__CORE__.as_record(x)` (__CORE__)

x when a list, else \[\] (a hook's value that is no record changes nothing)

Calls: [`if`](#if)

<a id="__CORE__.asked_match"></a>
### `__CORE__.asked_match(s, r)` (__CORE__)

match(s, r) where no more than a bool is asked: the search stops at the first match it meets

<a id="__CORE__.at_eod"></a>
### `__CORE__.at_eod(r)` (__CORE__)

whether r is the end of the input

Calls: [`guard`](#guard), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.bit"></a>
### `__CORE__.bit(op, n)` (__CORE__)

2\^n, n a bit number

Calls: [`and`](#and), [`error`](#error), [`if`](#if)

<a id="__CORE__.bit_sign"></a>
### `__CORE__.bit_sign(x, n)` (__CORE__)

where bit n of the whole number x lies above every bit that is not its sign, \[x \< 0\], that bit (two's complement: 1 for a negative x); else \[\]; no 2\^n is made, so a bit number past 2\^64 has its answer

Calls: [`__CORE__.not_number`](#__CORE__.not_number), [`abs`](#abs), [`if`](#if), [`or`](#or)

<a id="__CORE__.buffer_modes"></a>
### `__CORE__.buffer_modes()` (__CORE__)

how what is written is held, by the host's number of it: none, line up to a line end, block until buffer.size bytes

<a id="__CORE__.call"></a>
### `__CORE__.call(name, L)` (__CORE__)

a call as a message shows it: str.substr("abc", 5, 1)

<a id="__CORE__.capture_texts"></a>
### `__CORE__.capture_texts(c)` (__CORE__)

the texts of a capture's rounds, of one that stands in no repeat the one it has

Calls: [`if`](#if)

<a id="__CORE__.child_after"></a>
### `__CORE__.child_after(h, id, k, o)` (__CORE__)

a hooked child's hooks after its kth try, o its outcome \[ok, status or message, auto, moment, max\]: a retry made due (after\_result's retry: too), else its end

Calls: [`__CORE__.task_after`](#__CORE__.task_after), [`if`](#if)

<a id="__CORE__.child_await"></a>
### `__CORE__.child_await(hs, id)` (__CORE__)

t.\_await() of a child-process, cmd.\_run(…), or a clone: task: waits for its end, which is met here and does not enter the queue; its dressed ending when one came: the value, or the state with its origin in the child; else its exit value, any value, or the error of an end by a signal or of a start that failed

Calls: [`__CORE__.child_wait`](#__CORE__.child_wait), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.child_event"></a>
### `__CORE__.child_event(h, id, e)` (__CORE__)

an event of a hooked child given to its hooks: a run due started, before\_stop observed, a run's end to after\_result or after\_fail

Calls: [`__CORE__.child_after`](#__CORE__.child_after), [`__CORE__.child_try`](#__CORE__.child_try), [`__CORE__.task_hook`](#__CORE__.task_hook), [`if`](#if)

<a id="__CORE__.child_handle"></a>
### `__CORE__.child_handle(aw, hs, r)` (__CORE__)

the handle of a child-process, cmd.\_run(…), or a clone: task, one handle for a child-process, a clone and a do: task: run() starts it once and gives the handle (with await: True its exit value), await() its exit value when it has ended (an error when a signal ended it or it could not be started), signal(n) sends the system's signal, tid() its starter's .\_tid with the pid of its run, alive() whether it runs. Its ends given by name (in:, out:, err:), the starter's end of each pipe() is the part of that name; given by place beyond descriptor 2 (fd: \[...\]), they are the part fd:, by number, null where no pipe was made, as a task's

Calls: [`__CORE__.child_await`](#__CORE__.child_await), [`__CORE__.child_try`](#__CORE__.child_try), [`__CORE__.child_wait`](#__CORE__.child_wait), [`__CORE__.handle`](#__CORE__.handle), [`__CORE__.task_fd`](#__CORE__.task_fd), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.child_task"></a>
### `__CORE__.child_task(aw, h, code, r, rec)` (__CORE__)

a child-process, cmd.\_run(…), or a clone: task defined: aw whether its run awaits, h its hooks (False for none), code the clone's code (False for a program), r what the host gives: its number r\[0\], the starter's ends of its pipes by descriptor (r\[2\] on, 0 for none), rec the clone's task-record (.\_task in the clone: its parts each a function of no parameter; False for a program); the handle

Calls: [`__CORE__.child_handle`](#__CORE__.child_handle), [`__CORE__.hooks_check`](#__CORE__.hooks_check), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.child_try"></a>
### `__CORE__.child_try(h, id)` (__CORE__)

a hooked child's next try: its hooks before it, then its start; a refused or failed start its after\_fail, a retry made due after the pause, else its end; a hook's error its end

Calls: [`__CORE__.child_after`](#__CORE__.child_after), [`__CORE__.clone_run`](#__CORE__.clone_run), [`__CORE__.task_before`](#__CORE__.task_before), [`if`](#if)

<a id="__CORE__.child_wait"></a>
### `__CORE__.child_wait(h, id, t)` (__CORE__)

a hooked child's wait or poll: each event the host gives worked through by its hooks, then the wait again, until a status, nothing yet, or an error

Calls: [`__CORE__.child_event`](#__CORE__.child_event), [`__CORE__.has_name`](#__CORE__.has_name), [`for`](#for), [`if`](#if), [`is_defined`](#is_defined), [`while`](#while)

<a id="__CORE__.children_end"></a>
### `__CORE__.children_end()` (__CORE__)

the program's end: each child not detached and not over gets a last poll, its hooks given what it saw; one still running (or a run due) is not managed: its before\_stop (observed), then SIGTERM, a warning naming it; with -p.child.unmanaged=strict the program fails

Calls: [`__CORE__.child_wait`](#__CORE__.child_wait), [`__CORE__.task_hook`](#__CORE__.task_hook), [`error`](#error), [`for`](#for), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.children_harvest"></a>
### `__CORE__.children_harvest()` (__CORE__)

before a look at the queue of reports: each started child-process (cmd.\_run(…)) or clone: task of the task that runs gets a poll, its hooks given what it saw; one that ended enters the queue, \[tid:, at:, state:, value:\]

Calls: [`__CORE__.child_wait`](#__CORE__.child_wait), [`for`](#for)

<a id="__CORE__.children_stop"></a>
### `__CORE__.children_stop(L)` (__CORE__)

children past their timeout while their starter reads or writes, L: \[number, hooks, event\] each: the before\_stop of each, then its end, as an await gives them

Calls: [`__CORE__.child_event`](#__CORE__.child_event), [`for`](#for)

<a id="__CORE__.clone_run"></a>
### `__CORE__.clone_run(f, t)` (__CORE__)

the code of a clone, t its task-record (.\_task from here on): what its code gives is its ending, dressed for its starter: the value whole, or the state with its origin; the exit value the uint itself, 1 or 0 for a bool, 0 for another value, 1 for a state, which is told on the clone's standard error too; a value that cannot travel (a function) is told, and the clone ends with 255; its own children are stopped as at the program's end (children\_end), whose failure (-p.child.unmanaged=strict) is the clone's when its code did not fail

Calls: [`__CORE__.children_end`](#__CORE__.children_end), [`and`](#and), [`if`](#if)

<a id="__CORE__.cut_at"></a>
### `__CORE__.cut_at(x, p)` (__CORE__)

the parts of the text x as \_\_CORE\_\_.h\_split asks for them

Calls: [`__CORE__.str_splitw`](#__CORE__.str_splitw), [`grapheme`](#grapheme), [`if`](#if), [`is_defined`](#is_defined), [`split`](#split)

<a id="__CORE__.debug"></a>
### `__CORE__.debug(id, v)` (__CORE__)

a DEBUG line

<a id="__CORE__.decimals"></a>
### `__CORE__.decimals(ty, x, v, d)` (__CORE__)

v, of a type with the presentation %.dd: any value, the places are writing only; of %s (d -1) the same, any exact value; of a list each element

Calls: [`if`](#if)

<a id="__CORE__.default_of"></a>
### `__CORE__.default_of(x)` (__CORE__)

x.\_default read as a value: a handle's x.\_default(), the part of another record as it is

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.dup2"></a>
### `__CORE__.dup2(h1, h2)` (__CORE__)

.\_dup2(h1, h2): both flushed, a copy of h2's target kept, then h2 reads or writes where h1 does (dup2(2)); the copy comes back as a handle, so .\_dup2(old, h2) undoes it; what it makes is closed on exec, the standard descriptors stay a child's; an error for a closed handle, another's (handle.not\_owner), a value with no descriptor: my(old= .\_dup2(stdout, stderr)); …; .\_dup2(old, stderr);

Calls: [`__CORE__.handle`](#__CORE__.handle), [`__CORE__.has_name`](#__CORE__.has_name), [`and`](#and), [`error`](#error), [`if`](#if)

<a id="__CORE__.elements"></a>
### `__CORE__.elements(v)` (__CORE__)

the arguments, or the elements of a single list or str argument

Calls: [`__CORE__.kind`](#__CORE__.kind), [`__CORE__.seq`](#__CORE__.seq), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or)

<a id="__CORE__.extreme"></a>
### `__CORE__.extreme(name, g, v)` (__CORE__)

max and min: g over the elements, all of one kind (one compared with another)

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.elements`](#__CORE__.elements), [`__CORE__.fold`](#__CORE__.fold), [`__CORE__.kind`](#__CORE__.kind), [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.others`](#__CORE__.others), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or)

<a id="__CORE__.far_down"></a>
### `__CORE__.far_down(L, i, s)` (__CORE__)

the first limit i of L\[i? .. b; -=s\]: i, or where L ends before it the last position the steps of the range come to

Calls: [`__CORE__.has_at`](#__CORE__.has_at), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.far_first"></a>
### `__CORE__.far_first(i)` (__CORE__)

the last limit i of L\[a .. i?; -=s\], a range that goes down: i, or 0 where i is before the first position

Calls: [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.far_last"></a>
### `__CORE__.far_last(L, i)` (__CORE__)

the last limit i of L\[a .. i?\], a range that goes up: i, or the last position where L ends before it

Calls: [`__CORE__.has_at`](#__CORE__.has_at), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.far_up"></a>
### `__CORE__.far_up(i, s)` (__CORE__)

the first limit i of L\[i? .. b; +=s\]: i, or where it is before the first position the first one the steps of the range come to

Calls: [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.fits"></a>
### `__CORE__.fits(ty, x, v, c)` (__CORE__)

c = \[t, L\]: of a \[byte\] its aspect (spec §7a.1); else v, a value the template t of one element packs, checked by L; of a list each element

Calls: [`__CORE__.nonull`](#__CORE__.nonull), [`__CORE__.slot`](#__CORE__.slot), [`error`](#error), [`guard`](#guard), [`if`](#if), [`or`](#or), [`pack`](#pack)

<a id="__CORE__.fmt_parts"></a>
### `__CORE__.fmt_parts(L, what)` (__CORE__)

the format, the first element of L, and the values after it, for a format spread out of a list: sayf(@L)

Calls: [`and`](#and), [`error`](#error), [`if`](#if)

<a id="__CORE__.fold"></a>
### `__CORE__.fold(f, v)` (__CORE__)

f over the values of v, the startup module's own f known to be pure

Calls: [`for`](#for), [`if`](#if)

<a id="__CORE__.fold_n"></a>
### `__CORE__.fold_n(L, f, @a[...1])` (__CORE__)

fold(L, f, @a) with an f that reads \_n: the start a is no item of L

Calls: [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.pure_n`](#__CORE__.pure_n), [`__CORE__.walked`](#__CORE__.walked), [`for`](#for), [`if`](#if), [`nat`](#nat)

<a id="__CORE__.h_all"></a>
### `__CORE__.h_all(h, chomped= False, f= False)` (__CORE__)

the items of the handle h to its end as a list, \[str\](h) and \[x \|x \<- h\]: the rest read as h.\_read() gives it (at most h.\[read.max:\].v bytes), then cut into its items by its separator, each as str(h) gives it; \[,\] at the end of input, no item left; chomped True each without its line end, which is no part of a number, \[uint\](h); f, where given, of each: a \[T\] slot's cast T(x)

Calls: [`__CORE__.at_eod`](#__CORE__.at_eod), [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.in_time`](#__CORE__.in_time), [`__CORE__.lines_handle`](#__CORE__.lines_handle), [`__CORE__.no_eol`](#__CORE__.no_eol), [`and`](#and), [`for`](#for), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or), [`str`](#str)

<a id="__CORE__.h_before"></a>
### `__CORE__.h_before(h)` (__CORE__)

how many items were read of the stream of the handle h before a walk that takes all the rest at once

Calls: [`if`](#if)

<a id="__CORE__.h_chunk"></a>
### `__CORE__.h_chunk(id, k, name, t, c)` (__CORE__)

the next chunk of a handle whose read maximum was given, h.\[read.max: m, chunk: n\], c \[n, m\]: the chunks together give at most m bytes, past that an error, as a read to the end gives it

Calls: [`__CORE__.read_on`](#__CORE__.read_on), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_connection"></a>
### `__CORE__.h_connection(id, name, timeout)` (__CORE__)

the next connection of the listening socket id, waited for at most timeout seconds

Calls: [`__CORE__.handle`](#__CORE__.handle), [`__CORE__.wait_time`](#__CORE__.wait_time), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_count"></a>
### `__CORE__.h_count(h, n)` (__CORE__)

\_n in a walk over the handle h: how many items were read of its stream so far, by whichever read; n, the count of this walk, where h is no stream of the host's

Calls: [`if`](#if)

<a id="__CORE__.h_cut"></a>
### `__CORE__.h_cut(x, p)` (__CORE__)

x.str.split(p) of a value x that is no handle

Calls: [`__CORE__.cut_at`](#__CORE__.cut_at), [`str`](#str)

<a id="__CORE__.h_ended"></a>
### `__CORE__.h_ended(id, how)` (__CORE__)

the state of a part past the last one, how the reading of its item ended (\_\_CORE\_\_.h\_part)

Calls: [`error`](#error), [`if`](#if)

<a id="__CORE__.h_fill"></a>
### `__CORE__.h_fill(id, v, name, t, p, x0, n0)` (__CORE__)

what \_\_CORE\_\_.h\_part keeps, with new parts: x0 the text after the last whole part, n0 the bytes read so far; read on until there is a part, as much again as was there each time, at most the read maximum in all

Calls: [`__CORE__.cut_at`](#__CORE__.cut_at), [`__CORE__.h_piece`](#__CORE__.h_piece), [`__CORE__.str_splitw`](#__CORE__.str_splitw), [`and`](#and), [`guard`](#guard), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or), [`str`](#str), [`while`](#while)

<a id="__CORE__.h_first"></a>
### `__CORE__.h_first(h, p, k, count)` (__CORE__)

the parts of h.str.split(p) up to the position k, or k of them where count is True, all where there are fewer, the rest of the item left unread and counted as taken; all of them where k is no position counted from the start

Calls: [`__CORE__.at_eod`](#__CORE__.at_eod), [`__CORE__.h_split`](#__CORE__.h_split), [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.kind`](#__CORE__.kind), [`and`](#and), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or), [`while`](#while)

<a id="__CORE__.h_has"></a>
### `__CORE__.h_has(h, x)` (__CORE__)

the value of h.\[x:\], the setting x of the handle h read, as \_\_CORE\_\_.h\_with sets it; chunk: null where its items are not cut by a number of characters, sep: null where they are not cut by a separator; buffer: the bytes held now: read ahead and not yet read, or written and not yet written out

Calls: [`__CORE__.buffer_modes`](#__CORE__.buffer_modes), [`__CORE__.h_no_setting`](#__CORE__.h_no_setting), [`__CORE__.h_number_of`](#__CORE__.h_number_of), [`__CORE__.has_name`](#__CORE__.has_name), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_item"></a>
### `__CORE__.h_item(id, k, name, t)` (__CORE__)

the next item of the handle id, what str(h) gives: up to and including the next match of its separator (the one of the key k); without it when the does\_chomp of k is set; waited for at most t seconds (oo: for ever), null when nothing came in time; one read of the system asks for at most the buffer.size of k

Calls: [`__CORE__.h_read_all`](#__CORE__.h_read_all), [`__CORE__.h_read_on`](#__CORE__.h_read_on), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_no_setting"></a>
### `__CORE__.h_no_setting(h, x)` (__CORE__)

the message of a setting asked of what has none

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`if`](#if)

<a id="__CORE__.h_number"></a>
### `__CORE__.h_number(h)` (__CORE__)

the text of the next item of the handle h for a number, uint(h): without its line end, which is no part of a number; of a random source the item itself

Calls: [`__CORE__.h_text`](#__CORE__.h_text), [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.str_chomp`](#__CORE__.str_chomp), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_number_of"></a>
### `__CORE__.h_number_of(x)` (__CORE__)

the host's number of the setting x of a handle's key: buffer.size 3, read.max 4; buffer.mode is 2

Calls: [`if`](#if)

<a id="__CORE__.h_output"></a>
### `__CORE__.h_output(id, v, end, k= id)` (__CORE__)

a handle's say and print: one write; value: the last of v, or what failed; a list with an element in a bad state is written with that element shown as its state in place, and its value is that state

Calls: [`__CORE__.h_put`](#__CORE__.h_put), [`__CORE__.texts`](#__CORE__.texts), [`__CORE__.texts_faced`](#__CORE__.texts_faced), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_part"></a>
### `__CORE__.h_part(id, v, name, t, p)` (__CORE__)

the next part of \_\_CORE\_\_.h\_parts, kept by its key v: \[the parts cut, the text after them, the bytes read so far, how the reading ended: "" not yet, "eod" with the input, "undef" when nothing came in time, else the text of its error\]

Calls: [`__CORE__.h_ended`](#__CORE__.h_ended), [`__CORE__.h_fill`](#__CORE__.h_fill), [`if`](#if)

<a id="__CORE__.h_parts"></a>
### `__CORE__.h_parts(id, k, name, t, p)` (__CORE__)

the parts of the item of a handle without a separator, h.\[sep: null\].str.split(p), a part a round, as a handle of them: only what the parts asked for need is read. p: a str, False where splitw cuts, True for the characters. The item is all the rest and counts as taken from here on; one that is not there gives its state

Calls: [`__CORE__.h_ended`](#__CORE__.h_ended), [`__CORE__.h_fill`](#__CORE__.h_fill), [`__CORE__.h_part`](#__CORE__.h_part), [`__CORE__.h_read_all`](#__CORE__.h_read_all), [`if`](#if)

<a id="__CORE__.h_piece"></a>
### `__CORE__.h_piece(id, v, t)` (__CORE__)

the next piece of the input id as it comes, in t seconds at most (\_\_CORE\_\_.h\_fill)

Calls: [`__CORE__.read_on`](#__CORE__.read_on), [`if`](#if)

<a id="__CORE__.h_put"></a>
### `__CORE__.h_put(id, k, x)` (__CORE__)

the write of x to the stream id by the handle of the key k: held as the buffer mode and size of k say, the stream's own (the host's rule) again after it

Calls: [`__CORE__.write_on`](#__CORE__.write_on), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_read_all"></a>
### `__CORE__.h_read_all(id, k, name, what, timeout, raw)` (__CORE__)

h.\_read(timeout) (also the read of \[str\](h)): the rest of the handle id to its end; past the most bytes of the key k (h.\[read.max:\].v) an error, never a cut, checked by the read as it goes: what it read stays for a later read; a source that knows its size (a file) tells it before reading (the host gives the size, a nat), another (a pipe, a terminal) is read to one byte past the maximum at most (the host gives -1)

Calls: [`__CORE__.read_on`](#__CORE__.read_on), [`__CORE__.wait_time`](#__CORE__.wait_time), [`and`](#and), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or)

<a id="__CORE__.h_read_on"></a>
### `__CORE__.h_read_on(id, k, name, t, r)` (__CORE__)

the item of \_\_CORE\_\_.h\_item where its first read r of the host is no text and no state yet (apart, so that str(stdin) asks the host straight)

Calls: [`__CORE__.children_stop`](#__CORE__.children_stop), [`__CORE__.h_chunk`](#__CORE__.h_chunk), [`__CORE__.h_read_all`](#__CORE__.h_read_all), [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.read_on`](#__CORE__.read_on), [`if`](#if)

<a id="__CORE__.h_said"></a>
### `__CORE__.h_said(h, x, v)` (__CORE__)

a setting of a handle as a message shows it: stdout.\[buffer.mode: 9\]

<a id="__CORE__.h_split"></a>
### `__CORE__.h_split(h, p)` (__CORE__)

h.str.split(p) where a loop walks it or a part of it is taken, p False for splitw, True for the characters: of a handle whose item is all the rest its parts one by one (\_\_CORE\_\_.h\_parts); of any other the parts of its item

Calls: [`__CORE__.cut_at`](#__CORE__.cut_at), [`__CORE__.h_cut`](#__CORE__.h_cut), [`__CORE__.h_text`](#__CORE__.h_text), [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.kind`](#__CORE__.kind), [`and`](#and), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or)

<a id="__CORE__.h_text"></a>
### `__CORE__.h_text(h)` (__CORE__)

the caster of a handle into a str, str(h), a str slot, h.\_str in a chain: its next item; of open(…, raw: True), whose items are bytes, their text

Calls: [`__CORE__.in_time`](#__CORE__.in_time), [`if`](#if), [`is_defined`](#is_defined), [`str`](#str)

<a id="__CORE__.h_view_with"></a>
### `__CORE__.h_view_with(h, x, v)` (__CORE__)

a new key of the settings of the handle h, with x given as v (\_\_CORE\_\_.h\_with)

Calls: [`__CORE__.buffer_modes`](#__CORE__.buffer_modes), [`__CORE__.h_number_of`](#__CORE__.h_number_of), [`__CORE__.h_said`](#__CORE__.h_said), [`__CORE__.kind`](#__CORE__.kind), [`__CORE__.sep_checked`](#__CORE__.sep_checked), [`and`](#and), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or), [`uint`](#uint)

<a id="__CORE__.h_whole"></a>
### `__CORE__.h_whole(h)` (__CORE__)

what split(h, by) cuts of the handle h: its next item, of a random source all it gives

Calls: [`__CORE__.h_text`](#__CORE__.h_text), [`__CORE__.has_name`](#__CORE__.has_name), [`and`](#and), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.h_with"></a>
### `__CORE__.h_with(h, x, v)` (__CORE__)

h.\[x: v\]: a new handle on the stream of h, on its buffer and its position, with the setting x given as v, h as it was, also for the same v. sep: the separator of its items, a str or a template (re"…", t{…}), null for none, one item that is all the rest; does\_chomp: whether an item comes without it; timeout: the most seconds a read waits, null when nothing came in time, oo for ever; chunk: items of so many characters each, the last what is left, a read maximum given to h the limit of them all; read.max: the most bytes a read to the end takes, 4 MiB by default; buffer.mode: how what is written is held, none, line (up to a line end), block (until buffer.size bytes), on stdout and stderr; buffer.size: the bytes of a block written, or the most bytes one read of the system asks for, 64 KiB by default

Calls: [`__CORE__.h_no_setting`](#__CORE__.h_no_setting), [`__CORE__.h_said`](#__CORE__.h_said), [`__CORE__.h_view_with`](#__CORE__.h_view_with), [`__CORE__.handle`](#__CORE__.handle), [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.wait_time`](#__CORE__.wait_time), [`and`](#and), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.handle"></a>
### `__CORE__.handle(id, name= "", k= id, t= oo)` (__CORE__)

a handle: a record of functions over the host's number id: 0 stdin, 1 stdout, 2 stderr, an open file from 3; name what it shows as, \<handle stdin\>; k the key of its settings (its separator, does\_chomp, buffer mode and size, read maximum): id itself, or one \_\_CORE\_\_.h\_view gave for a handle made from another on the same stream: one fd, one buffer, one position for all of them; a setting given gives a new handle

Calls: [`__CORE__.h_item`](#__CORE__.h_item), [`__CORE__.h_output`](#__CORE__.h_output), [`__CORE__.h_parts`](#__CORE__.h_parts), [`__CORE__.h_put`](#__CORE__.h_put), [`__CORE__.h_read_all`](#__CORE__.h_read_all)

<a id="__CORE__.has_at"></a>
### `__CORE__.has_at(L, i)` (__CORE__)

whether L has the position i, an endless or lazy list walked no further than there

Calls: [`guard`](#guard)

<a id="__CORE__.has_name"></a>
### `__CORE__.has_name(r, s)` (__CORE__)

whether the list r has a part named s

Calls: [`and`](#and)

<a id="__CORE__.heartbeat_in"></a>
### `__CORE__.heartbeat_in(h)` (__CORE__)

a heartbeat: value as the host takes it: oo none, as 0; a record whose miss: is oo ends by no number of misses (\[True, …\], \_\_CORE\_\_.oo\_parts)

Calls: [`__CORE__.oo_parts`](#__CORE__.oo_parts), [`if`](#if)

<a id="__CORE__.holds_sql"></a>
### `__CORE__.holds_sql(L)` (__CORE__)

whether the list L begins with a statement or a name of the module sql, so that L.\_join(", ") is one too

Calls: [`if`](#if), [`or`](#or)

<a id="__CORE__.hook_default"></a>
### `__CORE__.hook_default(st)` (__CORE__)

after\_hook's default: the record st is the decision, its parts retry:, pause:, stop:, start:, exit: the ones the machinery knows; a hook\_error: stops the task; the final call decides nothing

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`if`](#if)

<a id="__CORE__.hook_names"></a>
### `__CORE__.hook_names()` (__CORE__)

the hook points of a task

<a id="__CORE__.hooks_check"></a>
### `__CORE__.hooks_check(h)` (__CORE__)

h, a hook: record whose parts are named by hook points; else an error naming the first other

Calls: [`__CORE__.hook_names`](#__CORE__.hook_names), [`error`](#error), [`if`](#if)

<a id="__CORE__.hyper"></a>
### `__CORE__.hyper(op, f, a, b, side)` (__CORE__)

the hyper operators (spec §7): a \>\>op\<\< b by place ("both"), a \>\>op s ("left"), s op\<\< a ("right"); recursive on nested lists

Calls: [`__CORE__.hyper_at`](#__CORE__.hyper_at), [`__CORE__.hyper_what`](#__CORE__.hyper_what), [`error`](#error), [`if`](#if), [`str`](#str)

<a id="__CORE__.hyper1"></a>
### `__CORE__.hyper1(op, f, a)` (__CORE__)

op\<\< a (spec §7): op on each element, recursive on nested lists

Calls: [`__CORE__.hyper_what`](#__CORE__.hyper_what), [`error`](#error), [`if`](#if)

<a id="__CORE__.hyper_at"></a>
### `__CORE__.hyper_at(op, f, x, y, side)` (__CORE__)

one place of a hyper operator: a nested list goes down, else f

Calls: [`__CORE__.hyper`](#__CORE__.hyper), [`and`](#and), [`if`](#if)

<a id="__CORE__.hyper_index"></a>
### `__CORE__.hyper_index(f, M)` (__CORE__)

M \>\>\[j\] (spec §7): the index of each row

Calls: [`__CORE__.hyper_what`](#__CORE__.hyper_what), [`error`](#error), [`if`](#if)

<a id="__CORE__.hyper_what"></a>
### `__CORE__.hyper_what(x)` (__CORE__)

a wrong operand as a message names it

Calls: [`__CORE__.kind`](#__CORE__.kind)

<a id="__CORE__.id2msg"></a>
### `__CORE__.id2msg(id)` (__CORE__)

.\_id2msg(id), the text of a message id; built small: its input

<a id="__CORE__.in_time"></a>
### `__CORE__.in_time(r)` (__CORE__)

what a cast of a handle gives where its read r gave no item: the end of the input as it is, else the error that nothing came in time, as a str or a list takes no null

Calls: [`__CORE__.at_eod`](#__CORE__.at_eod), [`error`](#error), [`if`](#if)

<a id="__CORE__.int_max"></a>
### `__CORE__.int_max(@v[1...])` (__CORE__)

int.max: the greatest of v (or of the one list v) cast to int, max(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`max`](#max), [`sint`](#sint)

<a id="__CORE__.int_min"></a>
### `__CORE__.int_min(@v[1...])` (__CORE__)

int.min: the least of v (or of the one list v) cast to int, min(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`min`](#min), [`sint`](#sint)

<a id="__CORE__.int_prod"></a>
### `__CORE__.int_prod(L, @f[...1])` (__CORE__)

int.prod: the product of the list L cast to int, prod(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`prod`](#prod), [`sint`](#sint)

<a id="__CORE__.int_sort"></a>
### `__CORE__.int_sort(L, @f[...1])` (__CORE__)

int.sort: the list L cast to int, sorted as sort sorts, sort(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sint`](#sint), [`sort`](#sort)

<a id="__CORE__.int_sum"></a>
### `__CORE__.int_sum(L, @f[...1])` (__CORE__)

int.sum: the sum of the list L cast to int, sum(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sint`](#sint), [`sum`](#sum)

<a id="__CORE__.is_logger"></a>
### `__CORE__.is_logger(x)` (__CORE__)

whether x is a logger

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.item_part"></a>
### `__CORE__.item_part(x, i)` (__CORE__)

key(x), i 0, and value(x), i 1

Calls: [`__CORE__.kind`](#__CORE__.kind), [`__CORE__.values`](#__CORE__.values), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.key_of"></a>
### `__CORE__.key_of(e)` (__CORE__)

the name of the item e of a record as a walk gives it, "" for one without

<a id="__CORE__.kind"></a>
### `__CORE__.kind(x)` (__CORE__)

the kind of x as a message names it: "a bool", "a str", "a list", "a \[byte\]", "a number" (oo and -oo too), "null"; "" if not defined

Calls: [`if`](#if), [`is_defined`](#is_defined), [`or`](#or)

<a id="__CORE__.laid"></a>
### `__CORE__.laid(r, g)` (__CORE__)

the record r with the parts of g laid over it, as base.\[@given\] and server.\[port: 8080\](given) do; g itself where it is no record

Calls: [`__CORE__.key_of`](#__CORE__.key_of), [`__CORE__.name_twice`](#__CORE__.name_twice), [`for`](#for), [`if`](#if)

<a id="__CORE__.lines_handle"></a>
### `__CORE__.lines_handle(h)` (__CORE__)

the handle h a loop walks, for(x \<- h, …) or while(h, …), checked

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`error`](#error), [`if`](#if)

<a id="__CORE__.lines_next"></a>
### `__CORE__.lines_next(h)` (__CORE__)

the next item of the handle h for a round of a loop over it, for(x \<- h, …) or while(h, …)

<a id="__CORE__.listen_handle"></a>
### `__CORE__.listen_handle(id, name)` (__CORE__)

a listening socket, open(listen: \[port: n\]): a handle whose items are connections, each a handle given once, for(c \<- srv, …); srv.\_read() waits for the next one, srv.\_read(timeout: s) at most s seconds, null when none came; in a dry run none comes

Calls: [`__CORE__.h_connection`](#__CORE__.h_connection), [`error`](#error)

<a id="__CORE__.lists"></a>
### `__CORE__.lists(x)` (__CORE__)

whether str.\[case: c\](x) goes over the elements of x, a list of str

Calls: [`if`](#if), [`is_defined`](#is_defined), [`not`](#not)

<a id="__CORE__.log_by"></a>
### `__CORE__.log_by(l, lv, @v)` (__CORE__)

the same of the logger l

Calls: [`__CORE__.log_failed`](#__CORE__.log_failed), [`__CORE__.log_line`](#__CORE__.log_line), [`__CORE__.log_words`](#__CORE__.log_words), [`guard`](#guard), [`if`](#if)

<a id="__CORE__.log_failed"></a>
### `__CORE__.log_failed(e)` (__CORE__)

what a line of a log says where its text could not be worked out: \<error("…")\>

Calls: [`if`](#if)

<a id="__CORE__.log_line"></a>
### `__CORE__.log_line(lv, name, to, t)` (__CORE__)

a line of a log: the time, the level, the place, the name where there is one, the text t on one line, a line break in it written \\n. In one write to each handle

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`for`](#for), [`if`](#if)

<a id="__CORE__.log_said"></a>
### `__CORE__.log_said(lv, @v)` (__CORE__)

logger.info(…); as a statement: below the level v is not worked out, and what fails in it is written, not raised, so that a level changes no outcome

Calls: [`__CORE__.log_failed`](#__CORE__.log_failed), [`__CORE__.log_line`](#__CORE__.log_line), [`__CORE__.log_words`](#__CORE__.log_words), [`guard`](#guard), [`if`](#if)

<a id="__CORE__.log_with"></a>
### `__CORE__.log_with(l, x, v)` (__CORE__)

l.\[x: v\], a logger as l with its name, its level or where it writes

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.logger`](#__CORE__.logger), [`and`](#and), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined), [`split`](#split)

<a id="__CORE__.log_words"></a>
### `__CORE__.log_words(v)` (__CORE__)

the text of a line of a log: that of each of v, joined, as say writes them; an element that failed as it shows

Calls: [`__CORE__.texts`](#__CORE__.texts), [`__CORE__.texts_faced`](#__CORE__.texts_faced), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.logged"></a>
### `__CORE__.logged(lv, name, level, to, v)` (__CORE__)

a line of the level lv by a logger of that name and level to those handles, or nothing below the level; its value the last of v

Calls: [`__CORE__.log_line`](#__CORE__.log_line), [`__CORE__.log_words`](#__CORE__.log_words), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.logger"></a>
### `__CORE__.logger(name= null, level= null, to= null)` (__CORE__)

a logger, the record logger.\[name: …, level: …, to: …\] makes; logger itself is one that sets nothing

Calls: [`__CORE__.logged`](#__CORE__.logged), [`if`](#if)

<a id="__CORE__.main"></a>
### `__CORE__.main(r)` (__CORE__)

\_\_MAIN\_\_, the program's process: the descriptors of 0, 1, 2 found closed at start (\[\] as a rule; each got /dev/null), its standard handles

Calls: [`__CORE__.std_handle`](#__CORE__.std_handle)

<a id="__CORE__.map_values"></a>
### `__CORE__.map_values(f, L)` (__CORE__)

f of the value of each element of L, the keys kept: a function on T over a list of T, the elements of a cast to a list type

<a id="__CORE__.mapped"></a>
### `__CORE__.mapped(L, f)` (__CORE__)

L, or f\[0\] of each element when f holds a function

Calls: [`__CORE__.mapped_by`](#__CORE__.mapped_by), [`if`](#if)

<a id="__CORE__.mapped_by"></a>
### `__CORE__.mapped_by(L, f)` (__CORE__)

f of each element of L (of a record its key and value together), the keys kept

<a id="__CORE__.mark_once"></a>
### `__CORE__.mark_once(id, f)` (__CORE__)

mark.\[once: True\]("key", v...) at the first call: v, made by f only then, on standard error and as a mark, with the id

<a id="__CORE__.merged"></a>
### `__CORE__.merged(a, b, le)` (__CORE__)

the elements of a and b in order, those of a first among equals; a failed comparison instead

Calls: [`and`](#and), [`if`](#if), [`is_defined`](#is_defined), [`while`](#while)

<a id="__CORE__.name_twice"></a>
### `__CORE__.name_twice(r)` (__CORE__)

the first name of the record r that stands there twice, by cmp, null for none

Calls: [`and`](#and), [`if`](#if)

<a id="__CORE__.named_last"></a>
### `__CORE__.named_last(r, s, d)` (__CORE__)

the last part of r named s; d when none

Calls: [`for`](#for), [`if`](#if)

<a id="__CORE__.nat_max"></a>
### `__CORE__.nat_max(@v[1...])` (__CORE__)

nat.max: the greatest of v (or of the one list v) cast to nat, max(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`max`](#max), [`uint`](#uint)

<a id="__CORE__.nat_min"></a>
### `__CORE__.nat_min(@v[1...])` (__CORE__)

nat.min: the least of v (or of the one list v) cast to nat, min(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`min`](#min), [`uint`](#uint)

<a id="__CORE__.nat_prod"></a>
### `__CORE__.nat_prod(L, @f[...1])` (__CORE__)

nat.prod: the product of the list L cast to nat, prod(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`prod`](#prod), [`uint`](#uint)

<a id="__CORE__.nat_sort"></a>
### `__CORE__.nat_sort(L, @f[...1])` (__CORE__)

nat.sort: the list L cast to nat, sorted as sort sorts, sort(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sort`](#sort), [`uint`](#uint)

<a id="__CORE__.nat_sum"></a>
### `__CORE__.nat_sum(L, @f[...1])` (__CORE__)

nat.sum: the sum of the list L cast to nat, sum(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sum`](#sum), [`uint`](#uint)

<a id="__CORE__.never_ends"></a>
### `__CORE__.never_ends(name, L)` (__CORE__)

the error of a whole-list function on a list made endless whose length is oo, at once, never the endless walk

Calls: [`error`](#error), [`guard`](#guard), [`if`](#if)

<a id="__CORE__.next_items"></a>
### `__CORE__.next_items(h)` (__CORE__)

the next items of the handle h, a list of one at least, for a walk that takes them all: waited for as str(h) waits, eod at the end

Calls: [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.no_eol"></a>
### `__CORE__.no_eol(s)` (__CORE__)

str.chomp of a str or a \[byte\]; the end of the input stays that

Calls: [`and`](#and), [`if`](#if), [`is_defined`](#is_defined), [`nat`](#nat), [`split`](#split)

<a id="__CORE__.no_logger"></a>
### `__CORE__.no_logger(x)` (__CORE__)

the error of x.\[level: debug\] where x is no logger: debug is a level's word there

Calls: [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.no_number"></a>
### `__CORE__.no_number(op, x)` (__CORE__)

why x, an argument of the call op, is no number

Calls: [`__CORE__.not_number`](#__CORE__.not_number), [`if`](#if)

<a id="__CORE__.nonull"></a>
### `__CORE__.nonull(ty, x)` (__CORE__)

the error of a null in a slot of the type ty, which has none; one word, as no\_null would tie every function that names null to it

Calls: [`__CORE__.slot`](#__CORE__.slot), [`error`](#error)

<a id="__CORE__.not_number"></a>
### `__CORE__.not_number(x)` (__CORE__)

"" for a number or a value not defined, else what x is

Calls: [`__CORE__.kind`](#__CORE__.kind), [`if`](#if)

<a id="__CORE__.number"></a>
### `__CORE__.number(name, x)` (__CORE__)

x, if a number; else an error that names the call name(x)

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.no_number`](#__CORE__.no_number), [`__CORE__.not_number`](#__CORE__.not_number), [`error`](#error), [`if`](#if)

<a id="__CORE__.oneof"></a>
### `__CORE__.oneof(ty, x, v, S)` (__CORE__)

v, a value of the enum ty: one of the values S; of a list each element

Calls: [`__CORE__.nonull`](#__CORE__.nonull), [`__CORE__.slot`](#__CORE__.slot), [`error`](#error), [`if`](#if), [`str`](#str)

<a id="__CORE__.oo_parts"></a>
### `__CORE__.oo_parts(r, name, place)` (__CORE__)

a start's option r as the host takes it: oo is a state and no part of a list a host call can read, so a part named name (or the unnamed one at place) that is oo is told apart: \[False, r\] for what is no list; for a list \[ever, names, values, flags\], such a part that is oo 0 among the values and True among the flags (a message shows oo where it was written), ever whether the last such part is oo

Calls: [`and`](#and), [`if`](#if), [`or`](#or)

<a id="__CORE__.opt_given"></a>
### `__CORE__.opt_given(op, n, o)` (__CORE__)

an option of opt's spec given by its default alone, \[n: 3\], as its record: the type from the value (a whole number 0 or more uint(), a negative one sint(), a str str(), False a bool() one), the default the value, a one-letter name its own short option (-n), a longer one the long form only (--count); a record (a list) stays as it is

Calls: [`__CORE__.kind`](#__CORE__.kind), [`and`](#and), [`bool`](#bool), [`error`](#error), [`grapheme`](#grapheme), [`if`](#if), [`sint`](#sint), [`str`](#str), [`uint`](#uint)

<a id="__CORE__.opt_native"></a>
### `__CORE__.opt_native(t, z)` (__CORE__)

the whole number z as the native type named t (s8 to s128, u8 to u128), a state where it is outside its range

Calls: [`if`](#if), [`s128`](#s128), [`s16`](#s16), [`s24`](#s24), [`s32`](#s32), [`s64`](#s64), [`s8`](#s8), [`u128`](#u128), [`u16`](#u16), [`u24`](#u24), [`u32`](#u32), [`u64`](#u64), [`u8`](#u8)

<a id="__CORE__.opt_operand"></a>
### `__CORE__.opt_operand(op, n, v)` (__CORE__)

the operand n of opt's operands, given by v, as \[name, kind, type, default\]: its type, str, is one that must be there (kind 0); its default, "-" or 3, one that may be left out (1), the type from the value; a list of its type, \[str\], any number (2)

Calls: [`__CORE__.kind`](#__CORE__.kind), [`__CORE__.opt_type`](#__CORE__.opt_type), [`and`](#and), [`error`](#error), [`if`](#if), [`or`](#or)

<a id="__CORE__.opt_option"></a>
### `__CORE__.opt_option(op, n, o)` (__CORE__)

the option n of opt's spec, its record o checked: \[name, short or "", type, not required, default\]

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.named_last`](#__CORE__.named_last), [`__CORE__.opt_type`](#__CORE__.opt_type), [`and`](#and), [`error`](#error), [`grapheme`](#grapheme), [`if`](#if), [`or`](#or), [`str`](#str)

<a id="__CORE__.opt_prog"></a>
### `__CORE__.opt_prog()` (__CORE__)

the program's name as opt writes it, the last part of its path; -e for -e (read only when needed: a core without .\_sys.program reads the rest)

Calls: [`if`](#if), [`split`](#split)

<a id="__CORE__.opt_spec"></a>
### `__CORE__.opt_spec(op, spec, operands)` (__CORE__)

opt's spec and operands checked: \[the options, each as opt\_option gives it, the operands, each as opt\_operand gives it\]

Calls: [`__CORE__.opt_given`](#__CORE__.opt_given), [`__CORE__.opt_operand`](#__CORE__.opt_operand), [`__CORE__.opt_option`](#__CORE__.opt_option), [`error`](#error), [`if`](#if), [`or`](#or)

<a id="__CORE__.opt_type"></a>
### `__CORE__.opt_type(op, what, t)` (__CORE__)

the name of the type t of opt's spec, given by its name, uint (a builtin is a value), or as a value, uint(); the native types too

Calls: [`bool`](#bool), [`error`](#error), [`if`](#if), [`s128`](#s128), [`s16`](#s16), [`s24`](#s24), [`s32`](#s32), [`s64`](#s64), [`s8`](#s8), [`sint`](#sint), [`str`](#str), [`u128`](#u128), [`u16`](#u16), [`u24`](#u24), [`u32`](#u32), [`u64`](#u64), [`u8`](#u8), [`uint`](#uint)

<a id="__CORE__.opt_usage"></a>
### `__CORE__.opt_usage(spec, @operands[...1])` (__CORE__)

opt.usage: the usage line opt writes for spec and operands, for a program's own checks of its arguments, which then write it on standard error and end with status 2

```
? opt.usage([n: 10, v: False], [file: [str]])
> "usage: -e [-n uint] [-v] [FILE...]"
```

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.opt_prog`](#__CORE__.opt_prog), [`__CORE__.opt_spec`](#__CORE__.opt_spec), [`__CORE__.opt_usage_line`](#__CORE__.opt_usage_line)

<a id="__CORE__.opt_usage_line"></a>
### `__CORE__.opt_usage_line(prog, os, ps)` (__CORE__)

the usage line: the program, each option (\[ \] round one that is not required, its type after it), the operands, their names in capitals (\[NAME\] one that may be left out, \[NAME...\] any number)

Calls: [`__CORE__.opt_word`](#__CORE__.opt_word), [`__CORE__.str_upper`](#__CORE__.str_upper), [`if`](#if)

<a id="__CORE__.opt_value"></a>
### `__CORE__.opt_value(w, ty, v)` (__CORE__)

the text v of the option or operand w read by its type ty: \[\[value\]\], or \[\[\], what is wrong\]

Calls: [`__CORE__.opt_native`](#__CORE__.opt_native), [`and`](#and), [`codepoint`](#codepoint), [`grapheme`](#grapheme), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or), [`sint`](#sint), [`uint`](#uint)

<a id="__CORE__.opt_word"></a>
### `__CORE__.opt_word(o)` (__CORE__)

an option as the usage line and a message write it: -n, else --name

Calls: [`if`](#if)

<a id="__CORE__.option_at"></a>
### `__CORE__.option_at(r, x)` (__CORE__)

the value of the option x in the record r

<a id="__CORE__.options_known"></a>
### `__CORE__.options_known(r, names, why)` (__CORE__)

the record r of options, f.\[@r\], each of whose names is one of names (null: not known here which there are); why: what the error says up to the name

Calls: [`__CORE__.name_twice`](#__CORE__.name_twice), [`error`](#error), [`if`](#if)

<a id="__CORE__.options_left"></a>
### `__CORE__.options_left(r, names)` (__CORE__)

the record r of options without those of names, which the call itself gives, f.\[@r\](1, k: 3)

Calls: [`__CORE__.options_known`](#__CORE__.options_known), [`for`](#for), [`if`](#if)

<a id="__CORE__.others"></a>
### `__CORE__.others(k)` (__CORE__)

the kinds of k that differ from the first

<a id="__CORE__.out_by"></a>
### `__CORE__.out_by(v, end, o, one)` (__CORE__)

standard output's say and print with options, as \_\_CORE\_\_.h\_output without

Calls: [`__CORE__.h_put`](#__CORE__.h_put), [`__CORE__.texts_by`](#__CORE__.texts_by), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.output"></a>
### `__CORE__.output(v, end)` (__CORE__)

one write; value: the last of v, or what failed; a list with an element in a bad state is written with that element shown as its state in place, and its value is that state

Calls: [`__CORE__.texts`](#__CORE__.texts), [`__CORE__.texts_faced`](#__CORE__.texts_faced), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.packed"></a>
### `__CORE__.packed(r)` (__CORE__)

r, elements of a \[byte\], as one: sort and select give a \[byte\] of a \[byte\], as a \[T\] of a \[T\]

Calls: [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.part"></a>
### `__CORE__.part(v, i, n)` (__CORE__)

the n elements of v from i on, a \[byte\] of a \[byte\], a str of a str

Calls: [`if`](#if)

<a id="__CORE__.parts_given"></a>
### `__CORE__.parts_given(r)` (__CORE__)

the arguments r of a call f.\[port: 3\](given) whose f makes a record: the one record it takes, given laid over the options

Calls: [`__CORE__.key_of`](#__CORE__.key_of), [`__CORE__.laid`](#__CORE__.laid), [`error`](#error), [`if`](#if)

<a id="__CORE__.parts_in"></a>
### `__CORE__.parts_in(ty, x, v, P)` (__CORE__)

v, a record of the type ty narrowed by its parts: each part P names, \[\[part, values\], …\], one of its values

Calls: [`__CORE__.nonull`](#__CORE__.nonull), [`__CORE__.oneof`](#__CORE__.oneof), [`for`](#for), [`if`](#if), [`return`](#return)

<a id="__CORE__.parts_why"></a>
### `__CORE__.parts_why(r, name, part)` (__CORE__)

why the record r does not make a value of the type name, whose parts are the text part: what its error says

Calls: [`__CORE__.name_twice`](#__CORE__.name_twice), [`if`](#if)

<a id="__CORE__.prod_n"></a>
### `__CORE__.prod_n(L, f)` (__CORE__)

prod(L, f) with an f that reads \_n

Calls: [`__CORE__.apply_n`](#__CORE__.apply_n), [`prod`](#prod)

<a id="__CORE__.pure"></a>
### `__CORE__.pure(f, a, b)` (__CORE__)

f of a and b, as a lazy element: an effect there is an error

<a id="__CORE__.pure_n"></a>
### `__CORE__.pure_n(f, a, b, n)` (__CORE__)

f of a, b and the count n, as a lazy element: an effect there is an error

<a id="__CORE__.rand_count"></a>
### `__CORE__.rand_count(label, n)` (__CORE__)

the count of a source of random draws: none, or a whole number from 0; oo and anything else is the error that names it, never one value

Calls: [`error`](#error), [`floor`](#floor), [`if`](#if), [`or`](#or)

<a id="__CORE__.rand_draw"></a>
### `__CORE__.rand_draw(id, key, top, n)` (__CORE__)

the next n whole numbers from 0 to top of the random source id

<a id="__CORE__.rand_nth"></a>
### `__CORE__.rand_nth(w, key, top, i)` (__CORE__)

the item i of the walk w of a random source, a whole number from 0 to top: the i-th drawn for that walk, drawn when it is first asked for, those before it with it, the same however often it is asked again

Calls: [`while`](#while)

<a id="__CORE__.random"></a>
### `__CORE__.random(L, seed, grid)` (__CORE__)

L.\_random(seed: s): the source of draws from the list L, a handle: r.\_shift(n) the next n draws, a list, r.\_shift() the next one; as every handle for(x \<- r, …) reads one a round, without end, \[x \|x \<- r\] is all it will give, drawn as asked for, split(r, 6) the same by six, uint(r), str(r) the next one by its type; each element as likely (no modulo bias), whether drawn before or not; with seed: the same draws each time (ChaCha20, RFC 8439, keyed by the SHA-256 of str(s)); without it by the system's entropy, never the same twice; a range \[a .. b\] is drawn from by its ends, never walked; with grid: q, real numbers from a to b, b left out: a + (b - a) p/q, p a whole number from 0 to q - 1, each as likely, exact rationals

```
? my(dice= [1 .. 6]._random(seed: 42)); dice._shift(5)
> [2,4,6,1,6]
? my(r= [0 .. 1]._random(seed: 42, grid: 8)); r._shift(3)
> [0.125,0.375,0.75]
? my(dice= [1 .. 6]._random(seed: 42)); my(hands= split(dice, 3)); my(a= hands[0], b= hands[1]); [a, b, dice._shift()]
> [[2,4,6], [1,6,1],2]
```

Calls: [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.rand_count`](#__CORE__.rand_count), [`__CORE__.rand_draw`](#__CORE__.rand_draw), [`__CORE__.rand_nth`](#__CORE__.rand_nth), [`__CORE__.sha256`](#__CORE__.sha256), [`and`](#and), [`error`](#error), [`floor`](#floor), [`if`](#if), [`or`](#or), [`str`](#str), [`value`](#value)

<a id="__CORE__.range_chars"></a>
### `__CORE__.range_chars(a, c)` (__CORE__)

a range a .. c (spec §5): 1 of characters (both ends a str of one code point), 0 not, 2 a str end that is neither

Calls: [`and`](#and), [`codepoint`](#codepoint), [`if`](#if), [`or`](#or)

<a id="__CORE__.range_ends"></a>
### `__CORE__.range_ends(op, r)` (__CORE__)

the first and last element of r, a range of consecutive integers

Calls: [`error`](#error), [`for`](#for), [`if`](#if), [`or`](#or)

<a id="__CORE__.range_of_chars"></a>
### `__CORE__.range_of_chars(L)` (__CORE__)

the characters of a range of code points, the surrogates left out (spec §5)

Calls: [`or`](#or), [`str`](#str)

<a id="__CORE__.rat_max"></a>
### `__CORE__.rat_max(@v[1...])` (__CORE__)

rat.max: the greatest of v (or of the one list v) cast to rat, max(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`max`](#max), [`srat`](#srat)

<a id="__CORE__.rat_min"></a>
### `__CORE__.rat_min(@v[1...])` (__CORE__)

rat.min: the least of v (or of the one list v) cast to rat, min(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`min`](#min), [`srat`](#srat)

<a id="__CORE__.rat_prod"></a>
### `__CORE__.rat_prod(L, @f[...1])` (__CORE__)

rat.prod: the product of the list L cast to rat, prod(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`prod`](#prod), [`srat`](#srat)

<a id="__CORE__.rat_sort"></a>
### `__CORE__.rat_sort(L, @f[...1])` (__CORE__)

rat.sort: the list L cast to rat, sorted as sort sorts, sort(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sort`](#sort), [`srat`](#srat)

<a id="__CORE__.rat_sum"></a>
### `__CORE__.rat_sum(L, @f[...1])` (__CORE__)

rat.sum: the sum of the list L cast to rat, sum(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`srat`](#srat), [`sum`](#sum)

<a id="__CORE__.read_on"></a>
### `__CORE__.read_on(t, f)` (__CORE__)

the read f(t), t its seconds: where it stopped for children past their timeout, \[children:, left:\], their before\_stop, then the read again with the time that is left; a read itself gives no list but the \[byte\] of a raw one

Calls: [`__CORE__.children_stop`](#__CORE__.children_stop), [`__CORE__.has_name`](#__CORE__.has_name), [`and`](#and), [`is_defined`](#is_defined), [`while`](#while)

<a id="__CORE__.refine"></a>
### `__CORE__.refine(ty, x, v, R)` (__CORE__)

v, a number of the type ty (spec §6.3): inside one of the ranges R; of a list each element

Calls: [`__CORE__.nonull`](#__CORE__.nonull), [`__CORE__.slot`](#__CORE__.slot), [`error`](#error), [`if`](#if), [`or`](#or), [`str`](#str)

<a id="__CORE__.retries_in"></a>
### `__CORE__.retries_in(r)` (__CORE__)

a retry: value as the host takes it: oo, and a record whose max: is oo, retries without end (\[True, …\], \_\_CORE\_\_.oo\_parts); any other state, null too, goes as it is

Calls: [`__CORE__.oo_parts`](#__CORE__.oo_parts), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.round_half"></a>
### `__CORE__.round_half(x, up)` (__CORE__)

the nearest whole number to x; a half goes up when up(f) for f the one below; through floor, so the result keeps the sign of x's type

Calls: [`floor`](#floor), [`if`](#if)

<a id="__CORE__.round_half_away"></a>
### `__CORE__.round_half_away(num x, num step= 1)` (__CORE__)

round.half.away: x rounded to the nearest whole number (or multiple of step), a half away from 0

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="__CORE__.round_half_down"></a>
### `__CORE__.round_half_down(num x, num step= 1)` (__CORE__)

round.half.down: x rounded to the nearest whole number (or multiple of step), a half down, towards -oo

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="__CORE__.round_half_even"></a>
### `__CORE__.round_half_even(num x, num step= 1)` (__CORE__)

round.half.even: x rounded to the nearest whole number (or multiple of step), a half to the even one

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="__CORE__.round_half_odd"></a>
### `__CORE__.round_half_odd(num x, num step= 1)` (__CORE__)

round.half.odd: x rounded to the nearest whole number (or multiple of step), a half to the odd one

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="__CORE__.round_half_random"></a>
### `__CORE__.round_half_random(num x, num step= 1)` (__CORE__)

round.half.random: x rounded to the nearest whole number (or multiple of step), a tie up or down as the process's random stream says, the stream keyed by the system's entropy; other values as round; impure: a lazy context refuses it, a task claimed pure too \[async.impure\]

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.round_half_up`](#__CORE__.round_half_up), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="__CORE__.round_half_up"></a>
### `__CORE__.round_half_up(num x, num step= 1)` (__CORE__)

round.half.up: x rounded to the nearest whole number (or multiple of step), a half up, towards oo

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="__CORE__.round_half_zero"></a>
### `__CORE__.round_half_zero(num x, num step= 1)` (__CORE__)

round.half.zero: x rounded to the nearest whole number (or multiple of step), a half towards 0

Calls: [`__CORE__.round_half`](#__CORE__.round_half), [`__CORE__.stepped`](#__CORE__.stepped), [`if`](#if), [`is_missing`](#is_missing)

<a id="__CORE__.scan_n"></a>
### `__CORE__.scan_n(L, f, @a[...1])` (__CORE__)

scan(L, f, @a) with an f that reads \_n

Calls: [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.pure_n`](#__CORE__.pure_n), [`__CORE__.walked`](#__CORE__.walked), [`and`](#and), [`for`](#for), [`if`](#if)

<a id="__CORE__.select_n"></a>
### `__CORE__.select_n(L, f)` (__CORE__)

select(L, f) with an f that reads \_n

Calls: [`__CORE__.packed`](#__CORE__.packed), [`__CORE__.walked`](#__CORE__.walked), [`and`](#and), [`if`](#if), [`is_defined`](#is_defined), [`use`](#use)

<a id="__CORE__.sep_checked"></a>
### `__CORE__.sep_checked(what, p)` (__CORE__)

p as a handle's separator: a str that is not empty, or a template, a regex or a t{…}, which may match empty (re"(?m)\^"): no item is ever empty, a match where an item starts is not taken

Calls: [`__CORE__.kind`](#__CORE__.kind), [`and`](#and), [`error`](#error), [`if`](#if)

<a id="__CORE__.seq"></a>
### `__CORE__.seq(x)` (__CORE__)

the elements of a str or a \[byte\] as a list (spec §7a.1), the items of a value of a new type that is walked, else x

Calls: [`__CORE__.kind`](#__CORE__.kind), [`if`](#if), [`or`](#or)

<a id="__CORE__.settable"></a>
### `__CORE__.settable(x)` (__CORE__)

x of x.\[name: v\] where its kind is known at run time only: a record or a list; any other value has no part to set

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.kind`](#__CORE__.kind), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.sha256"></a>
### `__CORE__.sha256(x)` (__CORE__)

hash.sha256: the SHA-256 (FIPS 180-4) of the str x (its UTF-8 bytes) or of the bytes x, its 32 bytes, the runtime's own (the module hash, use(hash))

<a id="__CORE__.sint_max"></a>
### `__CORE__.sint_max(@v[1...])` (__CORE__)

sint.max: the greatest of v (or of the one list v) cast to sint, max(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`max`](#max), [`sint`](#sint)

<a id="__CORE__.sint_min"></a>
### `__CORE__.sint_min(@v[1...])` (__CORE__)

sint.min: the least of v (or of the one list v) cast to sint, min(sint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`min`](#min), [`sint`](#sint)

<a id="__CORE__.sint_prod"></a>
### `__CORE__.sint_prod(L, @f[...1])` (__CORE__)

sint.prod: the product of the list L cast to sint, prod(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`prod`](#prod), [`sint`](#sint)

<a id="__CORE__.sint_sort"></a>
### `__CORE__.sint_sort(L, @f[...1])` (__CORE__)

sint.sort: the list L cast to sint, sorted as sort sorts, sort(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sint`](#sint), [`sort`](#sort)

<a id="__CORE__.sint_sum"></a>
### `__CORE__.sint_sum(L, @f[...1])` (__CORE__)

sint.sum: the sum of the list L cast to sint, sum(sint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sint`](#sint), [`sum`](#sum)

<a id="__CORE__.slice"></a>
### `__CORE__.slice(op, v, a, b, x)` (__CORE__)

v with v\[a..b\] replaced by x, a list as v is (spec §5)

Calls: [`__CORE__.as_part`](#__CORE__.as_part), [`__CORE__.part`](#__CORE__.part), [`__CORE__.slice_why`](#__CORE__.slice_why), [`__CORE__.value_why`](#__CORE__.value_why), [`error`](#error), [`if`](#if)

<a id="__CORE__.slice_why"></a>
### `__CORE__.slice_why(op, v, a, b)` (__CORE__)

why v\[a..b\] is no slice of v, or ""

Calls: [`if`](#if), [`or`](#or), [`str`](#str)

<a id="__CORE__.slices"></a>
### `__CORE__.slices(op, v, a, b, c, d, x, y)` (__CORE__)

v with v\[a..b\] and v\[c..d\] replaced by x and y, both on v as it is

Calls: [`__CORE__.as_part`](#__CORE__.as_part), [`__CORE__.part`](#__CORE__.part), [`__CORE__.slices_why`](#__CORE__.slices_why), [`__CORE__.value_why`](#__CORE__.value_why), [`error`](#error), [`if`](#if)

<a id="__CORE__.slices_why"></a>
### `__CORE__.slices_why(op, v, a, b, c, d)` (__CORE__)

why v\[a..b\] and v\[c..d\] are no two slices of v, or ""

Calls: [`__CORE__.slice_why`](#__CORE__.slice_why), [`and`](#and), [`if`](#if), [`str`](#str)

<a id="__CORE__.slot"></a>
### `__CORE__.slot(ty, x, v)` (__CORE__)

a slot of the type ty as a message names it: Pct(150), Pct p= 150

Calls: [`if`](#if), [`split`](#split)

<a id="__CORE__.sort_done"></a>
### `__CORE__.sort_done(b, s)` (__CORE__)

what the sort s of a stream gives where b came in place of items: at the end of the stream (eod) its list, else b, an error

Calls: [`guard`](#guard), [`if`](#if)

<a id="__CORE__.sort_le"></a>
### `__CORE__.sort_le(op, a, b, r)` (__CORE__)

whether a goes before b, by r, what the comparison of a and b gave; op() the call as a message shows it

Calls: [`__CORE__.kind`](#__CORE__.kind), [`__CORE__.not_number`](#__CORE__.not_number), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.sort_size"></a>
### `__CORE__.sort_size(uint size)` (__CORE__)

the n of sort.\[size: n\], at most how many

Calls: [`error`](#error), [`if`](#if)

<a id="__CORE__.sort_ties"></a>
### `__CORE__.sort_ties(bool tie, int column= 0, turns= "")` (__CORE__)

what sort.\[tie: yes, tie.column: k\] says: "=" where those that equal the last one stay too, and in which columns of by: 0 all, k the first k, -k all but the last k; behind the "=" the directions (\>) and (\<): "!" the one key downward, "\>" or "\<" for each key of a list

Calls: [`if`](#if)

<a id="__CORE__.sort_with"></a>
### `__CORE__.sort_with(L, n, t, @f[...1])` (__CORE__)

sort with options, sort.\[by: f, size: n, tie: yes, tie.column: k\](L): L by f\[0\] of each element, computed once, by the element where none is given; n the most it keeps (False: all), t \[yes, k\]; L a handle: its items, only those kept in memory

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.h_all`](#__CORE__.h_all), [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.next_items`](#__CORE__.next_items), [`__CORE__.packed`](#__CORE__.packed), [`__CORE__.seq`](#__CORE__.seq), [`__CORE__.sort_done`](#__CORE__.sort_done), [`and`](#and), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined), [`while`](#while)

<a id="__CORE__.sorted"></a>
### `__CORE__.sorted(L, le)` (__CORE__)

merge sort; the halves and the merge are built by \~=, so that an index into them is not computed again

Calls: [`__CORE__.merged`](#__CORE__.merged), [`for`](#for), [`if`](#if)

<a id="__CORE__.sorted_cmp"></a>
### `__CORE__.sorted_cmp(L, le, @f[...1])` (__CORE__)

L sorted at once (\_\_CORE\_\_.sort\_cmp), in sort's own order, null first and oo last, an element in another state the result, or by f\[0\], called once per comparison; where a comparison by f fails or gives no number, by le one pair at a time, which gives what the first failed comparison gives

Calls: [`__CORE__.sorted`](#__CORE__.sorted), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.split"></a>
### `__CORE__.split(s, sep)` (__CORE__)

split(s, sep) where the compiler does not know sep to be a str or a length: with a template, the pieces between its matches and each match's groups or fields between them, a group that took no part null; an empty match at the start or at the end gives no empty piece there (Go's rule)

```
? split("a1b22c", re"(\d+)")
> ["a","1","b","22","c"]
```

Calls: [`if`](#if)

<a id="__CORE__.srat_max"></a>
### `__CORE__.srat_max(@v[1...])` (__CORE__)

srat.max: the greatest of v (or of the one list v) cast to srat, max(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`max`](#max), [`srat`](#srat)

<a id="__CORE__.srat_min"></a>
### `__CORE__.srat_min(@v[1...])` (__CORE__)

srat.min: the least of v (or of the one list v) cast to srat, min(srat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`min`](#min), [`srat`](#srat)

<a id="__CORE__.srat_prod"></a>
### `__CORE__.srat_prod(L, @f[...1])` (__CORE__)

srat.prod: the product of the list L cast to srat, prod(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`prod`](#prod), [`srat`](#srat)

<a id="__CORE__.srat_sort"></a>
### `__CORE__.srat_sort(L, @f[...1])` (__CORE__)

srat.sort: the list L cast to srat, sorted as sort sorts, sort(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sort`](#sort), [`srat`](#srat)

<a id="__CORE__.srat_sum"></a>
### `__CORE__.srat_sum(L, @f[...1])` (__CORE__)

srat.sum: the sum of the list L cast to srat, sum(srat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`srat`](#srat), [`sum`](#sum)

<a id="__CORE__.std_handle"></a>
### `__CORE__.std_handle(id, r)` (__CORE__)

a standard handle: \_\_CORE\_\_.handle(id) with what the host told at start (r: \_\_CORE\_\_.std\_info's \[missing, tty, buffering\]); the host's buffering is its .\[buffer.mode:\].v

Calls: [`__CORE__.handle`](#__CORE__.handle)

<a id="__CORE__.stepped"></a>
### `__CORE__.stepped(name, g, x, s)` (__CORE__)

g, a rounding to a whole number, of the number x, the call name(x); with a step s\[0\], the multiple of the step that g picks, g(x / s\[0\]) \* s\[0\]: a negative step gives the same multiples, a step of 0 is an error; the result then has the type of x, a real a real (a whole x with a step that is not whole gives a rational)

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.no_number`](#__CORE__.no_number), [`__CORE__.not_number`](#__CORE__.not_number), [`abs`](#abs), [`and`](#and), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined), [`return`](#return), [`srat`](#srat), [`urat`](#urat)

<a id="__CORE__.str__print"></a>
### `__CORE__.str__print(@v)` (__CORE__)

str.\_print, the memory handle's print: the texts of v joined, what print writes (spec §7a.1)

Calls: [`__CORE__.texts`](#__CORE__.texts)

<a id="__CORE__.str__say"></a>
### `__CORE__.str__say(@v)` (__CORE__)

str.\_say, the memory handle's say: the texts of v joined and a newline, what say writes

Calls: [`__CORE__.texts`](#__CORE__.texts)

<a id="__CORE__.str_case"></a>
### `__CORE__.str_case(t, c)` (__CORE__)

str.\[case: c\](t) where the case c is known at run time only

Calls: [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.str_case_first"></a>
### `__CORE__.str_case_first(t, c)` (__CORE__)

str.\[case.first: c\](t) where c is known at run time only

Calls: [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.str_chomp"></a>
### `__CORE__.str_chomp(str s)` (__CORE__)

str.chomp: s without the line end it ends in, if any: an LF, or a CR LF, which is one grapheme cluster (never a grapheme cut in two); nothing else taken off

```
? [str.chomp("one\n"), str.chomp("two"), str.chomp("three\r\n"), str.chomp("\n\n")]
> ["one","two","three","\u{0a}"]
```

Calls: [`__CORE__.no_eol`](#__CORE__.no_eol)

<a id="__CORE__.str_contains"></a>
### `__CORE__.str_contains(str s, str t)` (__CORE__)

str.contains: whether s holds t, as str.index finds it

```
? [str.contains("banana", "nan"), str.contains("banana", "nab")]
> [True,False]
```

<a id="__CORE__.str_form"></a>
### `__CORE__.str_form(t, f)` (__CORE__)

str.\[form: f\]: the text t in the normal form f of Unicode, a name chosen when the program runs

Calls: [`NF1C`](#NF1C), [`NFC`](#NFC), [`NFD`](#NFD), [`NFKC`](#NFKC), [`NFKD`](#NFKD), [`error`](#error), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.str_index"></a>
### `__CORE__.str_index(str s, str t)` (__CORE__)

str.index: the position of the first t in s, counted in characters as str.substr counts them, a match being whole characters each == its own (canonically equivalent); null when s has none

```
? [str.index("banana", "na"), str.index("banana", ""), str.index("banana", "x")]
> [2,0,null]
```

Calls: [`if`](#if)

<a id="__CORE__.str_is_cased"></a>
### `__CORE__.str_is_cased(str s)` (__CORE__)

str.is\_cased: whether case mapping changes s: it is not both its own lower and its own upper case

Calls: [`and`](#and)

<a id="__CORE__.str_is_lowercase"></a>
### `__CORE__.str_is_lowercase(str s)` (__CORE__)

str.is\_lowercase: whether s is its own lower case, str.\[case: lower\](s)

<a id="__CORE__.str_is_uppercase"></a>
### `__CORE__.str_is_uppercase(str s)` (__CORE__)

str.is\_uppercase: whether s is its own upper case, str.\[case: upper\](s)

<a id="__CORE__.str_lower"></a>
### `__CORE__.str_lower(str s)` (__CORE__)

str.lower: s in lower case, str.\[case: lower\](s); of a \[byte\] the letters A to Z only

```
? [lower("ÀB Σ"), lower(b"AB\x{c0}")]
> ["àb σ",b"ab\x{c0}"]
```

<a id="__CORE__.str_splitw"></a>
### `__CORE__.str_splitw(str s)` (__CORE__)

str.splitw: the parts of s between White\_Space characters (a line end one of them), none empty; a common helper beside str.split(s), the characters, and str.split(s, sep)

```
? [str.splitw("  one\ttwo  three "), str.splitw("1 2\n")]
> [["one","two","three"], ["1","2"]]
```

<a id="__CORE__.str_substr"></a>
### `__CORE__.str_substr(s, num i, num @n[...1])` (__CORE__)

str.substr, Perl's rules: i \< 0 from the end; n clamped

Calls: [`__CORE__.call`](#__CORE__.call), [`error`](#error), [`grapheme`](#grapheme), [`if`](#if), [`nat`](#nat), [`or`](#or), [`str`](#str)

<a id="__CORE__.str_upper"></a>
### `__CORE__.str_upper(str s)` (__CORE__)

str.upper: s in upper case, str.\[case: upper\](s); of a \[byte\] the letters a to z only

```
? [upper("àb ß"), upper(b"ab\x{e0}")]
> ["ÀB SS",b"AB\x{e0}"]
```

<a id="__CORE__.sum_n"></a>
### `__CORE__.sum_n(L, f)` (__CORE__)

sum(L, f) with an f that reads \_n

Calls: [`__CORE__.apply_n`](#__CORE__.apply_n), [`sum`](#sum)

<a id="__CORE__.task_after"></a>
### `__CORE__.task_after(h, k, o, rv, mx)` (__CORE__)

a task's hooks after its kth try, o: \[ok, value or message, again by retry: alone\]: after\_result or after\_fail, before\_retry when it goes again, after\_end when not; whether it goes again, or a hook's error

Calls: [`__CORE__.task_again`](#__CORE__.task_again), [`__CORE__.task_hook`](#__CORE__.task_hook), [`and`](#and), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.task_again"></a>
### `__CORE__.task_again(d, auto, k, rv, mx)` (__CORE__)

whether a task goes again after its kth try: no after a stop: or a refused retry:, a retry: asked within retry: (else the setting retry.max), else auto, what retry: alone says

Calls: [`if`](#if)

<a id="__CORE__.task_before"></a>
### `__CORE__.task_before(h, k)` (__CORE__)

a task's hooks before its kth try: before\_start, asked before each try; then after\_start, and after\_retry from the second; True to run it, False when the start is refused (\[start: False\]: that try's soft failure, \[task.refused\]), or a hook's error

Calls: [`__CORE__.task_hook`](#__CORE__.task_hook), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.task_fd"></a>
### `__CORE__.task_fd(k)` (__CORE__)

a descriptor of a task's fd: list as a value: null for nothing (k 0), else the handle of the host's number k - 1

Calls: [`__CORE__.handle`](#__CORE__.handle), [`if`](#if)

<a id="__CORE__.task_fds"></a>
### `__CORE__.task_fds(L)` (__CORE__)

a task's fd: list as the host takes it: 0 where it is null, each other element as it is (an error stays one); what is no list as it is, which the host refuses

Calls: [`if`](#if), [`is_defined`](#is_defined), [`or`](#or)

<a id="__CORE__.task_given"></a>
### `__CORE__.task_given(ids)` (__CORE__)

what a task's function receives: fd, its descriptors by number (ids: \[the starter's ends, the task's, the task's token and 0, 1, 2\]); the empty record without one

Calls: [`__CORE__.task_fd`](#__CORE__.task_fd), [`if`](#if)

<a id="__CORE__.task_hook"></a>
### `__CORE__.task_hook(h, name, k, w)` (__CORE__)

a hook point of a task: h's hook name, when given, called with the moment \[hook:, try:, value: or message:\]; its record (or \[hook\_error: message\]) goes on the stack, which after\_hook (h's, given the default as its second argument, or the default) works through one record at a time, then once more with \[final: True\] (a record it gives then is the next round's); exit: carried out here; value: the decision \[start, retry, stop\], retry 0 not asked, 1 asked, 2 refused; a hook\_error: left in it the error that ends the task

Calls: [`__CORE__.as_record`](#__CORE__.as_record), [`__CORE__.has_name`](#__CORE__.has_name), [`__CORE__.named_last`](#__CORE__.named_last), [`error`](#error), [`exit`](#exit), [`if`](#if), [`while`](#while)

<a id="__CORE__.task_record"></a>
### `__CORE__.task_record(t, ids)` (__CORE__)

a task with pipes made at its start: the task t, which await takes from the record, and fd, the starter's ends by number, null where no pipe was made (its parts names, so the record is made whole and await sees the task in it); t itself without a pipe

Calls: [`__CORE__.task_fd`](#__CORE__.task_fd), [`if`](#if)

<a id="__CORE__.task_refused"></a>
### `__CORE__.task_refused()` (__CORE__)

a try whose start its before\_start hook refused (\[start: False\]): a soft failure

Calls: [`error`](#error)

<a id="__CORE__.task_vals"></a>
### `__CORE__.task_vals(l)` (__CORE__)

the parts of a task-record as .\_task gives them: each part is kept as a function of no parameter, called where the part is read

<a id="__CORE__.text_options"></a>
### `__CORE__.text_options(sep, around, quoted)` (__CORE__)

the record of the options sep, around and quoted, without those not given (null)

Calls: [`if`](#if)

<a id="__CORE__.texts"></a>
### `__CORE__.texts(v)` (__CORE__)

the texts of the elements of the list v joined; v is one argument, so an element in a state is that element's alone: an oo is written oo

Calls: [`for`](#for), [`if`](#if)

<a id="__CORE__.texts_by"></a>
### `__CORE__.texts_by(v, o, one, faced)` (__CORE__)

the text say writes of the arguments v with the options o, sep, around and quoted: of one argument, a list or a record, sep stands between its items and around about them; of several between those; faced as in \_\_CORE\_\_.texts\_faced

Calls: [`__CORE__.has_name`](#__CORE__.has_name), [`if`](#if)

<a id="__CORE__.texts_faced"></a>
### `__CORE__.texts_faced(v)` (__CORE__)

\_\_CORE\_\_.texts with an element in a bad state of a list in v written as its state in place

Calls: [`for`](#for), [`if`](#if)

<a id="__CORE__.total"></a>
### `__CORE__.total(name, g, a, L, f)` (__CORE__)

sum and prod: g over the elements of L (f\[0\] of each), from a

Calls: [`__CORE__.call`](#__CORE__.call), [`__CORE__.fold`](#__CORE__.fold), [`__CORE__.mapped`](#__CORE__.mapped), [`__CORE__.never_ends`](#__CORE__.never_ends), [`__CORE__.no_number`](#__CORE__.no_number), [`__CORE__.not_number`](#__CORE__.not_number), [`__CORE__.seq`](#__CORE__.seq), [`__CORE__.total_walk`](#__CORE__.total_walk), [`and`](#and), [`error`](#error), [`guard`](#guard), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.total_walk"></a>
### `__CORE__.total_walk(g, a, v)` (__CORE__)

g over the elements of v, from the first (a only for an empty list: an amount of a currency meets no plain 0); an error at an element that is no number, which \_\_CORE\_\_.total then names

Calls: [`__CORE__.not_number`](#__CORE__.not_number), [`error`](#error), [`for`](#for), [`if`](#if)

<a id="__CORE__.transpose"></a>
### `__CORE__.transpose(M)` (__CORE__)

M\\

Calls: [`__CORE__.transposed`](#__CORE__.transposed)

<a id="__CORE__.transposed"></a>
### `__CORE__.transposed(op, M)` (__CORE__)

a row (a flat list) a column, a column a row, a matrix its transpose

Calls: [`__CORE__.walked`](#__CORE__.walked), [`error`](#error), [`if`](#if)

<a id="__CORE__.typed_rest"></a>
### `__CORE__.typed_rest(f, v)` (__CORE__)

the arguments v of a typed rest parameter (sint @v), each cast by f; the first that fails is the result

Calls: [`for`](#for), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or)

<a id="__CORE__.uint_max"></a>
### `__CORE__.uint_max(@v[1...])` (__CORE__)

uint.max: the greatest of v (or of the one list v) cast to uint, max(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`max`](#max), [`uint`](#uint)

<a id="__CORE__.uint_min"></a>
### `__CORE__.uint_min(@v[1...])` (__CORE__)

uint.min: the least of v (or of the one list v) cast to uint, min(uint(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`min`](#min), [`uint`](#uint)

<a id="__CORE__.uint_prod"></a>
### `__CORE__.uint_prod(L, @f[...1])` (__CORE__)

uint.prod: the product of the list L cast to uint, prod(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`prod`](#prod), [`uint`](#uint)

<a id="__CORE__.uint_sort"></a>
### `__CORE__.uint_sort(L, @f[...1])` (__CORE__)

uint.sort: the list L cast to uint, sorted as sort sorts, sort(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sort`](#sort), [`uint`](#uint)

<a id="__CORE__.uint_sum"></a>
### `__CORE__.uint_sum(L, @f[...1])` (__CORE__)

uint.sum: the sum of the list L cast to uint, sum(uint(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sum`](#sum), [`uint`](#uint)

<a id="__CORE__.unicode_of"></a>
### `__CORE__.unicode_of(x)` (__CORE__)

unicode(c): what Unicode says of the code point c, from UnicodeData.txt: a record \[name:, category:, decomposition:, tag:\], the name ("" for a control, a private use, a surrogate or an unassigned code point; an ideograph and a Hangul syllable by the rules NR1 and NR2), the General\_Category by its short name (Lu, Ll … Cn), the decomposition one level deep, a list of codepoints, and its tag (none, canonical, compat, font, noBreak, initial, medial, final, isolated, circle, super, sub, vertical, wide, narrow, small, square, fraction); the other way, of a name (or of such a record) the code point it names

```
? unicode(\x{FB01})
> [name:"LATIN SMALL LIGATURE FI",category:"Ll",decomposition:[\x{66},\x{69}],tag:"compat"]
```

Calls: [`and`](#and), [`error`](#error), [`floor`](#floor), [`guard`](#guard), [`if`](#if), [`or`](#or)

<a id="__CORE__.urat_max"></a>
### `__CORE__.urat_max(@v[1...])` (__CORE__)

urat.max: the greatest of v (or of the one list v) cast to urat, max(urat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`max`](#max), [`urat`](#urat)

<a id="__CORE__.urat_min"></a>
### `__CORE__.urat_min(@v[1...])` (__CORE__)

urat.min: the least of v (or of the one list v) cast to urat, min(urat(if(1 == \#v, v\[0\], v))) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`if`](#if), [`min`](#min), [`urat`](#urat)

<a id="__CORE__.urat_prod"></a>
### `__CORE__.urat_prod(L, @f[...1])` (__CORE__)

urat.prod: the product of the list L cast to urat, prod(urat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`prod`](#prod), [`urat`](#urat)

<a id="__CORE__.urat_sort"></a>
### `__CORE__.urat_sort(L, @f[...1])` (__CORE__)

urat.sort: the list L cast to urat, sorted as sort sorts, sort(urat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sort`](#sort), [`urat`](#urat)

<a id="__CORE__.urat_sum"></a>
### `__CORE__.urat_sum(L, @f[...1])` (__CORE__)

urat.sum: the sum of the list L cast to urat, sum(urat(L), @f) (spec §7a.1: T.f(x) is f(T(x)))

Calls: [`sum`](#sum), [`urat`](#urat)

<a id="__CORE__.value_why"></a>
### `__CORE__.value_why(op, v, a, b, x)` (__CORE__)

why x cannot replace the slice a..b of v, or ""

Calls: [`if`](#if), [`str`](#str)

<a id="__CORE__.values"></a>
### `__CORE__.values(x)` (__CORE__)

\[value\](x), the elements of x without their keys

<a id="__CORE__.wait_time"></a>
### `__CORE__.wait_time(what, t)` (__CORE__)

the timeout t of a wait or a read as the host takes it: oo, for ever, is the host's own -1 (oo is a state and no argument of a host call); a program's -1 is refused as every number below 0 is

Calls: [`__CORE__.kind`](#__CORE__.kind), [`error`](#error), [`if`](#if), [`or`](#or)

<a id="__CORE__.walked"></a>
### `__CORE__.walked(name, L)` (__CORE__)

L, refused when it is a handle: a handle is a stream of its items, no list, so apply, fold, scan, select and transpose do not walk its record; its part handle\_id looked up by name, which walks no lazy list

Calls: [`__CORE__.seq`](#__CORE__.seq), [`and`](#and), [`error`](#error), [`guard`](#guard), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.warned"></a>
### `__CORE__.warned(v)` (__CORE__)

warn(…), a line on standard error as a logger writes one, whatever its level: the time, warn, the place, the text; its value the last of v

Calls: [`__CORE__.log_line`](#__CORE__.log_line), [`__CORE__.log_words`](#__CORE__.log_words), [`if`](#if), [`is_defined`](#is_defined)

<a id="__CORE__.with_fs_write"></a>
### `__CORE__.with_fs_write(path, x, mode= "replace", permission= null)` (__CORE__)

fs.write with its options as parameters

Calls: [`if`](#if)

<a id="__CORE__.with_join"></a>
### `__CORE__.with_join(L, sep= "", around= null, quoted= null)` (__CORE__)

join with its options as parameters

Calls: [`__CORE__.text_options`](#__CORE__.text_options), [`and`](#and), [`if`](#if)

<a id="__CORE__.with_open"></a>
### `__CORE__.with_open(path, mode= "read", permission= null)` (__CORE__)

open with its options as parameters

Calls: [`if`](#if)

<a id="__CORE__.with_print"></a>
### `__CORE__.with_print(@v, sep= "", around= null, quoted= null)` (__CORE__)

print with its options as parameters

Calls: [`__CORE__.out_by`](#__CORE__.out_by), [`__CORE__.text_options`](#__CORE__.text_options)

<a id="__CORE__.with_say"></a>
### `__CORE__.with_say(@v, sep= "", around= null, quoted= null)` (__CORE__)

say with its options as parameters, for a configuration, my(row= say.\[sep: "; "\])

Calls: [`__CORE__.out_by`](#__CORE__.out_by), [`__CORE__.text_options`](#__CORE__.text_options)

<a id="__CORE__.with_sort"></a>
### `__CORE__.with_sort(L, by= null, size= null, tie= null, tie__column= null, by__turn= "")` (__CORE__)

sort with its options as parameters, for a configuration, my(top= sort.\[by: -\_1\]); by\_\_turn the directions of the keys of by:

Calls: [`__CORE__.sort_size`](#__CORE__.sort_size), [`__CORE__.sort_ties`](#__CORE__.sort_ties), [`and`](#and), [`error`](#error), [`if`](#if), [`ifnull`](#ifnull), [`or`](#or)

<a id="__CORE__.with_str"></a>
### `__CORE__.with_str(@v, sep= null, case= null, case__first= null, form= null)` (__CORE__)

str with its options as parameters: the texts of the values, sep between them, in the case and the normal form

Calls: [`__CORE__.lists`](#__CORE__.lists), [`__CORE__.str_case`](#__CORE__.str_case), [`__CORE__.str_case_first`](#__CORE__.str_case_first), [`__CORE__.str_form`](#__CORE__.str_form), [`and`](#and), [`error`](#error), [`if`](#if), [`ifnull`](#ifnull), [`or`](#or), [`str`](#str)

<a id="__CORE__.with_unpack"></a>
### `__CORE__.with_unpack(s, t, stats= False)` (__CORE__)

unpack with its option as a parameter

Calls: [`if`](#if), [`unpack`](#unpack)

<a id="__CORE__.write_on"></a>
### `__CORE__.write_on(id, w)` (__CORE__)

what a write to the stream id gave, w: where it stopped for children past their timeout, \[children:, written:, left:\], their before\_stop, then the rest written; the bytes written in all

Calls: [`__CORE__.children_stop`](#__CORE__.children_stop), [`if`](#if), [`is_defined`](#is_defined)

<a id="__REPL__"></a>
### `__REPL__` (__REPL__)

the REPL's own functions, which read, run and show a line; a program does not call them

<a id="__REPL__.chomp"></a>
### `__REPL__.chomp(s)` (__REPL__)

a line without its line feed

Calls: [`split`](#split)

<a id="__REPL__.fix"></a>
### `__REPL__.fix(t, n)` (__REPL__)

the tree with % and %` … numbered: n values so far

Calls: [`and`](#and), [`if`](#if)

<a id="__REPL__.line"></a>
### `__REPL__.line(tree, env, values, silent= False)` (__REPL__)

the tree compiled after the startup module and the bindings env, run with the REPL's values: \[value, env2, void\], void True for a line ending in a void form (say(x)); silent, whether the line ends in a ;, so that its value goes nowhere

<a id="__REPL__.mark"></a>
### `__REPL__.mark(mark, k, on)` (__REPL__)

the mark of value k: %N the number (none with the numbers off), %% a %

Calls: [`if`](#if), [`split`](#split), [`str`](#str)

<a id="__REPL__.run"></a>
### `__REPL__.run(prompt, mark, cont, indent, short)` (__REPL__)

the REPL (spec §4a): entries read until the input ends or \\q, each value shown after the mark; a whole number \>= short as its shortest perfect power found cheaply

Calls: [`__REPL__.chomp`](#__REPL__.chomp), [`__REPL__.fix`](#__REPL__.fix), [`__REPL__.line`](#__REPL__.line), [`__REPL__.mark`](#__REPL__.mark), [`__REPL__.silent`](#__REPL__.silent), [`and`](#and), [`for`](#for), [`if`](#if), [`is_defined`](#is_defined), [`or`](#or), [`while`](#while)

<a id="__REPL__.silent"></a>
### `__REPL__.silent(s)` (__REPL__)

an entry ending in ';' shows no value

Calls: [`and`](#and), [`or`](#or), [`while`](#while)

<a id="csv.check"></a>
### `csv.check(op, sep)` (csv)

the separator sep checked for the function op: one character, not ", CR or LF

Calls: [`error`](#error), [`grapheme`](#grapheme), [`if`](#if), [`or`](#or)

<a id="csv.parts"></a>
### `csv.parts(s, sep)` (csv)

the str s cut at each separator, quote and line end, as bytes: these and what stands between them, in order

Calls: [`for`](#for), [`if`](#if), [`split`](#split)

<a id="format.fmt_conv"></a>
### `format.fmt_conv(cv)` (format)

\[the template's text, the value as the tree takes it\]

Calls: [`and`](#and), [`error`](#error), [`format.fmt_limits`](#format.fmt_limits), [`format.fmt_mark`](#format.fmt_mark), [`format.fmt_plain`](#format.fmt_plain), [`format.fmt_signed`](#format.fmt_signed), [`format.fmt_text`](#format.fmt_text), [`format.fmt_type`](#format.fmt_type), [`format.fmt_vector`](#format.fmt_vector), [`if`](#if), [`or`](#or), [`str`](#str), [`sum`](#sum)

<a id="format.fmt_count"></a>
### `format.fmt_count(code, n)` (format)

code with at least n digits

Calls: [`if`](#if), [`str`](#str)

<a id="format.fmt_den"></a>
### `format.fmt_den(q)` (format)

the denominator of the rational q, the last of its convergents' denominators, by floor

alone, so that the core runs it

Calls: [`floor`](#floor), [`if`](#if), [`while`](#while)

<a id="format.fmt_digits"></a>
### `format.fmt_digits(c)` (format)

the code of an unsigned conversion, or null

Calls: [`if`](#if)

<a id="format.fmt_digits_of"></a>
### `format.fmt_digits_of(n, j)` (format)

the whole number n \>= 0 in j digits, zeros before it

Calls: [`if`](#if)

<a id="format.fmt_exact"></a>
### `format.fmt_exact(x)` (format)

a real with a decimal text as the exact rational it is; another number, a

surd among them, as is; a native whole number, u8(200), as the int it is

Calls: [`and`](#and), [`grapheme`](#grapheme), [`guard`](#guard), [`if`](#if), [`int`](#int), [`srat`](#srat)

<a id="format.fmt_exp10"></a>
### `format.fmt_exp10(a)` (format)

e with 10\^e \<= a \< 10\^(e + 1), a \> 0

Calls: [`if`](#if), [`sint`](#sint), [`while`](#while)

<a id="format.fmt_frac"></a>
### `format.fmt_frac(m, k, keep)` (format)

%g's fraction: m in k digits, its zeros at the end gone unless keep

Calls: [`and`](#and), [`if`](#if), [`pack`](#pack), [`while`](#while)

<a id="format.fmt_fraction"></a>
### `format.fmt_fraction(x)` (format)

%\#/s, the fraction form of a rational: numerator / denominator, a whole

number as its digits  ? \[f"%\#/s".(0.25), f"%\#/s".(-1/7), f"%\#/s".(5)\]  \> \["1/4","-1/7","5"\]

Calls: [`format.fmt_den`](#format.fmt_den), [`if`](#if), [`srat`](#srat), [`str`](#str)

<a id="format.fmt_index"></a>
### `format.fmt_index(i)` (format)

a field's index as written, its subscripts too: 1\[0\]\[2\]$

Calls: [`str`](#str)

<a id="format.fmt_is_number"></a>
### `format.fmt_is_number(x)` (format)

until the type pass; a value of a new type, which takes no operator, is none

Calls: [`__CORE__.kind`](#__CORE__.kind), [`and`](#and), [`guard`](#guard), [`is_defined`](#is_defined)

<a id="format.fmt_limits"></a>
### `format.fmt_limits(cv, prec)` (format)

a width and a precision at most 2\^31 - 1, printf's limit: never a wrap, an abort or a padding past what a process holds

Calls: [`and`](#and), [`error`](#error), [`format.fmt_text`](#format.fmt_text), [`if`](#if)

<a id="format.fmt_mark"></a>
### `format.fmt_mark(cv)` (format)

the mark of a form between \# and s, "()" or "/", or ""

Calls: [`str`](#str)

<a id="format.fmt_none_of"></a>
### `format.fmt_none_of(code)` (format)

digits that write no digit for 0 (a precision of 0, as C)

<a id="format.fmt_percent"></a>
### `format.fmt_percent(cv)` (format)

%3%: a % in its width, a literal; it takes no value

Calls: [`format.fmt_limits`](#format.fmt_limits), [`if`](#if), [`max`](#max), [`pack`](#pack), [`str`](#str)

<a id="format.fmt_pieces"></a>
### `format.fmt_pieces(s)` (format)

the parts and, for each, how the tree takes its value (none: \[\])

Calls: [`for`](#for), [`format.fmt_conv`](#format.fmt_conv), [`format.fmt_mark`](#format.fmt_mark), [`format.fmt_percent`](#format.fmt_percent), [`if`](#if), [`pack`](#pack), [`str`](#str), [`template`](#template), [`unpack`](#unpack)

<a id="format.fmt_plain"></a>
### `format.fmt_plain(cv, f, c, prec, left, sharp)` (format)

%s %c %u %x %X %o %b %B: \[text, value\]

Calls: [`and`](#and), [`format.fmt_count`](#format.fmt_count), [`format.fmt_digits`](#format.fmt_digits), [`format.fmt_exact`](#format.fmt_exact), [`format.fmt_fraction`](#format.fmt_fraction), [`format.fmt_mark`](#format.fmt_mark), [`format.fmt_none_of`](#format.fmt_none_of), [`format.fmt_prefix`](#format.fmt_prefix), [`format.fmt_repeating`](#format.fmt_repeating), [`if`](#if), [`max`](#max), [`or`](#or), [`str`](#str)

<a id="format.fmt_prefix"></a>
### `format.fmt_prefix(c)` (format)

what the \# flag puts before a value that is not 0

Calls: [`if`](#if)

<a id="format.fmt_rational"></a>
### `format.fmt_rational(x)` (format)

whether the number x is rational, by the text the writer gives it (digits, a

sign, a point, a fraction, a power); a real that is none (sqrt(2)) has a name in it

Calls: [`grapheme`](#grapheme)

<a id="format.fmt_repeating"></a>
### `format.fmt_repeating(x)` (format)

%\#()s, the repeating decimal form of a rational: the exact decimal

where one exists, else the digits that repeat in parentheses  ? \[f"%\#()s".(5/6), f"%\#()s".(1/4), f"%\#()s".(-1/7)\]  \> \["0.8(3)","0.25","-0.(142857)"\]

Calls: [`format.fmt_den`](#format.fmt_den), [`format.fmt_digits_of`](#format.fmt_digits_of), [`if`](#if), [`max`](#max), [`srat`](#srat), [`while`](#while)

<a id="format.fmt_round"></a>
### `format.fmt_round(q)` (format)

the nearest whole number of q \>= 0, ties to even (C's printf)

Calls: [`and`](#and), [`if`](#if), [`or`](#or)

<a id="format.fmt_signed"></a>
### `format.fmt_signed(cv, f, c, prec, left, sharp)` (format)

%d %i %f %F %e %E %g %G: \[text, value\]

Calls: [`and`](#and), [`format.fmt_exact`](#format.fmt_exact), [`format.fmt_exp10`](#format.fmt_exp10), [`format.fmt_frac`](#format.fmt_frac), [`format.fmt_none_of`](#format.fmt_none_of), [`format.fmt_round`](#format.fmt_round), [`if`](#if), [`max`](#max), [`or`](#or), [`pack`](#pack), [`sint`](#sint), [`str`](#str)

<a id="format.fmt_text"></a>
### `format.fmt_text(cv)` (format)

the conversion as written, its size letters too

Calls: [`format.fmt_index`](#format.fmt_index), [`format.fmt_mark`](#format.fmt_mark), [`str`](#str)

<a id="format.fmt_type"></a>
### `format.fmt_type(cv, f, prec, left)` (format)

%T, the name of the value's type as rud1 writes it (uint, str, list, ccy.EUR), with a width and - as %s; no precision, no other flag

Calls: [`error`](#error), [`format.fmt_plain`](#format.fmt_plain), [`format.fmt_text`](#format.fmt_text), [`grapheme`](#grapheme), [`if`](#if)

<a id="format.fmt_unindex"></a>
### `format.fmt_unindex(s, v)` (format)

the format with each field's index %N$ taken out and the values in the fields' order, a value as often as its fields take it; a field past the values, fields with and without an index together: an error each; a value no field takes is none

Calls: [`error`](#error), [`for`](#for), [`format.fmt_index`](#format.fmt_index), [`format.fmt_mark`](#format.fmt_mark), [`format.fmt_text`](#format.fmt_text), [`if`](#if), [`or`](#or), [`pack`](#pack), [`str`](#str), [`sum`](#sum), [`unpack`](#unpack)

<a id="format.fmt_unstar"></a>
### `format.fmt_unstar(s, v)` (format)

the format with each \* replaced by its value, and the other values

Calls: [`and`](#and), [`error`](#error), [`for`](#for), [`format.fmt_exact`](#format.fmt_exact), [`format.fmt_index`](#format.fmt_index), [`format.fmt_is_number`](#format.fmt_is_number), [`if`](#if), [`or`](#or), [`pack`](#pack), [`str`](#str), [`sum`](#sum), [`unpack`](#unpack)

<a id="format.fmt_vector"></a>
### `format.fmt_vector(cv, c)` (format)

%vd and its kin: the ordinals of the characters, joined by "."

Calls: [`codepoint`](#codepoint), [`format.fmt_digits`](#format.fmt_digits), [`if`](#if), [`or`](#or), [`pack`](#pack), [`str`](#str), [`template`](#template)

<a id="fs.tree.tree_below"></a>
### `fs.tree.tree_below(d)` (fs.tree)

the paths below the folder d, a folder before what it holds

Calls: [`for`](#for), [`fs.tree.tree_join`](#fs.tree.tree_join), [`fs.tree.tree_kind`](#fs.tree.tree_kind), [`if`](#if)

<a id="fs.tree.tree_join"></a>
### `fs.tree.tree_join(d, x)` (fs.tree)

the path of x in the folder d; "" is the folder the process works in

Calls: [`grapheme`](#grapheme), [`if`](#if)

<a id="fs.tree.tree_kind"></a>
### `fs.tree.tree_kind(p)` (fs.tree)

what p is, a link itself ("link"), not what it names

<a id="fs.tree.tree_part_re"></a>
### `fs.tree.tree_part_re(part)` (fs.tree)

the regex of one part of a pattern, a name of a folder: \* any characters, ?

one, \[…\] one of a set (\[!…\] one not in it), the rest as written

Calls: [`and`](#and), [`bool`](#bool), [`error`](#error), [`for`](#for), [`fs.tree.tree_set_re`](#fs.tree.tree_set_re), [`grapheme`](#grapheme), [`if`](#if), [`match`](#match), [`regex`](#regex)

<a id="fs.tree.tree_runs"></a>
### `fs.tree.tree_runs(p)` (fs.tree)

whether p is a file this process may run (access(2) with X\_OK: its owner,

its group and the rest as the system reads them)

Calls: [`and`](#and)

<a id="fs.tree.tree_set_re"></a>
### `fs.tree.tree_set_re(cs)` (fs.tree)

the regex class of the text cs that a pattern has between \[ and \]: a-f a range, ! first none of

them, any other character itself

Calls: [`subst`](#subst)

<a id="fs.tree.tree_shown"></a>
### `fs.tree.tree_shown(d)` (fs.tree)

the paths below the folder d a \*\* names: none below a name with a dot first

Calls: [`for`](#for), [`fs.tree.tree_join`](#fs.tree.tree_join), [`fs.tree.tree_kind`](#fs.tree.tree_kind), [`if`](#if), [`not`](#not)

<a id="html.attribute"></a>
### `html.attribute(t, n, v, bool ink)` (html)

the attribute n of the element t with the value v: of the standard's, its value by its kind, or one of your own (data-…)

Calls: [`and`](#and), [`error`](#error), [`guard`](#guard), [`html.html`](#html.html), [`html.in_value`](#html.in_value), [`html.is_own`](#html.is_own), [`html.no_attribute`](#html.no_attribute), [`html.str`](#html.str), [`if`](#if), [`or`](#or), [`url`](#url)

<a id="html.element"></a>
### `html.element(r, bool ink)` (html)

the element that the record r is: its tag, its attributes, its parts; see in\_text for ink

Calls: [`and`](#and), [`error`](#error), [`for`](#for), [`guard`](#guard), [`html.attribute`](#html.attribute), [`html.in_text`](#html.in_text), [`html.str`](#html.str), [`if`](#if), [`not`](#not)

<a id="html.escaped"></a>
### `html.escaped(x, record become)` (html)

the text of x, a value of a place (that of a number or an url too), with each key of

become changed into its value; refused when it holds a 0 byte. The bytes are read, not the characters: a mark behind a quote, "\\"\\u{301}", makes one character of the two, and a browser still ends the value at the quote

Calls: [`bool`](#bool), [`error`](#error), [`html.str`](#html.str), [`if`](#if), [`match`](#match), [`subst`](#subst)

<a id="html.in_text"></a>
### `html.in_text(html h, bool ink)` (html)

the place between tags: an html rendered, the parts of a list one after the other, a record with a tag: an element,

another value's text with & and \< escaped; ink False: only checked, nothing written (an html was checked when it was made)

Calls: [`if`](#if)

<a id="html.in_value"></a>
### `html.in_value(x, bool ink)` (html)

the place of an attribute's value in double quotes: the text of the value (an html rendered) with & \< " ' escaped

Calls: [`html.escaped`](#html.escaped), [`if`](#if)

<a id="html.is_own"></a>
### `html.is_own(n)` (html)

whether n is the name of an attribute of your own: data- and then a..z, 0..9 or -; nothing can be escaped in a name

Calls: [`bool`](#bool), [`match`](#match)

<a id="html.no_attribute"></a>
### `html.no_attribute(n)` (html)

why n is no name of an attribute

Calls: [`if`](#if)

<a id="reference.cut"></a>
### `reference.cut(s, a, b)` (reference)

the elements of s, a str, a \[byte\] or a list, from place a up to, not with, place b

Calls: [`if`](#if)

<a id="sql.delimited"></a>
### `sql.delimited(sql.script s)` (sql)

the text of s for the mysql program

Calls: [`split`](#split), [`sql.statement`](#sql.statement), [`sql.str`](#sql.str), [`while`](#while)

<a id="sql.form"></a>
### `sql.form(sql q, [any] vs)` (sql)

the statement of x and the values vs: a sql as it is (with no more values), a text with its values, a list of parts (with no values of its own)

Calls: [`error`](#error), [`if`](#if)

<a id="sql.made"></a>
### `sql.made(ps, vs)` (sql)

the statement of the parts ps, each a text or a name, and the values vs, one for each ? of its texts; a text that holds a 0 byte refused

Calls: [`bool`](#bool), [`error`](#error), [`if`](#if), [`match`](#match), [`sql.places`](#sql.places), [`sql.sql`](#sql.sql), [`sql.str`](#sql.str), [`sum`](#sum)

<a id="sql.named"></a>
### `sql.named(s)` (sql)

the name s in "…", each " doubled; no name, or one that holds a 0 byte, refused. The bytes are read, not the

characters: a mark behind a quote makes one character of the two, and a database still ends the name at the quote

Calls: [`bool`](#bool), [`error`](#error), [`if`](#if), [`match`](#match), [`sql.str`](#sql.str), [`subst`](#subst)

<a id="sql.part"></a>
### `sql.part(str t)` (sql)

a part of a statement, as its parts and its values: a text, a name (sql.table, sql.column) or a sql; any other refused

<a id="sql.places"></a>
### `sql.places(s)` (sql)

the number of ? in the text s, each one a place of a value

Calls: [`split`](#split)

<a id="sql.statement"></a>
### `sql.statement(sql q)` (sql)

the text of q, a statement of a script; one with values refused: the mysql program sends none

Calls: [`error`](#error), [`if`](#if), [`sql.str`](#sql.str)

<a id="url.asked"></a>
### `url.asked(s)` (url)

the record of the names and values the query s gives, a=1&b=2, in its order, a name as often as it stands there

Calls: [`for`](#for), [`if`](#if), [`url.cut`](#url.cut), [`url.pieces`](#url.pieces)

<a id="url.cut"></a>
### `url.cut(s, t)` (url)

\[the part of s before the first t, the rest after it\] in a list, \[s\] when s has no t

Calls: [`if`](#if), [`url.pieces`](#url.pieces)

<a id="url.enc"></a>
### `url.enc(s, ok)` (url)

the str s, each character of it not in the str ok nor unreserved as its bytes (UTF-8), each %XX

Calls: [`and`](#and), [`grapheme`](#grapheme), [`if`](#if), [`uint`](#uint)

<a id="url.encoded"></a>
### `url.encoded(url u)` (url)

the text of the url u, each part encoded for its place, inside-out

Calls: [`__CORE__.key_of`](#__CORE__.key_of), [`and`](#and), [`if`](#if), [`split`](#split), [`url.enc`](#url.enc)

<a id="url.opening"></a>
### `url.opening(s)` (url)

\[the scheme lowercased, the rest\] of s when s starts with one (a letter, then letters, digits, + - .), else \["", s\]

Calls: [`and`](#and), [`grapheme`](#grapheme), [`if`](#if), [`not`](#not), [`or`](#or), [`url.cut`](#url.cut)

<a id="url.pieces"></a>
### `url.pieces(s, t)` (url)

s cut at each t, looked for among the bytes, as a browser does: a `:` or `&` with a combining mark behind it ends a part too

Calls: [`split`](#split), [`url.str`](#url.str)

<a id="url.text"></a>
### `url.text(x)` (url)

x as a part's text: of a number too

Calls: [`error`](#error), [`ifnull`](#ifnull), [`url.str`](#url.str)

<a id="url.trimmed"></a>
### `url.trimmed(s)` (url)

s as a browser reads an address: tabs and line breaks dropped, the controls and spaces at both ends trimmed

Calls: [`codepoint`](#codepoint), [`grapheme`](#grapheme), [`if`](#if), [`not`](#not), [`or`](#or)

# Rules

<small>(v0.5.80bd; released: 0.5.80az)</small>

rud1 rests on a small number of rules. Learn these and you can guess the rest. Where a guess goes wrong there is an exception, and those stand below, every one we know of. Each example is run when this page is made; a ○ marks what is to come.

Three words you will meet: a *slot* is a place with a type, as a parameter or a name declared with one; a *cast* makes a value of another type, `str(42)`; a *handle* is an open file or stream.

## The rules

| Rule | Example | Gives |
|---|---|---|
| Numbers are exact | `0.1 + 0.2 == 0.3` | `True` |
| Rounding is written, never done for you | `round(123.456, 0.01)` | `123.46` |
| Places in a list count from 0 | `[5, 6, 7][0]` | `5` |
| A record is a list: a number is a place, and a colon says that it is a name | `my(r= [host: "a.org", port: 80]); [r[0], r[port:].v]` | `[host:"a.org",80]` |
| A name may stand twice in a record | `[tag: "red", tag: "blue"][tag:].v` | `["red","blue"]` |
| An assignment doesn't guess which of the two you mean | `my.mut(r= [tag: "red", tag: "blue"]); r[tag:]= "green"; r` | an error |
| A text counts what a reader sees as one character | `#"é"` | `1` |
| The value worked on comes first | `join(["a", "b"], ", ")` | `a, b` |
| Everything gives a value | `my(b= if(#sys.arg, 1, 2)); b` | `2` |
| A name is bound once | `my(x= 3); x= 4` | an error |
| One that may change says so | `my.mut(x= 3); x= 4; x` | `4` |
| Values don't change, names do | `my.mut(L= [1, 2]); my(old= L); L[0]= 9; [old, L]` | `[[1,2], [9,2]]` |
| A name of rud1 keeps its meaning, no program gives it another | `my(max= 3); max` | an error |
| A word as `if` or `while` is no name for anything | `my(while= 3); while` | an error |
| What you bind, you read | `my(a= 1); say(2)` | an error |
| Nothing is dropped in silence | `[1, 2]; 3` | an error |
| What fails is an error, never a made-up value | `nat("x")` | an error |
| You say what comes in its place | `guard(nat("x"), 0)` | `0` |
| What the compiler can see, it tells before the run | `1/0` | an error |
| `null` means there is nothing there | `max([])` | `null` |
| You can't compute with `null` | `null + 1` | an error |
| A slot with a type casts by itself, where nothing can fail | `my(n= 42); my(str s= n); s` | `42` |
| An operator never casts | `"a" ~ 3` | an error |
| An operator on a list works on each item | `[1, 2] + 1` | `[2,3]` |
| Two lists are not paired by place, two records are added by name | `my(L= [1, 2], M= [3, 4]); L + M` | an error |
| Options stand before the call, by name | `round.[step: 0.01](1.239)` | `1.24` |
| Without the call they make a function that is set so | `my(top= sort.[by: -_1, size: 2]); top([1, 3, 2])` | `[3,2]` |
| A format is called with what goes into its fields | `my(row= f"%3d %s"); row(7, "swans")` | `  7 swans` |
| `_1` is an argument of the function around it, `_2` the next | `fold([1, 2, 3], _1 + _2, 0)` | `6` |
| `_n` counts the items of a walk | `[[_n, _1] \|["a", "b"]]` | `[[1,"a"], [2,"b"]]` |
| A function has a case for each type, and for each number of arguments | `my(area(rat side)= side^2, area(rat width, rat height)= width * height); [area(3), area(3, 4)]` | `[9,12]` |
| A type of your own is walked as a list is, once it says how many and which | `type road= new [song: [str]]; my(#_(road r)= #r[song:].v, _[_](road r, nat n)= r[song:].v[n]); [#x \|x <- road([song: ["Come", "Sun"]])]` | `[4,3]` |
| A type of your own has parts it works out when asked | `type pace= new [m: nat, s: nat]; .pace. { speed= _1[m:].v / _1[s:].v }; pace([m: 100, s: 8]).speed` | `12.5` |
| One `match`: the place says what it gives, a yes or no, or what the parts in ( ) took | `my([name, port]= match("web 80", re"^(\w+)\ (\d+)$")); say(name, " at ", port)` | `web at 80` |
| Nothing is written to disk until you ask for it | `rud1 -w=1 program.rud` | it writes |

## The exceptions

Exceptions put people off, so we want them gone by version 2.0.0. These are left.

| # | The rule | The exception | Example | Gives |
|---|---|---|---|---|
| 1 | A slot casts by itself where nothing can fail | a list never goes into a text | `my(L= ["a"]); my(str s= L); s` | an error |
| 2 | A slot casts a name | but no literal; a number in the slot of another number is fine | `my(str s= 42); s` | an error |
| 3 | `x.f()` is `f(x)` | but only `f(x)` casts | `my(greet(str name)= "Hi " ~ name); my(n= 42); n.greet()` | an error |
| 4 | An effect inside a list is an error | but not where the list is a statement of its own | `my(L= [say(_1) \|[1, 2]]); L` | an error |
| 5 | A value that goes nowhere is an error | but `sort(L);` writes back to an `L` that may change | `my.mut(L= [3, 1]); sort(L); L` | `[1,3]` |
| 6 | A type can be narrowed by a pattern ○ | but only a text | `type word= str {re"^\S+$"};` | ○ |
| 7 | A name without a value yet can't be used | but you can ask whether it has one | `my.mut(nat n); if(#sys.arg, n= 1); is_defined(n)` | `False` |
| 8 | A `nat` below 0 is an error where it turns up | but the written numbers of a sum are added first | `my(a= 3); a - 5 + 4` | `2` |
| 9 | A sign works on any value | but `(>)`, for downward, stands only before a key of `sort` | `sort.[by: (>)_1](["b", "a", "c"])` | `["c","b","a"]` |
| 10 | An argument is any expression | but the key of `mark.[once: True]` is a text as written | `my(mine= "K"); 0 == mark.[once: True](mine)` | an error |
| 11 | The first value of a name that may change sets its type | but `null` and the empty list set none | `my.mut(n= null); n= "a"; n` | `a` |
| 12 | A value never changes | but a handle and a random source move on when they are used | `my(dice= [1 .. 6]._random(seed: 1)); dice._shift(2) == dice._shift(2)` | `False` |
| 13 | An operator works on each item of a list | but only of the list on its left ○ | `[1, 2] * 10` | `[10,20]` |
| 14 | The names of an enum are known where its type is asked for | but `True` and `False` are known everywhere, and the name of an html element in any record with a `tag:` | `type port= u16 [http: 80]; http` | an error |
| 15 | An operator never casts | but `!x` takes anything a condition takes | `[!"", !"a"]` | `[True,False]` |
| 16 | A jump counts blocks | but `next()` counts loops | `for(x <- [1, 2, 3], { if(2 == x, next()); say(x) });` | `1 3` |
| 17 | A name is bound once | but at the prompt of the REPL you may bind it again | `my(a= 1)`, and on a next line `my(a= 2)` | 2 is what `a` is now |
| 18 | An index below 0 is an error | but a written `-1` is the last item | `[3, 5, 8][-1]` | `8` |
| 19 | A function with more than one case never casts | but a whole number goes into a case for fractions | `my(half(rat q)= q / 2, half(str s)= s[<(#s // 2)]); half(3)` | `1.5` |
| 20 | A cast only changes the form of a value | but the cast of an open file reads from it, so a second one gives the next line | `my(str a= h); my(str b= h);` | two lines |
| 21 | A method works on a value | but of `._guard` and `._while` what stands before the dot is code, done later or more than once | `nat("x")._guard(0)` | `0` |

# Learn rud1, step 3: hello

<small>(v0.5.80bc; released: 0.5.80az)</small>

The shortest program is a one-liner. `-e` runs the code given on the command line:

```
$ rud1 -e 'say("hello, world")'
```

Output:

```text
hello, world
```

The same as a file. A file of rud1 ends in `.rud`:

`hello.rud`:

```
my(name= "world");
say("hello, " ~ name);
```

```
$ rud1 hello.rud
```

Output:

```text
hello, world
```

`my` binds a name to a value, once: a name does not change unless it is declared with
`my.mut`. `~` joins two texts. Each statement ends in `;`.

What happens with a mistake? A slip in a name is found before anything runs:

`oops.rud`:

```
my(greeting= "hello");
say("world");
say(greting);
```

```
$ rud1 oops.rud
```

Output:

```text
oops.rud:3:5 error undeclared 'greting'
```

The message says where (line 3, column 5: the name as it was mistyped) and why. The status is 1. No line
of the program ran: not even "world" was written.

Some names are taken. rud1 has a function `max`, so no program gives that name to something else, and who reads
`max` anywhere knows what it is:

`taken.rud`:

```
my(max= 3);
say(max);
```

```
$ rud1 taken.rud
```

Output:

```text
taken.rud:1:4 error 'max' is a function of rud1, max(…): choose another name
```

Another name is soon found: `top`, `limit`, `most`. As a key a name is always free: `[max: 3]`.

Next: [step 4, a first real script](rud1_learn_filter.md).

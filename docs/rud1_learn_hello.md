# Learn rud1, step 3: hello

<small>(v0.5.80ad; released: 0.4.0)</small>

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

What happens with a mistake? A name read before it has a value is found before anything runs:

`oops.rud`:

```
my(greeting);
say(greeting);
```

```
$ rud1 oops.rud
```

Output:

```text
oops.rud:2:5 error 'greeting' is read before any value: my(greeting) gives it none (definite assignment), write my(greeting= …)
```

The message says where (line 2, column 5: the `greeting` that is read), why, and what to
write instead. The status is 1. No line of the program ran.

Next: [step 4, a first real script](rud1_learn_filter.html).

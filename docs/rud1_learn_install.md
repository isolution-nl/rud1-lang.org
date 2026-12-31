# Learn rud1, step 2: install

<small>(v0.5.80at; released: 0.4.0)</small>

With Homebrew, on macOS and Linux:

```
brew install isolution-nl/rud1/rud1
```

Linux without Homebrew (aarch64, x86_64; the binaries are static, so any distribution does):

```
V=0.4.0 A=$(uname -m | sed s/aarch64/arm64/)
N=rud1-$V-linux-$A
U=https://github.com/isolution-nl/rud1-lang.org/releases/download/v$V
curl -LO $U/$N.tar.gz
tar -xzf $N.tar.gz && export PATH="$PWD/$N/bin:$PATH"
```

From source: trud1, the C++ runtime, wants CMake, Ninja, a C++ compiler, Boost and libedit.

```
git clone https://github.com/isolution-nl/rud1-lang.org.git && cd rud1-lang.org
cmake -S Cpp/trud1 -B Cpp/trud1/build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build Cpp/trud1/build
export PATH="$PWD/Cpp/trud1/build:$PATH"
```

The blocks above are not run when this page is made: they fetch and build, which takes
minutes. Every block from here on is run when the page is made, and shows what came out.

Then ask rud1 who it is:

```
$ rud1 --version
```

Output:

```text
rud1 0.5.80 (c9dbc33+dirty, lib sha256 fe3ef549ccdaede92399185fe2a4b1bc498511b61a8ab8a86951631c04233826)
```

`rud1` alone starts the REPL; `man rud1` has every option. A release's archives and how to
check them are on the [front page](index.html#install).

Next: [step 3, hello](rud1_learn_hello.html).

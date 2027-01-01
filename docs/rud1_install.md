# Install rud1

<small>(v0.5.80ax; released: 0.4.0)</small>

With Homebrew, on macOS and Linux:

```
brew install isolution-nl/rud1/rud1
```

Then ask rud1 who it is (your numbers are those of the release you have):

```
$ rud1 --version
```

Output:

```text
rud1 0.5.80 (489a3dc, lib sha256 c27227d10a4da49da37858dacf41785ce9499d1f690bc39b30cff1824cd8cb12)
```

`rud1` alone starts the REPL; `man rud1` has every option, and `man rud1intro` the introduction. For Windows: to come.

These pages show rud1 as it will be in the next release. Some of their examples, those on the front page
too, need that one: the release of today stops at them with an error.

Learning rud1 in four steps? This was the second. Next: [step 3, hello](rud1_learn_hello.md).

## Without Homebrew

On Linux (aarch64, x86_64; the binaries are static, so any distribution does):

```
V=0.4.0 A=$(uname -m | sed s/aarch64/arm64/)
N=rud1-$V-linux-$A
U=https://github.com/isolution-nl/rud1-lang.org/releases/download/v$V
curl -LO $U/$N.tar.gz
tar -xzf $N.tar.gz && export PATH="$PWD/$N/bin:$PATH"
```

On macOS the archive is `darwin-arm64`. It is not notarized, so macOS refuses a copy that a browser
downloaded until its quarantine mark goes: by `xattr -dr com.apple.quarantine rud1-*-darwin-arm64` or,
after the first refusal, by "Open Anyway" in System Settings › Privacy & Security.

`rud1` reads its library from `share/rud1/lib/` beside its `bin/`, so keep the two together; `trud1`
has the library built in.

## Check a download

Homebrew checks its download itself. For an archive you fetched by hand, a release holds `SHA256SUMS`
and its signature `SHA256SUMS.minisig2`. The key is
[`minisign.pub`](https://github.com/isolution-nl/rud1-lang.org/blob/main/minisign.pub) (SLH-DSA, key ID
`967FFCB00A00A9D2`); [minisign](https://jedisct1.github.io/minisign/) 2.0 or later reads it. In the
folder with the downloads:

```
minisign -V -p minisign.pub -m SHA256SUMS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

The first says that the list of sums is ours, the second that your archive is the one on the list.

## A known fault

In [0.4.0](https://github.com/isolution-nl/rud1-lang.org/releases/tag/v0.4.0), mended in the next
release: its modules `html` and `sql` write a double quote unescaped when a combining mark follows
it. With that version, let no text from outside into an html attribute or an sql name.

Of the blocks on this page `rud1 --version` is run when the page is made. The others are not: they fetch a release, or need its files.

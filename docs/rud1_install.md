# Install rud1

<small>(v0.5.80bb; released: 0.5.80az)</small>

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
rud1 0.5.80 (46663e3, lib sha256 e0406fef7b216e265e5896412266900fb218b7db8e7ffedfb2db277bfd0e3a9e)
```

`rud1` alone starts the REPL; `man rud1` has every option, and `man rud1intro` the introduction. For Windows: to come.

`brew upgrade` brings each new version, those between two releases too, which these pages show: their
middle number is odd. To stay with 0.4, and get only what is mended in it:

```
brew install isolution-nl/rud1/rud1@0.4
```

If you have `rud1` already, do `brew uninstall rud1` first. Or keep the version you have, whatever it is, with
`brew pin rud1`.

Learning rud1 in four steps? This was the second. Next: [step 3, hello](rud1_learn_hello.md).

## Without Homebrew

On Linux (aarch64, x86_64; the binaries are static, so any distribution does):

```
V=0.5.80az A=$(uname -m | sed s/aarch64/arm64/)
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

In [0.4.0](https://github.com/isolution-nl/rud1-lang.org/releases/tag/v0.4.0), mended since: its modules
`html` and `sql` write a double quote unescaped when a combining mark follows it. With that version, let
no text from outside into an html attribute or an sql name.

Of the blocks on this page `rud1 --version` is run when the page is made. The others are not: they fetch a release, or need its files.

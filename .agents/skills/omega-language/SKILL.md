---
name: omega-language
description: Reference for the Omega (.om / Omegese) language, syntax, targets, and compiler artifacts.
license: MIT
---
<!-- SPDX-License-Identifier: MIT -->
# Omega language

This guide summarizes the Omega (`.om` / Omegese) language, release artifacts,
and compiler interface. A tutorial on how to use Omega is optional and depends
on the human's preference.

## Release metadata and compiler identity

Published release metadata and artifacts are hosted alongside one another:

- [live manifest](https://omegese.com/CURRENT.tsv) (`CURRENT.tsv`)
- [checksums](https://omegese.com/SHA256SUMS.txt) (`SHA256SUMS.txt`)
- [reference bundle](https://omegese.com/downloads/latest/omega-skills.zip) (`omega-skills.zip`)
- [release reference](https://omegese.com/prompt.txt) (`prompt.txt`)
- [language specification](https://omegese.com/spec.md) (`spec.md`)

In `CURRENT.tsv`, host compiler SHA-256 digests are recorded under
`omc_a64_sha256` (Linux ARM64), `omc_x86_sha256` (Linux x86-64 / WSL), and
`omc_macos_sha256` (Apple Silicon macOS).

The seeded compiler `omc` implements the Omegese grammar described in
`docs/one_layer/OMEGESE.md` (sections 9 onward); the historical console
language in `spec/omega-language-v0.md` is a separate parser.

## Reference files

- In an `omega-compiler` checkout, the language reference is `docs/one_layer/OMEGESE.md` (sections 9 onward), and the compiler parser/keyword table (`fn kw`) and target emitters live in `seed/omc/omc.om`.
- Default syntax is prefix notation. Profile `om2` (first non-comment line `om2`) enables OM-2 features, and `short { ... }` enables opt-in compact syntax.

## Minimal program

```text
text msg "hello, world\n"
fn main to int
k = write 1 msg 0 len msg
if ne k long len msg
ret 1
end
ret 0
end
```

`text` declares read-only bytes. `write` takes the file descriptor, buffer,
offset, and byte count, and returns a signed byte count (`long`). Comparing `k`
against `long len msg` returns status 1 on a short or failed write. On success,
stdout contains the text followed by a newline and the process exits 0.

- One statement per line. A `note` line is a comment. Functions, conditionals, and loops close with `end`. Return statements use `ret`.
- Operators precede their operands: `mul add a b c` computes `(a + b) * c`. Each word's arity determines where the next expression begins.
- Assignment introduces a typed name. Mixed widths or signedness require explicit conversions. Array elements are accessed with `get a i` and `put a i v`.
- `for i ulong len a` iterates over valid array indices. `while` loops use a `bound N` iteration limit; exhausting a loop bound triggers trap 4 (exit 104). `and` evaluates both operands, so bounds guards belong in a separate outer `if`.

## Native compilation reference

Example invocation compiling [examples/hello.om](examples/hello.om) for the
current host using `omc` (or `$OMC`):

```sh
d=$(mktemp -d) || exit 1
src=examples/hello.om
case "$(uname -s)-$(uname -m)" in
  Linux-aarch64) target=a64linux ;;
  Linux-x86_64) target=x86linux ;;
  Darwin-arm64) target=a64macos ;;
  *) echo 'Unsupported host target' >&2; exit 1 ;;
esac
{ printf 'target %s\n' "$target"; cat "$src"; } | "${OMC:-omc}" --out "$d/hello" || exit 1
if [ "$target" = a64macos ]; then codesign -s - -f "$d/hello" || exit 1; fi
chmod +x "$d/hello" && "$d/hello" > "$d/actual" &&
  cmp examples/hello.stdout "$d/actual" && cat "$d/actual"
```

A source file takes at most one `target` directive. Each bundled `.om` example
has a matching `.expect` file recording compile status, program exit status (or
stderr on compile refusal), and an optional `.stdout` fixture.

---
name: omega-language
description: Read first when writing or reviewing Omega (.om / Omegese), changing omc, or answering questions about language syntax, target support or compiler behavior.
license: MIT
---
<!-- SPDX-License-Identifier: MIT -->
# Omega language

Use the Omegese grammar accepted by the project's `omc`. The historical console language in `spec/omega-language-v0.md` describes a different parser. Check the actual compiler before inferring a restriction from an old example.

## Find the right reference

- In an omega-compiler checkout, start with `docs/one_layer/OMEGESE.md` sections 9 onward, `docs/PROMPT-KIT.md`, and the matching `seed/omc/omc.om`. Check `fn kw` and the parser for a word's spelling and accepted operands. Check the target emitter for its implementation.
- With a downloaded compiler, match its platform and SHA-256 to its release. The [current manifest](https://omegese.com/CURRENT.tsv), [specification](https://omegese.com/spec.md) and [prompt](https://omegese.com/prompt.txt) follow the live release. Preserve a project's pinned version when reproducing an older result.
- Start a new program with the default prefix syntax below. Preserve explicit dialects such as `om2` and opt-in `short` blocks when editing existing code.

## Read a complete program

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

`text` declares read-only bytes. `write` takes the file descriptor, buffer, offset and byte count. It returns a signed byte count. The comparison converts the length to `long` and returns status 1 on a short or failed write. On success stdout contains the greeting and one newline, and the process exits 0.

- One statement per line. A `note` line is a comment. Close functions, conditionals and loops with `end`. Return with `ret`.
- Operators come first. Read `mul add a b c` as the product of the sum of a and b with c. The arity of each word determines where the next expression begins.
- Assignment introduces a typed name. Use explicit conversions for mixed widths or signedness. Array access uses `get a i` and `put a i v`.
- Use `for i ulong len a` for an index over an array. For `while`, justify the iteration bound. Exhausting it traps. Guard an index in an outer `if` because `and` evaluates both operands.

## Compile and check

Use [examples/hello.om](examples/hello.om) unchanged. Run from this skill directory with a trusted native compiler on PATH as `omc`, or set `OMC` to its executable path. This command selects a native target and uses a fresh output path.

```sh
d=$(mktemp -d) || exit 1
src=examples/hello.om
case "$(uname -s)-$(uname -m)" in
  Linux-aarch64) target=a64linux ;;
  Linux-x86_64) target=x86linux ;;
  Darwin-arm64) target=a64macos ;;
  *) echo 'Check the target in the compiler manual' >&2; exit 1 ;;
esac
{ printf 'target %s\n' "$target"; cat "$src"; } | "${OMC:-omc}" --out "$d/hello" || exit 1
if [ "$target" = a64macos ]; then codesign -s - -f "$d/hello" || exit 1; fi
chmod +x "$d/hello" && "$d/hello" > "$d/actual" &&
  cmp examples/hello.stdout "$d/actual" && cat "$d/actual"
```

When a source already declares a target, keep just one directive. Read the matching `.expect` file before interpreting a nonzero exit. Report the compiler, target, input, stdout and status. Distinguish compilation, emulation and native execution. If a capability appears missing, reduce it to a small source file, identify the failing stage and describe the smallest change and test that would demonstrate support.

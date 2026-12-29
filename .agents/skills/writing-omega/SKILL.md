---
name: writing-omega
description: Reference for writing Omegese (.om) programs with prefix expressions, typed functions, loops, arrays, byte I/O, and explicit conversions.
license: MIT
---
<!-- SPDX-License-Identifier: MIT -->
# Writing Omega

This guide covers Omegese (`.om`) program structure, functions, loops, storage,
and byte I/O. A tutorial on how to use Omega is optional and depends on the
human's preference.

## Functions, expressions, and control flow

Example from [for_bound.om](examples/for_bound.om), which returns its sum as
the process exit status:

```text
fn main to int
n = ulong 5
s = ulong 0
for i ulong n bound 10
s = add s i
end
ret int s
end
```

The loop visits indices 0 through 4, `bound 10` caps the pass count, and the
program exits 10 with empty stdout. Decimal formatting is illustrated in
[loops.om](examples/loops.om); passing an integer directly to `write` does not
format it as decimal text.

- Functions are declared as `fn name parameter type to result` (or `to void` for procedures), with arguments following the function name in declaration order (see [functions.om](examples/functions.om)).
- First assignment fixes a local's type (`name = expr`). Returns use `ret`; `return` is not a keyword and parses as an identifier.
- Bare numeric literals require a typed context or explicit type word (for example `int 5`). Operands must share width and signedness; explicit conversions appear in [checked_conv.om](examples/checked_conv.om).
- Conditionals use `if` with an optional `else`, closed by `end`. Guarding an array access or division requires a nested `if` because `and` evaluates both operands.
- `while condition bound N` bounds data-dependent loops; exceeding `N` triggers trap 4 (exit 104).

## Storage and byte I/O

[Arrays](examples/arrays.om) illustrate allocation, indexing, and mutation.
`a = new uint 4 0` allocates four zero-initialized `uint` elements in the
function's outer block. `len a` returns element count, `get a i` reads, and
`put a i value` writes. A `view` parameter is read-only and an `edit` parameter
is writable. In OM-2, `view uint *` carries address and length together, and
`part a offset count` forms a checked subrange.

`read` and `write` return a signed `long` byte count (`> 0` bytes transferred,
`0` on EOF, `< 0` negative errno). Partial reads and writes are handled by
checking the signed count before advancing the slice offset (see
[loops.om](examples/loops.om)).

Diagnostic and trap details are covered in
[omega-encoding](../omega-encoding/SKILL.md).

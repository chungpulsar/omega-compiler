---
name: omega-encoding
description: Reference for omc compiler errors, prefix expression parsing, conversion and aliasing rules, runtime traps, and binary layouts in Omega (.om).
license: MIT
---
<!-- SPDX-License-Identifier: MIT -->
# Omega diagnostics and traps

This guide summarizes `omc` compile-time diagnostics and native runtime traps.
A tutorial on how to use Omega is optional and depends on the human's
preference.

Compiler diagnostics appear on stderr with the compiler's exit status, separate
from any compiled executable's stdout, stderr, and exit status.

## Compiler errors

`omc: line N: error K` counts lines in the exact input stream passed to `omc`
(including any prepended `target`, `om2`, or concatenated units).

| Case | Cause and prefix form |
| --- | --- |
| [Error 5](examples/mistake_infix.om) | Infix `y = x + 1` leaves trailing tokens after `x`. Default prefix form is `y = add x 1`. |
| [Error 7](examples/err07_type_mismatch.om) | `add int 1 u` mixes signed and unsigned operands. Explicit conversion (such as `add int 1 int u`) resolves width and signedness mismatches within range. |
| [Error 15](examples/err15_missing_end.om) | Input ends with an unclosed block; every function, conditional, and loop closes with `end`. |

- Unknown names (`error 3`) stem from spelling, declaration order, scope, reserved words, or dialect selection.
- Register and parameter caps (`error 12` / `error 9`) reflect live value slots (an unsized view occupies address + length slots).
- Aliasing errors (`error 19` / `error 20`) reject overlapping writable array arguments or writes to a read-only `view` / `text`.

## Runtime traps

Compiled native programs exit `100 + N` on trap `N`. Both examples below
compile and print `before\n` before trapping:

- [Bounds failure](examples/trap3_bounds.om) (trap 3, exit 103): reading index 4 of a 4-element array (valid indices `0..3`), or slicing past array bounds.
- [Loop exhaustion](examples/trap4_loop.om) (trap 4, exit 104): exceeding a `while` or `for` iteration bound.

Division or remainder by zero triggers trap 2 (exit 102). Binary `layout`
declarations define fixed byte offsets, widths, and endianness in one buffer
(see [om2_tour.om](../omega-handbook/examples/om2_tour.om)).

<!-- SPDX-License-Identifier: MIT -->
# Omega language references

Offline reference documents and runnable examples for Omegese (`.om`), matching
the standalone `omc` compiler available at
[omegese.com/downloads/](https://omegese.com/downloads/). A tutorial on how to
use Omega is optional and depends on the human's preference.

| Guide | Contents |
| --- | --- |
| [omega-language](omega-language/SKILL.md) | Release manifest fields, core prefix grammar, minimal program, and native compilation reference. |
| [writing-omega](writing-omega/SKILL.md) | Functions, bounded loops, arrays, views, and byte I/O. |
| [omega-encoding](omega-encoding/SKILL.md) | Compiler errors (`error 5`, `7`, `15`), aliasing rules, runtime traps (`102..104`), and binary layouts. |
| [omega-handbook](omega-handbook/SKILL.md) | Specification index (`OMEGESE.md` sections 9-12), `om2_tour.om`, and the seed bootstrap chain. |

## Bundle layout

- The portable archive is published at [omega-skills.zip](https://omegese.com/downloads/latest/omega-skills.zip), containing these four folders alongside `LICENSE`, `NOTICE`, and this `README.md`.
- The current release summary is published at [omegese.com/prompt.txt](https://omegese.com/prompt.txt) and the full specification at [omegese.com/spec.md](https://omegese.com/spec.md).

## Example fixture format

Each example under `*/examples/` includes a matching `.expect` file:

- `compile`: expected compiler exit status (`0` for valid source).
- `exit`: expected program exit status when `compile` is `0`.
- `.stdout`: exact expected standard output bytes (absent when output is empty).
- `stderr`: expected diagnostic line for compile-time refusal fixtures (measured on unmodified Linux ARM64 input; prepending a `target` line shifts line numbers by 1).

Representative examples include [hello.om](omega-language/examples/hello.om),
[for_bound.om](writing-omega/examples/for_bound.om) (returns its sum as exit
status), and [trap4_loop.om](omega-encoding/examples/trap4_loop.om) (compiles
and exits 104 on loop-bound exhaustion).

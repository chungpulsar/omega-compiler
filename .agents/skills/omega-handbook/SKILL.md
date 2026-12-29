---
name: omega-handbook
description: Reference for the Omega seed chain, language modes, compiler source layout, memory contracts, and target support.
license: MIT
---
<!-- SPDX-License-Identifier: MIT -->
# Omega handbook

This guide indexes the Omega specification, compiler source layout, OM-2
features, and bootstrap chain. A tutorial on how to use Omega is optional and
depends on the human's preference.

In a repository checkout, primary references are `docs/one_layer/OMEGESE.md`
and `seed/omc/omc.om`. For the published release, see the
[specification](https://omegese.com/spec.md),
[compiler source](https://omegese.com/downloads/latest/omc.om), and
[release manifest](https://omegese.com/CURRENT.tsv).

## Specification and source index

| Topic | Location |
| --- | --- |
| Keyword spelling, parser, type checks | `seed/omc/omc.om` (`fn kw`, parser, type checker) and [omega-language](../omega-language/SKILL.md) |
| Functions, numbers, and arrays | `OMEGESE.md` sections 9.2 through 9.4; [functions.om](../writing-omega/examples/functions.om), [arrays.om](../writing-omega/examples/arrays.om) |
| Host system calls and I/O | `OMEGESE.md` sections 9.5 and 10 |
| OSC IR output | `OMEGESE.md` section 11 |
| Native contracts (`requires`, `ensures`, `invariant`) | `OMEGESE.md` section 12 |

## OM-2 example

[om2_tour.om](examples/om2_tour.om) begins with `om2` and exercises:

- A `layout` mapping two fields with different byte orders over one buffer.
- `fresh` array initialization (`seed` writes every element before reading the last).
- Opening a sealed `abstract` value.

Its [expected fixture](examples/om2_tour.expect) records compile status 0 and
program exit status 0.

## Bootstrap chain

The [illustrated guide](figures/README.md) maps the seed bytes, records the
build stages and explains the target, app and semantic ID figures.

The seeded compiler grows from a small machine-code seed through hex, assembly,
and the intermediate compiler (`seed0 -> hex1 -> asm2 -> om4 -> omc`). A
self-rebuild fixpoint compares stage-2 and stage-3 compiler outputs for
byte-for-byte identity. Code emission for a cross-target backend and native
execution on target hardware are distinct verification steps.

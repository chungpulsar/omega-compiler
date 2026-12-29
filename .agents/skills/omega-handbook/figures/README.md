<!-- SPDX-License-Identifier: MIT -->
# Reading the Omega compiler figures

The [repository overview](../../../../README.md) shows five animated diagrams. The tables here give the underlying values. The figures respect the system's reduced motion setting.

**Verified on 2026-12-29 (UTC)** · Standalone Omega 2.1.2, source `d7433936e4ab4f010204b3e77434f1868ff61d69`. The compiler was built from this checkout; the downloadable release has its own [manifest](https://omegese.com/CURRENT.tsv).

| Check | Where | Result |
| --- | --- | --- |
| Build, catalogs and semantic IDs | DGX Spark CPU, Linux AArch64 | `HOST_VERIFIED` |
| GPU execution | The map lists target names only. | `NOT_RUN` |

## Seed map

Read the [header](header.svg) from left to right, 24 bytes per row. The white outline follows one 32-bit word at a time. The first word in [seed0.hex](../../../../seed/rung0/seed0.hex) is `464c457f`. The [loader](../../../../seed/rung0/load0.sh) writes the low byte first, so the first four squares represent `7f 45 4c 46`. They have 7, 3, 3 and 3 set bits respectively.

| Byte offsets | Region | Bytes |
| --- | --- | ---: |
| 0 to 63 | ELF file header, cyan | 64 |
| 64 to 119 | Program header, violet | 56 |
| 120 to 407 | AArch64 instructions, gold | 288 |

To check the drawing from the repo root, set `OMC` to your native compiler. The [renderer](seedmap.om) consumes the loader's binary output and writes one SVG rectangle per byte. Compare the resulting cells against the header:

```sh
set -eu
dir=$(mktemp -d)
fig=.agents/skills/omega-handbook/figures
case "$(uname -s)-$(uname -m)" in
  Darwin-arm64) target=a64macos ;;
  Linux-aarch64) target=a64linux ;;
  Linux-x86_64) target=x86linux ;;
  *) exit 1 ;;
esac
sh seed/rung0/load0.sh seed/rung0/seed0.hex "$dir/seed"
"$OMC" --target "$target" --out "$dir/seedmap" < "$fig/seedmap.om"
if [ "$target" = a64macos ]; then codesign -s - -f "$dir/seedmap"; fi
chmod +x "$dir/seedmap"
"$dir/seedmap" < "$dir/seed" > "$dir/actual"
grep "^<rect class='[hpc][0-8]'" "$fig/header.svg" > "$dir/expected"
cmp "$dir/expected" "$dir/actual"
```

The binary seed has SHA-256 `aca00cf3677236809f0f223437398c6bb429e4c65f13d58762bcf96d13799474`. Both the native Apple silicon and Linux AArch64 renderers produced the same 408 cells. The renderer rejects short or long input with status 3.

## Bootstrap

The [size chart](bootstrap.svg) uses a logarithmic axis. Each grid interval represents ten times the preceding byte count. The chart shows four early executables and the final compiler. The intermediate compiler and composition steps appear in the [build transcript](bootstrap.txt).

| Output | Bytes |
| --- | ---: |
| `seed0` | 408 |
| `hex1` | 776 |
| `asm2` | 2,464 |
| `om4` | 16,200 |
| `seed/out/omc` | 13,811,944 |

Run `sh seed/omega-from-seed.sh` from a fresh checkout. The timed series in job `omega-visuals.S23oje` rebuilt from the seed five times. Each measurement covered the entire script, including the compiler's self-rebuild checks. The build and output directories started empty each time. The host was shared and the filesystem cache could remain warm.

| Run, in order | Elapsed (ms) | Exit | Compiler SHA-256 prefix |
| ---: | ---: | ---: | --- |
| 1 | 5,491 | 0 | `4943c57643fa2cbe` |
| 2 | 5,458 | 0 | `4943c57643fa2cbe` |
| 3 | 5,432 | 0 | `4943c57643fa2cbe` |
| 4 | 5,377 | 0 | `4943c57643fa2cbe` |
| 5 | 5,458 | 0 | `4943c57643fa2cbe` |

The series ended at 13:48:06 UTC. The median was **5.458 seconds**, rounded to 5.5 in the chart. Two additional checks used whole-second timestamps: the initial build at 13:45:59 to 13:46:05 UTC and an independent rebuild (`omega-figure-check.n1KVhE`) at 14:01:54 to 14:02:00 UTC. Both used fresh source archives. The independent transcript matched the last timed build, and `sha256sum seed/out/omc` returned `4943c57643fa2cbe94ef18ad8d0e8298e0035242852490963a31bc72050af253`.

## Compiler catalogs

The [target map](targets.svg) shows the 11 rows of `./omc --print-langs` alongside Omega. The 19 outputs are the options named by the compiler when `./omc --target invalid </dev/null` deliberately requests an unknown target (exit 2). `--print-chips` describes chips separately. The diagram summarizes the available names. A specific operation can support a subset of them.

| Group | Values |
| --- | --- |
| CPU and firmware | `a64linux` `x86linux` `a64macos` `a64efi` `x86efi` `rv64` `tile-a64` |
| Portable and ML | `wasm` `wgsl` `spirv` `stablehlo` `nki` `cil` |
| GPU | `sm121` `sm103` `sm90` `gfx942` `gfx1201` `intel-xe` |

## Semantic ID

The [three paths](meaning.svg) show the [unsigned add-two examples](../../../../README.md#one-function-in-three-languages). All three commands returned the first value below. Changing the Rust expression from `a + 2` to `a + 3` changed the ID. This check covers those inputs and their arithmetic types.

```text
add two    227c8f852b8b2ff085a942568fa64e2df296972564a87b9480e3f4e77fb0b4ec
add three  115c94ab0fe6ac2a13214c187691e56da017c3c707b5fbf7c3fa2cad2fd6f3c9
```

## App groups

The [dot chart](apps.svg) groups the 21 sections of `./omc --build-app list` by purpose. Each dot represents one distinct catalog name, including aliases such as `we-the-users`. Platform requirements vary. The check counted entries; it did not execute the apps.

| Chart row | Catalog sections, in display order within each group | Names |
| --- | --- | ---: |
| GPU and model tools | VFIO/GSP (6), diffusion (5), GB10 LLM (1), GPU development (4), library emitters (4), multi-vendor compute (8) | 28 |
| Aienux system | Firmware and disk (7), daemons and drivers (10) | 17 |
| AienOS | Desktop and Studio (7), memory and verification (6), inference (4) | 17 |
| Droids and mesh | Droid network and telepathy | 14 |
| Infrastructure and proofs | Infrastructure, governance and proofs | 14 |
| Privacy | Individual privacy | 11 |
| Agent tools and checks | MCP, harness and verification | 10 |
| Compilers and bridges | IR and VM (4), FFI (3), CIL (1) | 8 |
| Network edge | Omega network, Halo and TLS | 7 |
| Memory and archives | Network memory (3), archives (3) | 6 |
| **Total** | `./omc --build-app list \| awk '/^  [a-z]/{print $1}' \| sort -u \| wc -l` | **132** |

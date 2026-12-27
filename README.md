# omega-compiler

`omc` (`v2.0.3`) is a self-contained, MIT-licensed compiler that builds itself from a 408-byte AArch64 seed (or a 328-byte x86-64 seed) using only POSIX `sh` and `printf`. It is built for quiet technical independence: one small, readable toolchain you can inspect from first byte to final binary and carry forward on your own hardware.

`omc` compiles Omega source, along with bounded fail-closed subsets of several common source syntaxes, directly to native CPU executables, WebAssembly, SPIR-V, WGSL, and GPU machine code. Each platform ships as a single executable (`7.16 MiB` on Linux AArch64, `7.35 MiB` on Apple Silicon macOS, `8.38 MiB` on Linux x86-64) with embedded target tables, an SM121 disassembler and binary inspector, a read-only hardware probe (`--gpu-doctor`), and 34 built-in tools (`--build-app`).

## Coding with an AI assistant

[Read the Omega coding skills](.agents/skills/README.md) or [download them together](https://omegese.com/downloads/#skills). Open this repo in Codex for automatic discovery. Other assistants can start with [the language guide](.agents/skills/omega-language/SKILL.md). The examples include expected output, compiler diagnostics and runtime traps.

---

## Quick Start (`v2.0.3`)

### Option 1: Prebuilt binary

Download the archive for your platform, verify `SHA256SUMS.txt`, and run `--gpu-doctor` (read-only hardware probe):

**Linux AArch64 (DGX Spark, Raspberry Pi 5, ARM64 servers)**

```sh
curl -fsSLO https://github.com/drakestapleton/omega-compiler/releases/download/v2.0.3/omega-compiler-2.0.3-linux-aarch64.tar.gz
curl -fsSLO https://github.com/drakestapleton/omega-compiler/releases/download/v2.0.3/SHA256SUMS.txt
sha256sum --ignore-missing -c SHA256SUMS.txt
tar -xzf omega-compiler-2.0.3-linux-aarch64.tar.gz
cd omega-compiler-2.0.3-linux-aarch64
./omc --gpu-doctor
```

**Linux x86-64 (and Windows WSL 2)**

```sh
curl -fsSLO https://github.com/drakestapleton/omega-compiler/releases/download/v2.0.3/omega-compiler-2.0.3-linux-x86_64.tar.gz
curl -fsSLO https://github.com/drakestapleton/omega-compiler/releases/download/v2.0.3/SHA256SUMS.txt
sha256sum --ignore-missing -c SHA256SUMS.txt
tar -xzf omega-compiler-2.0.3-linux-x86_64.tar.gz
cd omega-compiler-2.0.3-linux-x86_64
./omc --gpu-doctor
```

**Apple Silicon macOS (arm64)**

```sh
curl -fsSLO https://github.com/drakestapleton/omega-compiler/releases/download/v2.0.3/omega-compiler-2.0.3-macos-arm64.tar.gz
curl -fsSLO https://github.com/drakestapleton/omega-compiler/releases/download/v2.0.3/SHA256SUMS.txt
shasum -a 256 --ignore-missing -c SHA256SUMS.txt
tar -xzf omega-compiler-2.0.3-macos-arm64.tar.gz
cd omega-compiler-2.0.3-macos-arm64
./omc --gpu-doctor
```

### Option 2: Cold bootstrap from source

A fresh git clone contains no prebuilt binaries under `seed/out/`. On Linux AArch64 or Linux x86-64, you can rebuild `omc` from the hex seed using only POSIX `sh` and `printf`:

```sh
curl -fsSLO https://github.com/drakestapleton/omega-compiler/releases/download/v2.0.3/omega-seed-2.0.3.tar.gz
tar -xzf omega-seed-2.0.3.tar.gz
cd omega-compiler-2.0.3
sh seed/omega-from-seed.sh
```

To build and cross-compile all three host binaries (`seed/out/omc`, `seed/out/omc-x86_64`, and `seed/out/omc-macos`) from either Linux host:

```sh
sh seed/build-hosts.sh
```

### Compile and run a minimal program

```sh
# Linux AArch64
printf 'fn main to int\nret 7\nend\n' | ./omc --out seven && chmod +x seven && { ./seven; echo "exit=$?"; }

# Linux x86-64 / WSL 2
printf 'target x86linux\nfn main to int\nret 7\nend\n' | ./omc --out seven && chmod +x seven && { ./seven; echo "exit=$?"; }

# Apple Silicon macOS
printf 'target a64macos\nfn main to int\nret 7\nend\n' | ./omc --out seven && codesign -s - -f seven && chmod +x seven && { ./seven; echo "exit=$?"; }
```

---

## Bootstrap Chain

`sh seed/omega-from-seed.sh` builds the self-hosted compiler through four minimal stages (`seed/rung0/load0.sh`) and verifies a bit-exact fixpoint:

- **Linux AArch64:** `seed/rung0/seed0.hex` (408 bytes) -> `hex1` (776 bytes) -> `asm2` (2,464 bytes) -> `om4` (16,200 bytes) -> `omc` fixpoint -> `seed/out/omc` (`7,506,076` bytes, ~2.8 s on DGX Spark Grace CPU).
- **Linux x86-64:** `seed/substrate/m2_multi_isa/seed0_x86_64.hex` (328 bytes) -> `hex1_x86_64` (888 bytes) -> `asm2_x86_64` (2,134 bytes) -> `om4_x86_64` (15,950 bytes) -> `stage2 == stage3` fixpoint -> `uni_stage1 == uni_stage2` fixpoint -> `seed/out/omc-x86_64` (`8,791,547` bytes).

Built `v2.0.3` MIT host binary digests (`seed/out/`):

| Binary | Platform & Format | Size | SHA-256 |
| --- | --- | ---: | --- |
| `seed/out/omc` | Linux AArch64 static ELF64 | `7,506,076` bytes (`7.16 MiB`) | `b1d4a2fc59c23d2c47b808c09975168c3c2b4483b0b2a3e4250ca60fd16e3885` |
| `seed/out/omc-macos` | macOS arm64 Mach-O | `7,711,264` bytes (`7.35 MiB`) | `495a35ab7fa60f6a19db9f76acca124d5f7d742cd03edc003444aaeec9fd24e3` |
| `seed/out/omc-x86_64` | Linux x86-64 static ELF64 | `8,791,547` bytes (`8.38 MiB`) | `ed68ed04788b3d237d70fff923886a4d3590f31c7680817f72796c9d7cb305e` |

---

## Supported Front Ends and Targets

`omc` accepts 20 built-in `--mode` values (8 external language subsets + 12 internal Omega/IR modes) plus runtime `--lang-spec <spec.tsv>`, and 17 `--target` backends (`--print-langs`, `--print-chips`).

| Category | Modes / Targets | Notes |
| --- | --- | --- |
| **External language subsets (8 + `--lang-spec`)** | `--mode c`, `python`, `rust`, `go`, `zig`, `js`, `cuda`, `lean`; plus `--lang-spec <spec.tsv>` (e.g. `lua.lang.tsv`, `swift.lang.tsv`) | Bounded subsets lowered to canonical `OSC1IR` and `SEMANTIC_ID`. Unsupported constructs fail closed with a nonzero exit and source diagnostic. |
| **Omega & IR modes (12)** | `auto`, `om1`, `om2`, `omi`, `om-mod`, `oir`, `oxir`, `tile`, `om3`, `om4`, `lang-strand`, `mlir` | Native Omega language, IR, module, and dialect pipelines. |
| **CPU & UEFI targets (7)** | `a64linux`, `x86linux`, `a64macos`, `a64efi`, `x86efi`, `rv64`, `tile-a64` | Static ELF64, Mach-O (requires ad-hoc `codesign` on macOS), PE/COFF UEFI, RISC-V 64 ELF64, AArch64 NEON. |
| **GPU targets (5)** | `sm121` (GB10), `sm103` (B300), `sm90` (H100/H200), `gfx942` (MI300X/MI325X), `intel-xe` (Xe2/Xe3) | Direct 128-bit SASS / `--cubin` emission, AMD HSA/KFD, Intel Xe EU. See hardware verification scope below. |
| **Portable & ML targets (5)** | `wasm`, `wgsl`, `spirv`, `stablehlo`, `nki` | WebAssembly MVP, WebGPU WGSL, SPIR-V, StableHLO MLIR, NKI. |

### Inline semantic-ID check (works from any directory)

Semantically equivalent functions across the supported unsigned 64-bit integer subsets lower to the same canonical IR and SHA-256 `SEMANTIC_ID` (languages with different arithmetic semantics, such as signed Python `int` or IEEE-754 JavaScript `Number`, produce distinct IDs):

```sh
printf '#include <stdint.h>\nuint64_t add2(uint64_t a) { return a + 2; }\n' | ./omc --mode c --sem-id
printf 'fn add2(a: u64) -> u64 { return a + 2; }\n' | ./omc --mode rust --sem-id
printf 'func add2(a uint64) uint64 { return a + 2 }\n' | ./omc --mode go --sem-id
```

All three print `SEMANTIC_ID=227c8f852b8b2ff085a942568fa64e2df296972564a87b9480e3f4e77fb0b4ec`.

---

## GPU Codegen and NVIDIA DGX Spark Driver

On NVIDIA DGX Spark (Blackwell GB10, `sm_121`), `omc` compiles host CPU code, 128-bit SM121 SASS, static hazard/latency checks, and GPU submission logic directly into a single static ELF binary.

```text
Single .om / .cu source
        |
        v
   omc (v2.0.3)
   |-- SM121 SASS emitter + address-WAR & latency checks
   |-- --disasm sm121 [--pairs] / --cubin / --inspect-cubin
   |-- Mode A (driver spark): NVRM/UVM ioctls -> GSP -> 48-SM GB10 (stock Ubuntu, no reboot)
   +-- Mode B (--build-app spark-vfio-*): opt-in VFIO + ARM SMMUv3 -> GSP-RM (in-memory initrd IORT)
```

### Offline SASS emission and disassembly (all 3 host platforms)

```sh
./omc --target sm121 --op rope_f32 --out rope.sass < /dev/null
./omc --target sm121 --op rope_f32 --cubin --out rope.cubin < /dev/null
./omc --disasm sm121 --pairs < rope.sass
./omc --inspect-cubin < rope.cubin
```

### Single-file Spark GPU program (`driver spark`)

```text
om2
driver spark

kernel k_moe target sm121 chip sm121
  op mxfp4_moe_gemm
  obs 1
  dom 1
end

fn main to int
  if not spark_open 65536
    ret 1
  end
  if not k_moe_upload
    z = spark_close
    ret 2
  end
  z = spark_close
  ret 0
end
```

Compile with `OMC_DIAGNOSTICS=1 ./omc --out mxfp4_spark < mxfp4_spark.om`. See [docs/SPARK-GPU-DRIVER.md](docs/SPARK-GPU-DRIVER.md) for the full driver architecture and [gpu/spark/LEGAL.md](gpu/spark/LEGAL.md) for clean-room provenance and firmware policy.

---

## Built-in Tools and Applications (`--build-app`)

`omc --build-app <name>` compiles 34 embedded utilities directly from the compiler binary with no external source files required (`./omc --build-app list`):

| Category | Apps | Description |
| --- | --- | --- |
| **Direct VFIO/GSP (6)** | `spark-iort-audit`, `spark-iort-patch`, `spark-bar0-ident`, `spark-vfio-probe`, `spark-vfio-boot`, `spark-vfio-compute` | Opt-in Mode B direct VFIO + ARM SMMUv3 + GSP-RM tools for GB10 (uses in-memory initrd IORT patch; no UEFI NVRAM or SPI flash writes). |
| **Diffusion & Audio/Video (5)** | `diffusion-gb10`, `diffusion-av`, `diffusion-cpu`, `omav-tool`, `diffusion-parity` | SDXL/HyperLoRA, LTX-2.3 video, and BigVGAN v2 audio workers plus parity auditor (user provides model weights). Standalone sources also live in [apps/omega-diffusion/](apps/omega-diffusion/README.md). |
| **GB10 LLM Engine (1)** | `llm-gb10` | Native SM121 NVFP4/BF16 LLM inference engine for GB10 (user provides model weights). |
| **CUDA `.so` Emitters (4)** | `libcuda-emit`, `libcudart-emit`, `libcublas-emit`, `libcublaslt-emit` | AArch64 `ET_DYN` shared-library emitters for CUDA 13.0 Driver, Runtime, cuBLAS, and cuBLASLt entry points. |
| **C / FFI Bridges (3)** | `bridge-shlib`, `bridge-native`, `bridge-toc` | Bidirectional ELF64 `.so` linker, C/Python/Rust/Zig/Go FFI generator, and bounded `.om` -> C/Python emitter. |
| **GPU Dev Tools (4)** | `gpu-prof`, `gpu-omtrace`, `gpu-tilelab`, `gpu-dagsim` | Roofline stamp profiler, Chrome/OTLP trace tool, schedule replay, and DAG simulator. |
| **Multi-Vendor & SPIR-V (7)** | `amd-kfd-launch`, `amd-serve`, `intel-xe-launch`, `intel-xe3-launch`, `spirv-val`, `spirv-run`, `multi-vendor-qual` | AMD `/dev/kfd` (`gfx942`), Intel `drm/xe` (`Xe2`/`Xe3`), and SPIR-V validation/OpenCL tools. |
| **IR, VM & Morph (4)** | `ommp-morph`, `oxir-check`, `rv64-sim`, `pjrt-x86-emit` | Multi-chip morpher (`--print-chips`), `OXIR01` verifier, RV64IM ELF simulator, and x86-64 PJRT emitter. |

---

## Runnable Examples and Verification (Source Checkout)

From an `omega-compiler` git clone or unpacked `omega-seed-2.0.3` directory (after bootstrapping `seed/out/omc*`, or setting `OMC=/path/to/omc`):

```sh
case "$(uname -s):$(uname -m)" in
  Linux:aarch64) OMC="${OMC:-./seed/out/omc}"; HOST_TARGET="a64linux" ;;
  Linux:x86_64)  OMC="${OMC:-./seed/out/omc-x86_64}"; HOST_TARGET="x86linux" ;;
  Darwin:arm64)  OMC="${OMC:-./seed/out/omc-macos}"; HOST_TARGET="a64macos" ;;
  *) echo "Unsupported host: $(uname -s):$(uname -m)" >&2; exit 1 ;;
esac

# Linux hosts: offline host-only verification of Spark GPU examples (use --run on GB10)
if [ "$HOST_TARGET" != "a64macos" ]; then
  "$OMC" --target "$HOST_TARGET" --out /tmp/ex01 < examples/spark/01_vecadd_spark.om && chmod +x /tmp/ex01 && /tmp/ex01 --host-only
  "$OMC" --target "$HOST_TARGET" --out /tmp/ex02 < examples/spark/02_tile_mxfp4_spark.om && chmod +x /tmp/ex02 && /tmp/ex02 --host-only
  "$OMC" --target "$HOST_TARGET" --out /tmp/ex03 < examples/spark/03_bf16_hmma_spark.om && chmod +x /tmp/ex03 && /tmp/ex03 --host-only
fi

# All 3 host platforms: SM121 disasm/cubin, multi-language SEMANTIC_ID, CUDA->cubin, Lean->Evidentia
sh examples/spark/04_disasm_and_cubin.sh "$OMC"
"$OMC" --mode python --sem-id < examples/uncol/mix.py
"$OMC" --lang-spec examples/uncol/swift.lang.tsv --sem-id < examples/uncol/mix.swift
"$OMC" --mode cuda --target sm121 --cubin --out /tmp/vecadd.cubin < examples/uncol/vecadd.cu
"$OMC" --mode lean --emit-evp --out /tmp/ident.evp < examples/uncol/ident.lean
```

### Full release gate

```sh
# Offline host gate (front ends, targets, 34 embedded apps, negative controls)
bash seed/omc/gate-release-strict.sh \
  --repo-root . \
  --omc ./seed/out/omc \
  --x86 ./seed/out/omc-x86_64 \
  --macos ./seed/out/omc-macos \
  --skip-crucible

# Live DGX Spark GB10 hardware gate (requires GB10 GPU + monotonic dmesg XID_DELTA=0 check)
bash seed/omc/gate-release-strict.sh --repo-root . --omc ./seed/out/omc --gb10 --skip-crucible
```

---

## Hardware Verification Scope

| Workload | Target / Environment | Status | Details |
| --- | --- | --- | --- |
| Compiler bootstrap, multi-language subsets, 17 targets, 34 `--build-app` tools | Linux AArch64, Linux x86-64, Apple Silicon macOS (offline) | `HOST_VERIFIED` | Bit-exact seed fixpoint on AArch64 and x86-64; native macOS fixpoint; strict release gate and negative controls pass. |
| `examples/spark/01_vecadd_spark --run` | NVIDIA DGX Spark GB10 (Mode A) | `MICROKERNEL_SASS_PASS` | `workload_kind=vecadd_u32_4096`, `payload_bytes=512`, `n=4096`, `mismatch=0`, `XID_DELTA=0` (Verified on 2026-12-26 UTC). |
| `examples/spark/02_tile_mxfp4_spark --run` | NVIDIA DGX Spark GB10 (Mode A) | `FULL_WORKLOAD_GPU_PASS` | `workload_kind=gemm`, `payload_bytes=409600`, `gemm_shape=4096x2x16_mxfp4_moe`, 0-ULP CPU parity, `XID_DELTA=0` (Verified on 2026-12-26 UTC). |
| `examples/spark/03_bf16_hmma_spark --run` | NVIDIA DGX Spark GB10 (Mode A) | `FULL_WORKLOAD_GPU_PASS` | `workload_kind=gemm`, `payload_bytes=11264`, `gemm_shape=64x32x16`, `checked=2048`, `mismatch=0`, `XID_DELTA=0` (Verified on 2026-12-26 UTC). |
| Direct VFIO BAR0 doorbell & `OMMA.SF` kernel | NVIDIA DGX Spark GB10 (Mode B, initrd IORT) | `MICROKERNEL_SASS_PASS` | `workload_kind=vfio_bar0_doorbell_reflex_and_omma_sp1p`, `payload_bytes=256`, `p50_ns=9376`, `XID_DELTA=0` (Verified on 2026-12-06 UTC, historical receipt). |
| Stock unpatched ACPI IORT VFIO bind (`000f:01:00.0`) | NVIDIA DGX Spark GB10 (stock IORT) | `BLOCKED_HARDWARE` | Stock `remap_permitted=0` requires opt-in in-memory early-initrd `spark-iort-patch` for Mode B. |
| NVIDIA B300 (`sm_103`), AMD KFD (`gfx942`), Intel Xe (`Xe2`/`Xe3`) | Spark host (no attached B300/AMD/Intel silicon) | `BLOCKED_HARDWARE` | Offline codegen and host selftests pass (`HOST_VERIFIED`); physical hardware absent on Spark test host. |
| Historical cloud inference (`Qwen/Qwen3.8-27B-FP8`) | NVIDIA H200 SXM (`sm_90`) / AMD MI325X (`gfx942`) | `FULL_WORKLOAD_GPU_PASS` | `workload_kind=transformer`, `payload_bytes=27520000000`, `layers=64`, `tokens=256`, `XID_DELTA=0`, `AMD_RAS_DELTA=0` (Verified on 2026-12-13 and 2026-12-16 UTC in `omega-mv`). |

---

## Scope and Limitations

- **Bounded source-mode subsets:** `--mode c|python|rust|go|zig|js|cuda|lean` and `--lang-spec` implement a focused, self-contained subset covering scalar integer/float functions, parsed-AST elementwise `__global__` kernels, and bounded equational specifications. Constructs outside this subset are rejected fail-closed with a source diagnostic.
- **Standalone entry points:** External-mode standalone executables use a uniform integer-returning `main` signature.
- **Windows:** No native `.exe` compiler is shipped; Windows users run the Linux x86-64 binary inside WSL 2.
- **Linux-only runtime apps:** GPU driver utilities and ELF64 shared-library tools (`driver spark`, `bridge-shlib`, `amd-kfd-launch`, `intel-xe3-launch`) use Linux syscalls and are rejected on macOS.
- **Model weights:** Built-in LLM and diffusion apps do not bundle weights; users supply their own weight files.
- **No prebuilt binaries in git:** Cloning this repository provides source only; use a GitHub Release archive or run `sh seed/omega-from-seed.sh` on Linux.

---

## Documentation

| File / Link | Description |
| --- | --- |
| [docs/SPARK-GPU-DRIVER.md](docs/SPARK-GPU-DRIVER.md) | DGX Spark Blackwell GPU driver and compiler architecture |
| [gpu/spark/vfio/README.md](gpu/spark/vfio/README.md) | Direct VFIO / ARM SMMUv3 / GSP-RM driver suite |
| [gpu/spark/LEGAL.md](gpu/spark/LEGAL.md) | Clean-room provenance, firmware policy, and trademark notice |
| [docs/one_layer/OMEGESE.md](docs/one_layer/OMEGESE.md) | Omega language specification |
| [docs/PROMPT-KIT.md](docs/PROMPT-KIT.md) | CLI and coding-agent usage examples |
| [apps/omega-diffusion/README.md](apps/omega-diffusion/README.md) | Standalone diffusion worker build and offline audit instructions |
| [drakestapleton/omega-mv](https://github.com/drakestapleton/omega-mv) | Monorepo with extended benchmarks, proofs, compatibility matrix, and receipts |

Seeded from `drakestapleton/omega-mv` tag `v2.0.3` (`120c1ba22011fd23d684c86134a2d4084b19cd2b`). Historical pin tables under `seed/challenge/expected*.txt` retain the original monorepo digests for reference.

## License

MIT License. See [LICENSE](LICENSE). Seven embedded units under `core/physis/` retain their original `Apache-2.0 WITH LLVM-exception` SPDX headers. See [gpu/spark/LEGAL.md](gpu/spark/LEGAL.md) for clean-room provenance and vendor trademark non-affiliation notice.

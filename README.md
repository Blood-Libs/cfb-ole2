# `cfb_ole2` — Pure Blood Zero-Alloc MS-CFB / OLE2 (v3 & v4) Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/cfb-ole2/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/cfb-ole2/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/cfb-ole2@v0.1.0 --name cfb_ole2`
> **Docs & Benchmarks:** [blood-libs.github.io/cfb-ole2/](https://blood-libs.github.io/cfb-ole2/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.152 ms | 0.216 ms | **Blood 1.42× faster** |
| WASM32 `Oz` gz | 7.3 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 162.6 KiB / 1868 KiB | 378.5 KiB / 2232 KiB | -57% ELF |
| LLVM Tests | 39/39 passed (0.93s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for the **Microsoft Compound File Binary Format
(MS-CFB / OLE2, Versions 3 and 4)** — the embedded filesystem (FAT + DIFAT + MiniFAT +
MiniStream + UTF-16LE Red-Black Directory Tree) used by `.msi`, `.doc`, `.xls`, `.ppt`,
`.msg`, and Windows structured storage archives — written in pure **Blood `v0.0.26`**,
inspired by `mdsteele/rust-cfb` (`cfb 0.17.0`).

Supported format features:

- **MS-CFB Header & Constants (`header.blood`):**
  - Full 512-byte header parser (`parse_header` permissive & `parse_header_strict` strict)
    covering magic signature `D0 CF 11 E0 A1 B1 1A E1`, byte order `0xFFFE`, Version 3
    (`sector_shift = 9` -> 512 B sectors, 32-bit stream lengths) and Version 4
    (`sector_shift = 12` -> 4096 B sectors, 64-bit stream lengths), `mini_sector_shift = 6`
    (64 B mini-sectors), `mini_stream_cutoff = 4096`, and all 109 inline DIFAT entries.
  - All spec sentinel constants: `MAX_REG_SECT`, `INVALID_SECT`, `DIFSECT`, `FATSECT`,
    `ENDOFCHAIN`, `FREESECT`, `NO_STREAM`, `ROOT_STREAM_ID`, `MAX_REG_SID`.
- **FAT / DIFAT / MiniFAT & Zero-Copy Cycle-Safe Reader (`fat.blood`):**
  - Direct in-memory `[u8]` view (`CfbView`) with zero file copying and zero heap allocations
    (`@budget(max_heap_allocs: 0)` proven).
  - O(1) FAT lookups across the 109 inline header DIFAT slots and extended DIFAT chains
    (`num_fat_sectors > 109`), with Brent cycle detection and strict bounds checks (anti-DoS).
  - Transparent handling of regular streams (`>= 4096` B via FAT) and mini-streams (`< 4096` B
    via MiniFAT inside Root Entry's MiniStream container).
  - Zero-copy `StreamChunkIter` (coalescing physically adjacent sectors and same-sector
    mini-sectors while validating every hop), `read_stream_chunks`, `fold_stream_bytes`,
    `read_stream_into`, and ergonomic `read_stream_bytes` / `read_stream`.
- **Directory Tree & UTF-16LE Names (`dir.blood`):**
  - 128-byte directory entries (`DirEntryView` zero-alloc & `DirEntry` owned) with UTF-16LE
    <-> UTF-8 decoding/encoding including UTF-16 surrogate pairs (rejecting lone surrogates),
    `ObjType`, `NodeColor`, `clsid` (`[u8; 16]`), `state_bits`, Windows FILETIME `creation_time`
    & `modified_time`, `start_sector`, and version-masked `stream_len`.
  - Exact MS-CFB / Windows `ole32` case-insensitive shortlex UTF-16 name ordering
    (`compare_cfb_names`, `compare_cfb_names_utf16le`).
  - Zero-allocation canonical preorder traversal (`CfbWalkIter`, matching `cfb::CompoundFile::walk()`)
    with O(1) bitset cycle detection, zero-alloc path resolution (`open_path_view`,
    `open_stream_path`, supporting `.` and `..`), and unbounded-depth `CfbReader.walk()`.
- **Complete v3 & v4 Encoder (`writer.blood`):**
  - `CfbWriter` (`new_v3`, `new_v4`) generating 100% strict-spec MS-CFB archives: Root Storage
    & nested storage metadata (CLSID, state bits, FILETIME timestamps), automatic mini-stream
    vs regular-stream placement at the 4096 B cutoff, MiniStream + MiniFAT packing, perfectly
    balanced Red-Black sibling trees in exact MS-CFB shortlex order, and fixed-point FAT +
    extended DIFAT layout.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM,
  and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation fast path:** `parse_header_strict`, `CfbView.open_strict`, `open_stream_path`,
  `CfbWalkIter`, and `StreamChunkIter` perform **0 heap allocations** — proven by
  `@budget(max_heap_allocs: 0)` tests in `property_tests.blood` and across the full 235 KiB
  v3 + v4 benchmark fixture.

## Installation

Add `cfb_ole2` to your `package.blood`:

```blood
Package {
    name: "my_ole2_tool"
    src: "."
    deps: [
        Dep { name: "cfb_ole2", git: "https://github.com/Blood-Libs/cfb-ole2", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Building a Compound File (v3 or v4)

```blood
let w: cfb_ole2.CfbWriter = cfb_ole2.CfbWriter.new_v3()
let _ = w.create_storage("/Tables")?
let _ = w.add_stream("/Tables/Property", "small-mini-stream")?
let _ = w.add_stream_all("/Binaries/Blob", large_payload_bytes)?
let raw: Vec<u8> = w.finish()
```

### Zero-Alloc Tree Walk & Stream Chunk Reading

```blood
let v: cfb_ole2.CfbView = cfb_ole2.CfbView.open_strict(raw.view_of())?
let wit: cfb_ole2.CfbWalkIter = v.walk_iter()?
loop {
    match wit.next(v)? {
        .Some(ev) => {
            let path: [u8] = wit.current_path_bytes()
            if ev.obj_type == .Stream {
                let sit: cfb_ole2.StreamChunkIter = v.stream_chunks(ev.start_sector, ev.stream_len)?
                loop {
                    match sit.next(v)? {
                        .Some(chunk) => {
                            let _ = (path.len(), chunk.len())
                        },
                        .None => break,
                    }
                }
            }
        },
        .None => break,
    }
}
```

### High-Level Path Lookup (`CfbReader`)

```blood
let r: cfb_ole2.CfbReader = cfb_ole2.CfbReader.open(raw.view_of())?
let data: Vec<u8> = r.read_stream_path("/tables/property")?
let entries: Vec<cfb_ole2.WalkEntry> = r.walk()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `CfbError` taxonomy |
| `header.blood` | MS-CFB constants, `CfbVersion`, `CfbHeader`, zero-alloc `parse_header` / `parse_header_strict` |
| `fat.blood` | Zero-alloc `CfbView`, O(1) FAT/DIFAT/MiniFAT lookups, Brent cycle detection, `StreamChunkIter`, `read_stream_chunks`, `fold_stream_bytes`, `read_stream_bytes` |
| `dir.blood` | `ObjType`, `NodeColor`, UTF-16LE <-> UTF-8 (with surrogate pairs), MS-CFB shortlex comparison, `DirEntryView`, `DirEntry`, zero-alloc `CfbWalkIter`, `open_stream_path`, `CfbReader` |
| `writer.blood` | Complete MS-CFB v3 & v4 `CfbWriter` (storages, mini-streams, regular streams, balanced RB trees, MiniFAT, FAT + extended DIFAT) |
| `cfb_tests.blood` | 32 unit, boundary, Unicode, Red-Black, extended DIFAT, and adversarial cycle/corruption tests |
| `property_tests.blood` | 7 tests: three `@budget(max_heap_allocs: 0)` proofs, `std.Tape` v3/v4 & UTF-16LE round-trip properties, and zero-trap fuzzing |

## Feature Parity vs Upstream (`mdsteele/rust-cfb` `0.17.0`)

| Feature | Status | Notes |
|---|---|---|
| MS-CFB v3 (512B) & v4 (4096B) read & write | Full | Strict and permissive validation modes |
| FAT + 109 inline DIFAT + extended DIFAT chains | Full | O(1) direct `[u8]` lookup with Brent cycle detection |
| MiniStream + MiniFAT (`< 4096` B cutoff) | Full | Automatic placement on write; zero-copy chunk slices on read |
| UTF-16LE directory names + surrogate pairs | Full | Rejects odd lengths & unpaired surrogates |
| MS-CFB shortlex case-insensitive RB-tree ordering | Full | Matches Windows `ole32` length-first uppercase semantics |
| Preorder `walk()` & case-insensitive path lookup | Full | Bit-identical order to `cfb::CompoundFile::walk()`; supports `.` and `..` |
| Zero-allocation read & walk fast path | Beyond upstream | `@budget(max_heap_allocs: 0)` across header, walk, mini-streams, and regular streams |
| Anti-DoS cycle detection (DIFAT/FAT/MiniFAT/Dir/Tree) | Full | O(1) Brent chain detector + push-time visited bitset |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `cfb` 0.17.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`16528581780509049518`), ABBA interleaving, and `5×` liveness gates. Full harness and all 159 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 149-cfb-ole2 Benchmark Workload (MS-CFB / OLE2 v3 512B & v4 4096B Full Tree Walk + All-Stream Read)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.152 ms/call | 0.216 ms/call | **Blood 1.42× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1868 KiB | 2232 KiB | -16% |
| **Native ELF binary** (stripped release) | 162.6 KiB | 378.5 KiB | -57% |
| **Release build time** (cold) | 1.8s | 3.9s | 2.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.155 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 19.1 KiB / **9.0 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 14.5 KiB / **7.3 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=39 executed=39 passed=39 failed=0 skipped=0 refused=0` (0.93s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.42× faster natively** (`0.152 ms` vs `0.216 ms`) and Blood runs **100% freestanding in WASM32** (`0.155 ms`, `7.3 KiB` `Oz` gz, `0` host imports), whereas `cfb` 0.17.0 fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -57% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

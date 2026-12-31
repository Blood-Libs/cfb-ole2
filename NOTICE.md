# NOTICE

`cfb_ole2` (`Blood-Libs/cfb-ole2`) is an independent, clean-room pure Blood
implementation of the Microsoft Compound File Binary Format (MS-CFB / OLE2,
Versions 3 and 4), covering header parsing, FAT/DIFAT/MiniFAT chains with
cycle detection, UTF-16LE Red-Black directory trees, zero-allocation stream
chunk reading, and full v3/v4 encoding.

## Upstream Reference Studied

- **Project:** `mdsteele/rust-cfb` (crate `cfb` `0.17.0`)
  - **Repository:** <https://github.com/mdsteele/rust-cfb>
  - **Commit SHA studied:** `28905166eede1db580bafdcb68fca8fa53ce56db` (`Cargo.toml` `version = "0.17.0"`)
  - **Original Copyright:** Matthew D. Steele <mdsteele@alum.mit.edu>
  - **Original License:** `MIT`

## Specification Implemented

- **Microsoft [MS-CFB]: Compound File Binary File Format** — Header (512B / 4096B),
  Version 3 (512-byte sectors, 32-bit stream lengths) and Version 4 (4096-byte
  sectors, 64-bit stream lengths), File Allocation Table (FAT), Double-Indirect
  File Allocation Table (DIFAT, 109 inline + extended chain), MiniFAT & MiniStream
  (64-byte mini-sectors below the 4096-byte cutoff), and 128-byte Directory Entries
  with UTF-16LE names and MS-CFB shortlex case-insensitive Red-Black sibling trees.

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the MIT License (see `LICENSE`).

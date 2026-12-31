# Changelog

All notable changes to `cfb_ole2` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `CfbError` covering header validation, DIFAT/FAT/MiniFAT/directory
    cycles, out-of-bounds sector and mini-sector references, truncated chains and buffers, UTF-16LE
    name validation, path resolution, duplicate entries, and depth limits.
- **MS-CFB header & constants (`header.blood`):**
  - Full MS-CFB v3 (512B sectors) and v4 (4096B sectors) header parser (`parse_header` and
    `parse_header_strict`), `CfbVersion`, `CfbHeader` (including all 109 inline DIFAT entries),
    and all sentinel constants (`MAX_REG_SECT`, `DIFSECT`, `FATSECT`, `ENDOFCHAIN`, `FREESECT`,
    `NO_STREAM`).
- **Zero-copy FAT / DIFAT / MiniFAT engine (`fat.blood`):**
  - Zero-allocation `CfbView` reading directly over `[u8]` with inline stack sector caches,
    O(1) FAT/DIFAT/MiniFAT lookups (including extended DIFAT chains for `num_fat_sectors > 109`),
    and Brent cycle detection.
  - Zero-allocation `StreamChunkIter` (coalescing adjacent regular sectors and consecutive
    same-sector mini-sectors), `read_stream_chunks`, `fold_stream_bytes`, `read_stream_into`,
    `read_stream_bytes`, `validate_fat_chain`, and `validate_minifat_chain`.
- **Directory tree, UTF-16LE codec & reader (`dir.blood`):**
  - 128-byte directory entry parsing (`DirEntryView` and `DirEntry`) with UTF-16LE <-> UTF-8
    conversion including surrogate pairs, `ObjType`, `NodeColor`, CLSID `[u8; 16]`, state bits,
    and Windows FILETIME timestamps.
  - MS-CFB / `ole32` shortlex case-insensitive UTF-16 comparison (`compare_cfb_names`,
    `compare_cfb_names_utf16le`).
  - Zero-allocation preorder walker (`CfbWalkIter`, matching `cfb::CompoundFile::walk()`) with
    push-time cycle detection, zero-alloc `open_path_view` / `open_stream_path`, and unbounded
    `CfbReader`.
- **Complete MS-CFB v3 & v4 writer (`writer.blood`):**
  - `CfbWriter` with Root Storage & nested storage metadata, automatic mini-stream vs regular
    stream placement at the 4096 B cutoff, MiniStream + MiniFAT packing, perfectly balanced
    Red-Black sibling trees in exact MS-CFB shortlex order, and fixed-point FAT + extended DIFAT
    serialization.
- **Verification suite (39 tests):**
  - 32 unit, boundary, Unicode, Red-Black invariant, extended DIFAT, and anti-DoS cycle tests
    in `cfb_tests.blood`.
  - 7 property, fuzz, and `@budget(max_heap_allocs: 0)` proof tests in `property_tests.blood`.

# Changelog

All notable changes to `las_lidar` (`Blood-Libs/las-lidar`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error & Binary Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `LasError` taxonomy (30 variants), `ByteSpan`,
    little-endian IEEE-754 `f32`/`f64` load/store helpers, checked `u64` arithmetic, and
    zero-alloc NUL-trimmed / case-insensitive fixed-width ASCII utilities.
- **Public Header Block (`header.blood`):**
  - Full ASPRS LAS 1.0, 1.1, 1.2 (227B), 1.3 (235B), and 1.4 (375B) header parser & serializer
    (`Header.parse`, `Header.write_into`), `Version`, `GlobalEncoding` (GPS time type, waveform
    internal/external, synthetic return, WKT CRS), `Transform` (`apply_*` / `inverse_*`), `Bounds`,
    and `PointFormatInfo` (formats `0..=10` + explicit `CompressedLazUnsupported` for bit 7 `>= 128`).
  - Strict validation of magic `"LASF"`, header size, point offsets, per-format minimum record
    lengths (`20B..67B`), scale/offset finiteness, checked point byte spans, and EVLR offsets.
- **VLRs, EVLRs & CRS Decoders (`vlr.blood`):**
  - Zero-copy `@derive(Copy)` `VlrView` (54B header) + `VlrIter`, and LAS 1.4 `EvlrView` (60B header)
    + `EvlrIter`.
  - Zero-allocation GeoTIFF `GeoKeyDirectoryTag` (`34735`) parser (`GeoKeyIter`, `resolve_geokey_value`,
    `read_geotiff_double` for `34736`/`34737`) and OGC WKT CRS (`2112`) lookup (`find_wkt_crs`).
- **Point Data Record Formats `0..=10` (`point.blood`):**
  - Complete ASPRS `Classification` enum (`0..=255`), `ClassificationFlags`, `Color`, `WaveformPacket`,
    `@derive(Copy)` `RawPoint` & `Point` (with zero-copy `extra_bytes: [u8]`), and zero-allocation
    streaming `PointIter` (`next_point`, `next_raw_point`).
- **Canonical Writer (`writer.blood`):**
  - Single-pass `LasWriter` over `std.bytes.Bytes` generating canonical LAS 1.0–1.4 files
    (automatic `bounds`, legacy + 64-bit `number_of_point_records`, 5/15 `number_of_points_by_return`,
    `offset_to_point_data`, VLRs, WKT CRS VLR, and LAS 1.4 EVLRs).
- **Verification Suite (`header_vlr_tests.blood`, `point_writer_tests.blood`):**
  - 35 tests covering LAS 1.0–1.4, all 11 point formats (`0..=10`) with and without `extra_bytes`,
    exhaustive legacy/extended bit-packing, VLRs/EVLRs/GeoTIFF/WKT CRS, strict error rejection,
    `LasWriter` round-trips, `@budget(max_heap_allocs: 0)` proofs across `Header.parse`, `VlrIter`,
    `EvlrIter`, `GeoKeyIter`, and `PointIter` (formats 0, 1, 2, 3, 6, 7, 8), plus 3 `std.Tape`
    round-trip and zero-trap fuzz tests.

# `las_lidar` (`Blood-Libs/las-lidar`)

Pure Blood (`v0.0.26`) zero-allocation binary codec for **ASPRS LAS 1.0–1.4 (LiDAR Geospatial Point Cloud)** —
Public Header Block (227B / 235B / 375B), zero-copy VLRs & LAS 1.4 EVLRs with GeoTIFF `GeoKeyDirectoryTag` (`34735`)
and OGC WKT CRS (`2112`) decoders, all Point Data Record Formats `0..=10` with zero-allocation `PointIter`, and
canonical `LasWriter` — inspired by `gadomski/las-rs` (`las 0.11.3`, MIT).

- **Zero capabilities:** `caps: []`
- **Zero `unsafe` / zero `extern service`:** 100% pure Blood, zero external dependencies (`std` only)
- **Zero-allocation streaming readers:** `Header.parse`, `VlrIter`, `EvlrIter`, `GeoKeyIter`, and `PointIter`
  proven `@budget(max_heap_allocs: 0)` across legacy (0–5) and extended (6–10) formats
- **Universal targets:** Native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports)

## Modules

| Module | Scope |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `LasError` (30 variants), `ByteSpan`, LE float helpers, fixed-width ASCII NUL-trimming & case-insensitive compare |
| `header.blood` | `Header` (LAS 1.0–1.4: 227B / 235B / 375B), `Version`, `GlobalEncoding` (GPS time type, waveform internal/external, synthetic return, WKT CRS), `Transform`, `Bounds`, `PointFormatInfo` (formats `0..=10` + explicit `CompressedLazUnsupported` for bit 7 `>= 128`) |
| `vlr.blood` | Zero-copy `@derive(Copy)` `VlrView` (54B header, 56B struct) + `VlrIter`, LAS 1.4 `EvlrView` (60B header, 64B struct) + `EvlrIter`, GeoTIFF `GeoKeyDirectoryTag` (`34735`) / `GeoDoubleParamsTag` (`34736`) / `GeoAsciiParamsTag` (`34737`) decoder (`GeoKeyIter`, `resolve_geokey_value`), and `find_wkt_crs` (`2112`) |
| `point.blood` | Complete ASPRS `Classification` enum (`0..=255`), `ClassificationFlags`, `Color`, `WaveformPacket`, `@derive(Copy)` `RawPoint` & `Point` (with zero-copy `extra_bytes: [u8]`), and `@derive(Copy)` zero-alloc `PointIter` (`next_point`, `next_raw_point`) for all 11 formats (`0..=10`) |
| `writer.blood` | Single-pass canonical `LasWriter` over `std.bytes.Bytes` for LAS 1.0–1.4 (`LasWriterConfig.v1_2` / `v1_4`) with automatic `bounds`, legacy + 64-bit `number_of_point_records`, 5/15 `number_of_points_by_return`, `offset_to_point_data`, VLRs, WKT CRS VLR, and LAS 1.4 EVLRs |

## Feature Parity Matrix vs. `las 0.11.3`

| Capability | `las 0.11.3` (Rust) | `las_lidar v0.1.0` (Blood) |
|---|---|---|
| ASPRS LAS 1.0 / 1.1 / 1.2 / 1.3 / 1.4 headers | Full | Full (`227B` / `235B` / `375B` + header padding) |
| Explicit LAZ bit (`>= 128`) detection | `LaszipNotEnabled` | `LasError.CompressedLazUnsupported` |
| Point Data Record Formats `0..=10` + `extra_bytes` | Full | Full (`extra_bytes: [u8]` zero-copy view) |
| VLRs (54B) & LAS 1.4 EVLRs (60B) | `Vec<Vlr>` (1 EVLR in `Header::new`) | Zero-alloc `VlrIter` & multi-EVLR `EvlrIter` |
| GeoTIFF CRS (`34735`/`34736`/`34737`) & WKT CRS (`2112`) | Full (`Vec`/`String`) | Zero-alloc `GeoKeyIter`, `resolve_geokey_value`, `find_wkt_crs` |
| Canonical LAS 1.2 & 1.4 Writer | `Writer<W>` | `LasWriter` (`std.bytes.Bytes`, auto bounds/counts/offsets) |
| Zero-allocation point streaming | Copies into `PointData` `Vec<u8>` + `Vec<u8>` per `Point` | Proven `@budget(max_heap_allocs: 0)` end-to-end |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`default-features = false`) | Yes (`caps: []`, `0 unsafe`) |

## Quick Usage

### Zero-Allocation LiDAR Streaming Read (`@budget(max_heap_allocs: 0)`)

```blood
@budget(max_heap_allocs: 0)
pub fn mean_ground_elevation(las_bytes: [u8]) -> f64 fails { las_lidar.LasError } {
    let hdr: las_lidar.Header = las_lidar.Header.parse(las_bytes)?
    let pit: las_lidar.PointIter = hdr.points(las_bytes)?
    let sum_z: f64 = 0.0f64
    let ground_n: u64 = 0u64
    loop {
        let .Some(p) = pit.next_point() else { break }
        if p.classification_enum() == .Ground {
            sum_z = sum_z + p.z
            ground_n += 1u64
        }
    }
    if ground_n == 0u64 { 0.0f64 } else { sum_z / ground_n.to_f64() }
}
```

### Canonical LAS 1.4 Writing & Round-Trip

```blood
let tr: las_lidar.Transform = las_lidar.Transform.uniform(0.0078125f64, 512.0f64, 1024.0f64, 64.0f64)
let cfg: las_lidar.LasWriterConfig = las_lidar.LasWriterConfig.v1_4(8u8, tr)
let w: las_lidar.LasWriter = las_lidar.LasWriter.new(move cfg)?
w.add_wkt_crs_vlr("GEOGCS[\"WGS 84\"]")?

let p: las_lidar.Point = las_lidar.Point.xyz(512.5f64, 1025.0f64, 64.25f64)
p.gps_time = .Some(1024.0f64)
p.color = .Some(las_lidar.Color.new(12000u16, 24000u16, 36000u16))
p.nir = .Some(42000u16)
w.write_point(p)?
w.add_evlr("BloodLiDAR", 4001u16, "Telemetry", [1u8, 2u8, 3u8])?

let bytes: Vec<u8> = w.finish()?
let hdr: las_lidar.Header = las_lidar.Header.parse(bytes.view_of())?
```

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

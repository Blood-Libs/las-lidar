# NOTICE

`las_lidar` (`Blood-Libs/las-lidar`) is an independent, clean-room pure Blood
implementation of the ASPRS LAS 1.0–1.4 geospatial LiDAR point cloud binary
format (Public Header Block, VLRs/EVLRs, GeoTIFF/WKT CRS metadata, Point Data
Record Formats 0..=10, and canonical LAS 1.2/1.4 writer).

## Upstream Reference Studied

- **Project:** `las-rs` (`las` crate)
- **Repository:** <https://github.com/gadomski/las-rs>
- **Repository Tag & Commit SHA studied:** `v0.11.3` (`2b2fd08f096375dc4acc53e5c31da6c4e8ca9b7d`)
- **Rust crate benchmarked:** `las` `0.11.3` (crates.io, `default-features = false`)
- **Original Author & Contributors:** Pete Gadomski (`pete.gadomski@gmail.com`) and the `las-rs` contributors
- **Original License:** MIT License

## Standards & Specifications Implemented

- **ASPRS LAS Specification Versions 1.0, 1.1, 1.2, 1.3, and 1.4 (Revision 15):**
  Public Header Block (227B / 235B / 375B), Variable Length Records (54B header),
  Extended Variable Length Records (60B header), Point Data Record Formats 0–10,
  ASPRS Standard LiDAR Point Classes, and Coordinate Reference System VLRs
  (WKT CRS record ID `2112` and GeoTIFF GeoKeyDirectoryTag `34735` / `34736` / `34737`).
  <https://www.asprs.org/divisions-committees/lidar-division/laser-las-file-format-exchange-activities>

This repository contains no code copied verbatim from `las-rs`; all Blood source
files are original implementations written to conform byte-for-byte with the
ASPRS LAS specification and are licensed under the MIT License (see `LICENSE`).

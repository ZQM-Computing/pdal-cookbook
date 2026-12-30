# PDAL Cookbook — inspect and transform geospatial point clouds

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **PDAL cookbook** for point-cloud pipelines, translation, and pgPointCloud ingest. Patterns are drawn from the ZQM fleet's PDAL 2.10.0 installs (bundled with the QGIS stack) and its sample-LAS validation work. It is intended for Geospatial engineers and LiDAR practitioners who move point clouds between files and databases. Validate each pattern against your own data, software versions, and operating environment before adopting it.

Geospatial engineers and LiDAR practitioners who move point clouds between files and databases.

## Status

**Status:** Active, public — five design-stage patterns. CI validates Python/shell syntax, inventory, and static output contracts; PDAL 2.10.0 runtime behavior and pgPointCloud connectivity remain unverified.

**What this repository is:** PDAL patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- PDAL 2.10.0 is the cookbook's compatibility target; PDAL 2.10.2 is the current upstream release as of 2026-12-29
- Python 3.11+ (stdlib only for fixture generators)
- Bash on Linux/macOS/WSL2, or an equivalent shell on Windows
- Optional `libpdal-pgpointcloud` plugin and a separately provisioned PostgreSQL/pgPointCloud server only for pattern 04

## Quickstart

<badge color="warning">No runtime-validated quickstart</badge>

The five patterns are design-stage examples. Some include asserted fixture expectations, but the README explicitly states that PDAL runtime behavior and pgPointCloud connectivity remain unverified. The current workflow checks Python compilation, example inventory/contracts, and shell syntax; it does not execute PDAL against LAS/LAZ data or a database. Start with [pattern 01](examples/01-info/README.md) to review its inputs and expected output, then validate the exact PDAL build and flags in an isolated workspace before treating the commands as operational. No end-to-end runtime result or cleanup behavior is certified here.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|----------------------|
| 01 | [01-info](examples/01-info/README.md) | Written; 12-point count asserted | Inspecting point clouds: counts, bounds, dimensions, and SRS |
| 02 | [02-translate](examples/02-translate/README.md) | Written (design-only) | Translating between LAS, LAZ, and text formats |
| 03 | [03-pipeline-json](examples/03-pipeline-json/README.md) | Written; count/order assertions added | Writing and running PDAL pipeline JSON files |
| 04 | [04-pgpointcloud-writer](examples/04-pgpointcloud-writer/README.md) | Written (design-only) | Writing point-cloud patches into pgPointCloud (see pgpointcloud-cookbook) |
| 05 | [05-full-workflow](examples/05-full-workflow/README.md) | Written (design-only) | End-to-end: file → pipeline → database |

### Repository layout

```text
pdal-cookbook/
├── examples/          # five design-stage patterns with explicit runtime gates
├── tests/             # inventory and isolation regression contracts
├── .github/workflows/ # Python/shell/contract CI
├── README.md
└── LICENSE
```

## Validation

### Validation

The configured workflow compiles Python files, runs the example inventory/contract tests, and checks shell syntax. It does not execute PDAL, validate LAS/LAZ reader/writer behavior, test LAZ codec availability, verify CRS metadata on the fleet runtime, or connect to pgPointCloud. The example-level count/order assertions and design notes are not runtime evidence. The roadmap's runtime and database checks remain outstanding.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The pattern 01 fixture uses generated X/Y/Z values in a local coordinate frame and explicitly treats SRS presence/absence as something to inspect; those values are not georeferenced coordinates. Do not infer a CRS from numeric bounds or assign EPSG:4326 by default. For each real LAS/LAZ input, preserve its declared spatial reference, axis/units, scale/offset, and vertical datum where available. Set writer SRS metadata only when it is supported by source evidence, and reproject explicitly when required. pgPointCloud storage does not by itself establish correct CRS semantics.

## Data provenance and licensing

### Data provenance and licensing

Pattern 01 describes a 12-point synthetic cloud; it is a controlled fixture, not survey/LiDAR evidence. Other patterns are design-stage and do not establish a validated real-data ingest. For real point clouds, record provider/collection, acquisition date, source license, coordinate reference system, vertical datum, classification schema, processing history, and any privacy or critical-infrastructure restrictions. Repository code is MIT-licensed; PDAL, LAS/LAZ codecs, pgPointCloud, PostgreSQL, and source datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

No runtime benchmark is established. The repository does not currently prove throughput, memory use, streaming behavior, LAZ compression performance, patch sizing, database ingest speed, or large-cloud behavior. The small synthetic point fixture is not representative of production point clouds. Benchmark with representative point counts, dimensions, compression, storage, and database configuration before capacity decisions.

## Security

### Security

Treat point-cloud files, pipeline JSON, paths, database connection strings, and metadata as untrusted. Validate input paths and pipeline stages before execution; avoid running arbitrary pipeline definitions with elevated privileges. Use least-privilege database roles for any future pgPointCloud integration, keep credentials outside committed files and shell history, and review coordinates/attributes for sensitive infrastructure or personal-location information before publication. The current static checks do not establish runtime isolation or database security.

## Relationships

### Relationships

- **Database integration target:** [pgPointCloud cookbook](https://github.com/ZQM-Computing/pgpointcloud-cookbook) documents the planned storage/patch-query side; the PDAL writer pattern is not runtime-validated.
- **Geospatial processing:** [GDAL cookbook](https://github.com/ZQM-Computing/gdal-cookbook) covers adjacent raster/vector conversion tooling; it is a documentation relationship.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

### More from this series

- [pgpointcloud-cookbook](https://github.com/ZQM-Computing/pgpointcloud-cookbook) — Point-cloud storage in Postgres, PDAL ingest, patch queries
- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services
- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — Spatial indexing, joins & KNN, SRID management, vector tiles

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented target is PDAL 2.10.0, with Python 3.11 used for static/contract CI. The fleet also records a PDAL 2.10.2 VM, but exact 2.10.0 flag behavior remains to be confirmed. Recheck runtime version, LAS/LAZ driver support, and pgPointCloud writer options before promoting any pattern beyond design stage.

### Roadmap

- Run the temporary-workspace file pipeline against the pinned PDAL 2.10.0 runtime.
- Verify LAZ support and the exact pgPointCloud writer options against the fleet build.
- Add a disposable PostgreSQL/pgPointCloud integration job once safe database credentials and a supported runtime are available.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software, codecs, and datasets retain their own terms.

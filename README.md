# SAGA Cookbook — inspect and validate command-line terrain tooling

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

A **SAGA cookbook** for terrain analysis and geoscientific modeling from the command line. Patterns are drawn from the ZQM fleet's SAGA 9.12.4 installs (bundled with the QGIS stack). It is intended for GIS analysts who run terrain and grid tools in batch. Validate each pattern against your own data, software versions, and operating environment before adopting it.

GIS analysts who run terrain and grid tools in batch.

## Status

**Status:** Active, public — one CLI-inspection pattern implemented. CI exercises missing-binary, empty-output, unrelated-output, and nonzero-but-recognizable help cases with a fake CLI, and checks shell syntax. No SAGA processing algorithm is executed; capture actual CLI output on a host with SAGA installed before claiming runtime validation.

**What this repository is:** SAGA patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- SAGA 9.12.4 (saga_cmd)
- A DEM for your study area
- Bash

## Quickstart

Pattern 01 is an implemented CLI-inspection script, but SAGA algorithm execution is not validated. With SAGA GIS 9.12.4 (or a compatible install) and `saga_cmd` on `PATH`, run:

```bash
bash examples/01-cmd-basics/inspect-cli.sh build/saga-cli-help.txt
```

Expected output: the script captures non-empty CLI help/usage text in `build/saga-cli-help.txt` and fails if the executable is missing or output is empty. This checks CLI availability only; it does not run a terrain or grid algorithm or prove that specific modules are installed. Review the captured output on the target host. Remove the generated `build/` artifact when finished. No analytical quickstart is implemented yet.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------|---------------------|
| 01 | [01-cmd-basics](examples/01-cmd-basics/README.md) | Implemented; runtime check pending | Check CLI availability and capture help output without assuming module IDs |

Planned patterns, not yet present as repository examples: terrain attributes, hydrology, and grid tools.

### Repository layout

```text
saga-cookbook/
├── examples/01-cmd-basics/  # CLI inspection script
├── tests/             # script/documentation contracts
├── .github/workflows/ # CI
├── README.md
└── LICENSE
```

## Validation

### Validation

The workflow compiles tests, runs example contract tests, and checks shell syntax. CI uses a fake CLI for missing-binary, empty-output, unrelated-output, and recognizable-help cases; it does not execute SAGA GIS or any terrain algorithm. The CLI-inspection script still requires a host with SAGA 9.12.4 to capture actual installed help output. A passing contract test is not runtime evidence for processing modules.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The current CLI-inspection pattern does not process spatial data and therefore establishes no repository-wide CRS, axis order, or units. Future DEM/grid patterns must record the input raster CRS, horizontal and vertical units/datums, grid resolution, nodata handling, and output CRS. Do not infer spatial semantics from SAGA module names or CLI availability; validate each algorithm's parameter and output metadata against the installed version.

## Data provenance and licensing

### Data provenance and licensing

The current pattern captures tool help and does not read or publish a dataset. The README prerequisite mentions a DEM for future processing patterns, but no current example validates one. When adding real data, record source, license, acquisition date, CRS, resolution, vertical datum, and processing lineage. Repository code is MIT-licensed; SAGA GIS and any external datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

No terrain-processing performance or accuracy results are established. CLI help capture does not measure raster size limits, memory use, algorithm throughput, parallelism, or output quality. Planned terrain, hydrology, and grid examples remain absent until their module identifiers, parameters, and outputs are verified against SAGA 9.12.4.

## Security

### Security

Run future processing examples against controlled input/output directories and review command arguments before execution. Do not pass untrusted paths or arbitrary module parameters into privileged automation. Keep credentials and private dataset locations out of committed files and logs; review sensitive elevation or infrastructure data before sharing outputs. Current checks do not establish runtime isolation or data-access controls.

## Relationships

### Relationships

- **Related analytical methods:** [GRASS cookbook](https://github.com/ZQM-Computing/grass-cookbook) and [WhiteboxTools cookbook](https://github.com/ZQM-Computing/whitebox-cookbook) cover adjacent terrain/hydrology tooling; these are conceptual references, not dependencies.
- **Raster processing:** [GDAL cookbook](https://github.com/ZQM-Computing/gdal-cookbook) documents conversion and reprojection patterns.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

### More from this series

- [grass-cookbook](https://github.com/ZQM-Computing/grass-cookbook) — Geoscientific analysis, terrain, and watershed modeling
- [whitebox-cookbook](https://github.com/ZQM-Computing/whitebox-cookbook) — Terrain and hydrology analysis from the command line
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR conversion, reprojection, and raster/vector utilities

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The documented target is SAGA GIS 9.12.4 bundled with the QGIS stack; Python 3.11 is used for contract CI. Recheck the installed `saga_cmd` version and module inventory on each target host before using version-specific commands. Algorithm examples remain planned until runtime output is recorded.

### Roadmap

- Add a deterministic synthetic-grid terrain example, pin its SAGA module identifier and assert output creation.
- Add hydrology and grid-processing examples only after their CLI parameters and output semantics are verified against SAGA 9.12.4.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.

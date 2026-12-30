# Installation and runtime prerequisites

## Recommended isolated installation (Windows, macOS, Linux)

PDAL is a native C++ geospatial application with GDAL/PROJ/GEOS and format-codec dependencies. Do not attempt to install it with `pip install pdal`; PDAL's official packaging guidance uses Conda/Conda-Forge for cross-platform binaries. Use a dedicated environment, not Conda's `base`.

The cookbook's original compatibility target is PDAL 2.10.0. PDAL 2.10.2 is the current upstream release as of 2026-12-29. The cookbook has not yet established that all five patterns work unchanged on 2.10.2; use this current package as an installable runtime candidate, but preserve the version distinction in test evidence.

Install Miniforge/Conda using its official instructions, then:

```bash
conda create --yes --name pdal-cookbook --channel conda-forge python=3.11 pdal=2.10.2
conda activate pdal-cookbook
python --version
pdal --version
pdal --drivers
```

The environment includes the PDAL command-line application and its Conda-managed native dependencies. Keep it isolated from QGIS, system GDAL, and other PDAL builds to avoid PATH and shared-library conflicts. Record OS, architecture, Conda solver output, package versions, and the driver list.

Official references: [PDAL download/install documentation](https://pdal.io/en/stable/download.html), [Conda-Forge PDAL package](https://anaconda.org/conda-forge/pdal), and [Conda-Forge libpdal package](https://anaconda.org/conda-forge/libpdal).

## Optional pgPointCloud writer

Pattern 04 uses `writers.pgpointcloud`; the base PDAL install is not sufficient unless that driver is present. The Conda-Forge channel publishes a separate `libpdal-pgpointcloud` package. Install the matching build into the same environment only when this integration is required:

```bash
conda install --yes --name pdal-cookbook --channel conda-forge libpdal-pgpointcloud=2.10.2
conda run --name pdal-cookbook pdal --drivers
```

Confirm that `writers.pgpointcloud` appears in the installed driver's list before attempting the writer pattern. The target PostgreSQL server must separately have compatible PostgreSQL, PostGIS, and pgPointCloud extension versions installed. This cookbook does not install or provision that database.

**Safety boundary:** Pattern 04 writes data to a database. Do not set its `PGHOST`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, `PGSCHEMA`, or `PGTABLE` variables against any production or shared database. Use only a disposable database and synthetic point fixture after explicitly confirming the server/extension versions and target schema.

## Python and shell requirements

The checked-in fixture generators use Python 3 standard-library modules; no PyPI requirements file is needed for the current patterns. Bash is required for the `run.sh` examples. On Windows, use WSL2 or a compatible Bash environment with the Conda environment activated; native PowerShell execution is not established.

Verify the toolchain before starting:

```bash
python --version
pdal --version
pdal --drivers
bash --version
```

## LAS/LAZ capability checks

A successful version check does not prove a build can read/write every point-cloud format. Inspect `pdal --drivers` for `readers.las` and `writers.las`, and test LAZ support against a small synthetic fixture in a temporary directory before processing real data. Codec availability differs by distribution/build. Do not assume that every PDAL binary has identical drivers.

## Runtime validation boundary

Start with pattern 01's synthetic point cloud and expected output. Record exact PDAL version, driver list, input fixture hash, output point count, SRS behavior, and temporary-file cleanup. The five patterns remain design-stage; no clean-machine install, LAS/LAZ runtime, codec, or database integration is claimed.

**Status: Conda-based cross-platform install path and optional pgPointCloud plugin documented; runtime and database behavior remain unverified.**

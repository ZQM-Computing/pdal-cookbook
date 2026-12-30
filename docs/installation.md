# Installation and runtime prerequisites

## Required software

The README identifies PDAL 2.10.0, Bash, and sample LAS/LAZ input as prerequisites. The five cookbook patterns are design-stage; current CI checks syntax/inventory/static contracts and does not execute PDAL or validate pgPointCloud connectivity.

Install PDAL from the official [PDAL installation documentation](https://pdal.io/en/stable/download.html), selecting a package/build for the target OS and architecture. Record exact version, build options, enabled readers/writers, and LAZ codec support. On platforms where the vendor recommends conda-forge or a dedicated package environment, keep PDAL and its native dependencies isolated; do not mix arbitrary GDAL/PROJ/PDAL binaries on PATH.

Verify the selected binary:

```bash
pdal --version
pdal --drivers
```

A version check alone does not establish LAS/LAZ reader/writer capability. Confirm the required driver names and codecs on the exact build before using real data.

## Runtime validation boundary

Start with pattern 01's documented input/expected output and a synthetic point cloud. Validate the exact commands and output against PDAL 2.10.0 in an isolated workspace. Do not connect to a live pgPointCloud database; that integration remains unverified and requires a separately provisioned disposable PostgreSQL/PostGIS/pgPointCloud target.

**Status: PDAL 2.10.0 vendor installation and capability checks documented; processing and database integration remain unverified.**

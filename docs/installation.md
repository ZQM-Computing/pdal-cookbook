# Installation and runtime prerequisites

## Required software

The five patterns target PDAL 2.10.0, Bash, and Python 3 for fixture generation and assertions. They are design-stage examples; current static checks do not execute PDAL, verify LAS/LAZ codec support, or test pgPointCloud connectivity.

Install PDAL from the official [PDAL installation documentation](https://pdal.io/en/stable/download.html), selecting a package/build for the target OS and architecture. The project does not currently publish a pinned conda environment, package lock, or tested OS/package matrix. Record the exact PDAL version, build source, enabled readers/writers, GDAL/PROJ linkage, and LAZ codec support. On platforms where the vendor recommends conda-forge or a dedicated package environment, keep PDAL and its native dependencies isolated; do not mix arbitrary GDAL/PROJ/PDAL binaries on PATH.

Verify the selected binary and drivers:

```bash
pdal --version
pdal --drivers
python3 --version
```

A version check alone does not establish LAS/LAZ reader/writer capability. Confirm the required driver names and codecs on the exact build before using real data. In particular, pattern 02 requires a working LAZ reader and writer; the fleet's PDAL 2.10.0 LAZ capability remains unverified.

## Pattern prerequisites

- **01 — Info:** PDAL with text reader and LAS writer; Python 3; Bash.
- **02 — Translate:** pattern 01's generated LAS plus PDAL with LAS, LAZ, and text drivers; LAZ codec support is a hard prerequisite, not an optional warning.
- **03 — Pipeline JSON:** PDAL with text reader, LAS writer/reader, and text writer; Python 3; Bash.
- **04 — pgPointCloud writer:** PDAL build containing `writers.pgpointcloud`; PostgreSQL with compatible PostGIS and pgPointCloud extension; network access to that database; Bash and Python 3. This is a separate integration environment, not part of the local-only patterns.
- **05 — Full workflow:** inspect its individual runbook before use; it combines file and database prerequisites and is not runtime-validated.

The repository does not provide a verified universal installer command for PDAL 2.10.0. Use the official package/vendor route for the target OS, then record the resolved package/build and driver list.

## Safe local validation

Start with pattern 01's synthetic fixture in a disposable working copy. Run the scripts from their documented directories, not from a production data directory. The scripts create local files; review each script's temporary/output paths before execution. Do not substitute real LiDAR data until CRS, vertical datum, dimensions, privacy, and source rights are understood.

For pattern 02, stop if the exact PDAL build lacks the required LAZ codec. Do not rename files or silently skip the compression step.

## pgPointCloud database integration — explicit safety gate

Pattern 04 is not a harmless local install check. Its script connects to the database specified by `PGHOST`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, `PGSCHEMA`, and `PGTABLE`, then invokes `writers.pgpointcloud` against the configured target. The script does not create or verify a disposable database, does not prove that the target table is empty, and does not define safe append/replacement semantics. A successful run can mutate the target table.

**Do not run pattern 04 against production, shared, or valuable databases.** Only use a disposable PostgreSQL/PostGIS/pgPointCloud instance, a dedicated least-privilege role, and a newly created test schema/table whose contents may be discarded. Confirm the target identity and table before running. Do not use production credentials or place secrets in source files, command-line arguments, shell history, or logs.

The script renders connection values into a temporary pipeline JSON file. Although the script removes its temporary directory on exit, credentials briefly exist in that file; run only on a trusted isolated host with a private temporary directory and no untrusted local users. Prefer credentials injected by a protected local secret manager/environment. Do not interpret the script's “PASS” message as a verified row/patch-count assertion: the script itself says to verify patch count and duplicate behavior separately.

## Verification

For local patterns, verify `pdal --version`, required drivers, and Python fixture imports before execution. Compare generated outputs against the pattern's expected point counts and dimensions. Record exact OS/architecture, PDAL build, codec availability, Python version, command, and output.

For pgPointCloud, separately verify extension versions, writer option names, patch count, point count, and repeat-run behavior on the disposable database. The cookbook's current script does not assert these database outcomes.

## Validation status

**Status: vendor installation route and capability checks documented; no package installation, PDAL execution, LAZ codec test, or database integration test has been performed in this audit.** Static CI is not runtime proof.

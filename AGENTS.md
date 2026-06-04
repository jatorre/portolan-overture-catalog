# AGENTS.md — guide for AI agents

This repository **is a git-backed Portolan spatial-data catalog**: one publisher, defined as
git-tracked STAC metadata, served as static files on object storage. No server, no API keys.
Read `catalog.json` for this catalog's endpoint, extensions, and child collections.

- **Spec:** STAC 1.1.0 + the git-backed-catalog extension
  (`https://portolan-sdi.github.io/git-backed-catalog/v1.0.0/schema.json`) on the root catalog,
  and the Portolan Iceberg extension on collections that map to an Iceberg table.
- **Endpoint (`public_base`):**
  `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-overture-catalog`

## Layout (git holds the definition; the bucket serves it)

- `catalog.json` — root STAC Catalog. `git:repository` / `git:ref` / `git:provider` point back
  here; `links` carry `vcs`, `issues`, and a `monitor` change-feed; `child` links list collections.
- `versions.json` — Portolan version manifest (per-collection current version + asset sizes).
- `<id>/collection.json` + `<id>/versions.json` — one directory per dataset.
- `.portolan/` — Portolan CLI config.

## Datasets

- **`places` — Points of interest (REMOTE).** Overture global Places. The `data` asset is
  **not managed by this catalog** (`portolan:managed: false`, roles `["data","external"]`); its
  `href` is Overture's own public S3 GeoParquet:
  `s3://overturemaps-us-west-2/release/<release>/theme=places/type=place/*`. Read it **in place** —
  there is no local copy and no Iceberg table for it on our bucket.

## How to READ the data (no credentials)

- **Remote GeoParquet (Places):** see `places/collection.json` →
  `portolan:query_hint`. In DuckDB: `CREATE SECRET (TYPE s3, PROVIDER config, REGION 'us-west-2');`
  then `read_parquet('<the data asset href>', hive_partitioning=1)`, pruning with the `bbox`
  struct columns before any spatial predicate.
- **Discover:** the STAC `catalog.json` (this repo / the bucket). A lightweight federation index
  table (`catalog.datasets`) is also published as an Iceberg REST catalog at the endpoint above —
  `ATTACH 'c' (TYPE iceberg, ENDPOINT '<public_base>', AUTHORIZATION_TYPE 'none');` then
  `SELECT * FROM c.catalog.datasets;`. That index is generated; do not hand-edit it.

## How to CONTRIBUTE

- **Fix / extend metadata** → PR editing `catalog.json` or `<id>/collection.json`
  (use the `git:edit_url` on each collection). Keep asset hrefs absolute.
- **Report a problem** → open an issue.

## Conventions — what NOT to do

- Git holds the **definition**; the bucket holds data + generated artifacts. **Never commit parquet.**
- This catalog has **no managed bytes** — Places data lives on Overture's S3, not ours.
- This is an **open, public, anonymous** catalog. Authentication / private data is out of scope.

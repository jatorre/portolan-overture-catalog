# 🌍 Overture Maps Foundation — Portolan catalog

A Portolan spatial-data catalog from **Overture Maps Foundation**: git-sourced metadata, published to object storage as a **static Apache Iceberg REST catalog** + STAC + OGC API - Records + direct download — readable with no server.

**Catalog endpoint (Iceberg REST):** `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-overture-catalog`

## Datasets

| Dataset | What it is | Access |
|---|---|---|
| **Points of interest (Overture Places)** (`places`) | Overture Maps global Places theme: planet-scale points of interest (businesses, amenities, services) with names, categories, and confidence. Cloud-native GeoParquet read in place directly from Overture's own public S3 release (s3://overturemaps-us-west-2/...); the data never leaves Overture's bucket and is not copied here. This Portolan catalog publishes only the discovery metadata and a query hint — DuckDB reads the remote Parquet over httpfs and filters to the area of interest at query time. Planet-scale: bbox is the whole world (data read in place from Overture's public S3). | remote GeoParquet (`read_parquet`) |

## Read it — no credentials, no server

**Discover:** [`catalog.json`](catalog.json) (STAC) · [`records/catalog.json`](records/catalog.json) (OGC API - Records) · [`index.html`](https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-overture-catalog/index.html) (human view). Direct GeoParquet download links are in the explorer.

## Contributing
Fix or extend the catalog with a **pull request** (edit `portolan.config.json` / `datasets/<id>.json` / the Iceberg metadata, then run `tools/generate_stac.py` + `tools/validate.py`); a merge republishes to the bucket. Data bytes live on the bucket, never in git. See [`AGENTS.md`](AGENTS.md) for the agent-facing guide and the opt-in usage-report channel.

## License
Data: **CDLA-Permissive-2.0 / ODbL (per theme)** (© Overture Maps Foundation). Tooling: Apache-2.0. See [`LICENSE`](LICENSE).

## Part of a federation
One child of the Portolan Helsinki *catalog of catalogs*: `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/catalog/stac.json`


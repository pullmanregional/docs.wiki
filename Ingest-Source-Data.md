Before the [Ingest pipeline](https://github.com/pullmanregional/docs/wiki/Ingest-Operations) runs, source data is extracted from multiple data sources.

### Data Lake ###

* The "Data Lake" is simply files on the network drive under `EpicReports/Sources`
* Extracts are performed daily by the `prh-warehouse/export` project
* Most extracts are full data sets. For example, the entire `encounters` table is exported daily
* Some tables are too large to export daily. Exports for these are triggered manually. See [Backfill](#Backfill).

### Backfill ###

Tables that are too large to extract daily are extracted incrementally into separate files. 

For example, `charges` are partitioned by charge post date and stored as `epic/charges/charges-2023.csv`, etc. Only the latest two months are extracted daily. Older data is extracted in the backfill process.

To run the backfill extraction process:

* Log in directly as `prefect` on the Prefect Worker VM
* `git clone`, `git pull`, and `git submodule update --init --recursive` the `prh-warehouse` project. It already exist under `/home/prefect/prh-warehouse`.
* Update dependencies: `uv sync`
* Run backfill extraction: `bin/export-backfill.sh`
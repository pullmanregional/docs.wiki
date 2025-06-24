Before the [Ingest pipeline](https://github.com/pullmanregional/docs/wiki/Ingest-Operations) runs, source data is extracted from multiple data sources. As of 6/2025, this only includes Epic. In the future, it will include others such as Workday.

### Data Lake ###

* The "Data Lake" is simply files on the network drive under `EpicReports/Sources`
* Extracts are performed daily by the `prw-exporter` project
* Most extracts are full data sets. For example, the entire `encounters` table is exported daily
* Some tables are too large to export daily. Exports for these are triggered manually. See [Backfill](#Backfill).

### Backfill ###

Tables that are too large to extract daily are extracted incrementally into separate files. 

For example, `charges` are partitioned by charge post date and stored as `epic/charges/charges-2023.csv`, etc. Only the latest two months are extracted daily. Older data is extracted in the backfill process.

To run the backfill extraction process:

* Log in directly as `prefect` on the Prefect Worker VM
* `git clone`, `git pull`, and `git submodule update --init --recursive` the `prw-exporter` project. It already exist under `/home/prefect/prw-exporter`.
* Update dependencies: `pipenv install`
* Ensure the active Prefect profile is authenticated with the server: `pipenv run prefect profile ls` and `pipenv run prefect profile inspect`
* Ensure the Caboodle connection block `prw-caboodle-db-conn` is defined in Prefect
* Run backfill extraction: `bin/backfill.sh`
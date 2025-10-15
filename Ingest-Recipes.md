### Ingest a New Epic Table

1. Add a new SQL script to `prw-exporter` to write the data to a file.

   ```
   git clone --recurse-submodules https://github.com/pullmanregional/prw-exporter.git
   cd prw-exporter/sources/epic/

   # Add a SQL script to sql/
   # Metadata fields can be specified in the comments at the top of the file using key=value.
   # For an example, see sql/availability.sql, which uses "source=clarity" to read from Clarity instead of Caboodle.
   touch sql/table-to-ingest.sql
   ```

1. Execute the script in GitHub Actions. In prod, trigger one of the [`Export Source - ...` workflows](https://github.com/pullmanregional/prh-warehouse/actions). In dev, run:

   ```
   bin/sources-dev.sh
   ```

1. Update table definition in `prh-warehouse/prw_common/model/prw_*model.py` to include the new table or columns

1. Add or update `prh-warehouse/ingest/ingest_*.py` to ingest the new file

1. Update `prh-warehouse/ingest/main.py` to include executing the new `ingest_*` script.

### Create a New Datamart

We will use a new Streamlit dashboard as an example application.

1. Copy the template for a new Streamlit dashboard project

   ```
   git clone --recurse-submodules https://github.com/ pullmanregional/dashboards.git
   cd dashboards/streamlit
   cp -r template mydashboard
   ```

2. Create a standard `ingest/` directory if your project doesn't have one. The Streamlit project template includes this.

   ```
   mkdir ingest
   vim ingest/.env.dev
   vim ingest/.dev.prod
   vim ingest/ingest_datamart.py

   # Update ingest_datamart to read from the main PRW data warehouse and output the datamart database
   ```

3. Create a GitHub Actions workflow and add it to the main pipeline. In the `prh-warehouse` project:

   ```
   cd .github/workflows

   # Use one of the existing datamart workflows as a template, updating it with the correct project/paths
   cp datamart-finance.yml datamart-mydashboard.yml
   vim datamart-mydashboard.yml

   # Update main pipeline workflow to include it. Look for run-ingest-datamarts under jobs.
   vim pipeline.yml
   ```

4. Push changes to both the new application and `prh-warehouse` projects. You can now execute the new datamart ingest process on the [GitHub Actions page](https://github.com/pullmanregional/prh-warehouse/actions) and it is also executed as part of the scheduled data ingest pipeline.

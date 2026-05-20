### Ingest a New Epic Table

1. Add a new SQL script to `prh-warehouse/export/sql` to write the data to a file.

   ```
   git clone --recurse-submodules https://gitlab.com/pullmanregional/prh-warehouse.git
   cd export/epic/

   # Add a SQL script to sql/
   # Metadata fields can be specified in the comments at the top of the file using key=value.
   # For an example, see sql/availability.sql, which uses "source=clarity" to read from Clarity instead of Caboodle.
   touch sql/table-to-ingest.sql
   ```

1. Update table definition in `prh-warehouse/prw_common/model/prw_*model.py` to include the new table or columns

1. Add or update `prh-warehouse/ingest/ingest_*.py` to ingest the new file

1. Update `prh-warehouse/ingest/main.py` to include executing the new `ingest_*` script.

### Create a New Datamart

We will use a new Streamlit dashboard as an example application.

1. Copy the template for a new Streamlit dashboard project

   ```
   git clone --recurse-submodules https://gitlab.com/pullmanregional/prh-dashboards.git
   cd streamlit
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

3. Create a Gitlab Pipeline step and add it to the main pipeline. In the `prh-warehouse` project:

   ```
   cd ${PRW_HOME} 
   vim .gitlab-ci.yml
   ```
Remember you can copy paste your YAML to the editor in a browser to verify that it is syntactically correct before committing it.  

4. Push changes to both the new application and `prh-warehouse` projects. You can now execute all or parts of the ingest process on the [Gitlab Pipeline page](https://gitlab.com/pullmanregional/prh-warehouse/-/pipelines) and it is also executed as part of the scheduled data ingest pipeline.

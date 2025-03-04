### Ingest a New Epic Table ###

1. Add a new SQL script to `prw-exporter` to write the data to a file.

    ```
    git clone --recurse-submodules https://github.com/pullmanregional/prw-exporter.git
    cd prw-exporter/sources/epic/

    # Add a SQL script to sql/. Metadata fields can be specified in the comments at the top of the file using key=value.
    touch sql/table-to-ingest.sql
    ```

1. Execute the script using Prefect. In prod, trigger the deployment `prh-sources-epic`. In dev, run:

    ```
    cd prefect
    pipenv install
    export PRW_ENV=dev                  # Set this so env vars are read from .env.dev
    pipenv run prefect profile use dev  # Start and run against a temp prefect server

    PRH_SOURCES_EPIC_INPUT_CONN='<Caboodle connection string>' pipenv run flow.py
    ```

1. Update table definition in `prh-warehouse/prw_common/model/prw_*model.py` to include the new table or columns

1. Add or update `prh-warehouse/ingest/ingest_*.py` to ingest the new file

1. Update `prw_ingest()` in `prh-warehouse/prefect/prw_ingest.py` to execute the script


### Create a New Datamart ###

We will use a new Streamlit dashboard as an example application.

1. Copy the template for a new Streamlit dashboard project

```
git clone --recurse-submodules https://github.com/pullmanregional/streamlit.git
cd streamlit
cp -r template mydashboard
```

2. Create a standard `prefect/` directory if your project doesn't have one. The Streamlit project template includes this.

```
mkdir prefect
touch prefect/Pipfile
touch prefect/.env.dev
touch prefect/.dev.prod
touch prefect/flow.py
touch prefect/ingest_datamart.py
```
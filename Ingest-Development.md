## Entrypoints ##

### Main Pipeline ###

The main pipeline is defined in .gitlab-ci.yml on Gitlab. The .gitlab-ci.yml defines the Jobs that need to be ran as part of the Pipeline using the Gitlab Runner. The Gitlab Runner is hosted onsite on the Finance VM.  
* This Pipeline has a schedule define in Gitlab that triggers the Gitlab Runner's execution
* The .gitlab-ci.yml file can contain multiple Jobs for each ingest stage
* Stages execute sequentially. Jobs within each stage execute in parallel with `asyncio` unless otherwise defined.  
* Jobs within each stage are launched via a shell command

Production:
* Scripts execute in a virtual environment (venv), managed by `uv`
* `uv` handles setting up the dependencies for the virtual environment. That way if we need to use a different library version or a separate library all together, we only load the correct versions and ones that are needed. 
* `.env.prod` gets loaded in as a command. The command is defined in .gitlab-ci.yml and is read before running each stage in the pipeline. 

Locally:
* Scripts execute in a virtual environment (venv), managed by `uv`
* `uv` handles setting up the dependencies for the virtual environment. That way if we need to use a different library version or a separate library all together, we only load the correct versions and ones that are needed. 
* We use launch.json to define the command line arguments to run each python file. 

### Stage 1 - Export ###

Is located in [`prh-warehouse/export`](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main/export)
Within this directory there is a directory for each data source such as "/epic".

In this stage we run each sql script against Clarity or Caboodle. The result gets written to a .csv file that matches the name of the .sql file that was ran. That .csv file lives in the ~/data/ directory in production or ${workspaceFolder}/data/ locally.

We currently do not have any api calls sourcing data but those will follow a similar workflow of gathering data and writ${workspaceFolder}/data/ting it to a .csv. 

### Stage 2 - Ingest ###

The files are primarily located in [`prh-warehouse/ingest`](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main/ingest)

There are two steps that execute in Main.py here
* run_ingest
  * Handles the ingestion of the .csv files from the export stage, stage 1, into the azure database in production or sqlite file for development.
* run_transform
  * Handles the transformations data from run_ingest step. It places transformed data back into the azure database in production or sqlite file for development. 

### Stage 3 - Data warehouse ### 

Datawarehouse subflows, which create application-specific datamarts, are co-located with the target application.
* Scripts to run are defined in [`prh-warehouse/datamart`](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main/datamart) and executed by the Pipeline
* For script examples, look in the `prefect/` directories within [individual Streamlit projects](https://github.com/pullmanregional/streamlit)

### Stage 4 - Reports ### 

Report subflows, which create specific reports for departments, are co-located with the target application.
* Scripts to run are defined in [`prh-warehouse/report`](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main/report) and executed by the Pipeline

## Dependencies ##

Dependencies are managed in `uv`

For local development, you use `uv` the exact same way the pipeline does as you will see in the pipeline yaml `.gitlab-ci.yml`. `launch.json` is used to debug the code locally. You will see the `uv run python <script>.py` commands in `launch.json` file. `uv run python <script>.py` builds the .venv and gathers dependencies and executes the code. This keeps the way we build our venv and dependencies consistent from development to production.

## Configuration ##

In production, we use environmental variables and arguments defined in `.gitlab-ci.yml` to parameterize their behavior. See the [section below](#environments-and-secrets) for how environment variables and secrets are managed.

In general:

* Gitlab Runners are configured by environmental variables, command line arguments, and Gitlab secrets. `.gitlab-ci.yml` defines what is being used. 

### Gitlab Runners, Pipelines, and Jobs) ###
Every directory that executes using the Gitlab Pipeline define in `.gitlab-ci.yml` will have two .env files:

* `.env.prod`: which defines the execution environment for prod
* `.env.dev`: loaded during local development. Update this file as needed while working locally.

The Gitlab Pipeline define in `.gitlab-ci.yml` handles that .env file to use for the flow. You may need to run `source .env.dev` while working locally. 

The env files are read using `source .env.dev` as defined in each step of the Gitlab Pipeline. Configuration that needs to be passed on, such as a dataset's source data directory, are given as command line arguments to the ingest script(s). These can be found for production in the pipeline yaml `.gitlab-ci.yml` or locally in `launch.json`.

The env vars that are shared in common across all Prefect flows are:

* `PRW_ENV`: `prod` or `dev`
* `PRW_CONN`: connection string for the main PRW database

This pattern applies to both the main ingest flow and the datamart ingest flows.


### Ingest Scripts ###

The main ingest scripts live in `prh-warehouse/ingest/`. Stage 1 scripts are named `ingest_*.py` and stage 2 scripts are named `transform_*.py`. Stage 3, or datamart ingest scripts, are co-located with their Prefect flow. The Prefect flow script is named `prefect/flow.py`, and the ingest script is named `prefect/ingest_*.py`.

Configuration is provided to these scripts by command line arguments. Common command line arguments are defined in `prw_common/cli_utils.py` and include:

* `-prw`/`--prw`: connection string for the main PRW database
* `-prwid`/`--prwid`: connection string for the PRW ID database
* `-i`/`--in`: path to input data file or directory
* `-o`/`--out`: path to output data file or directory

## Environments and Secrets ##

The multiple levels of indirection through Prefect Deployment → Prefect Server → Prefect Worker → Ingest Flow → Staged Subflows → Scripts makes tracking environments and secrets difficult. Here is a complete table:

| Content | Location | Notes |
| :--- | :--- | :--- |
| Secrets | [Prefect Secret Blocks](https://docs.prefect.io/v3/develop/blocks#built-in-blocks) | eg. GitHub credentials, ODBC connection string | 
| Prefect deployment script | None | Can be run anywhere after logged into Prefect Cloud. Does not depend on external env. |
| Prefect Worker | systemd definition file under `/etc/systemd/system/prefect-worker-ingest.service` | Runs python from pyenv shim, which was set up interactively by installing python via `pyenv` for the `prefect` user |
| Main Ingest flow: `prh-warehouse/prefect/prw_ingest.py` | <ul><li>[`prh-warehouse/prefect/.env.prod`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env.prod)<br><li>Prefect Secret Blocks</ul> |  We use `.env.prod`, not `.env`.<br>Every prefect flow loads `.env` on execution. Once an env var is set, [`load_dotenv()`](https://saurabh-kumar.com/python-dotenv/) doesn't override it when loading additional files, so environment specific configuration, like `.env.prod` would not be set. |
| Stage 1 and 2 subflows in [`prh-warehouse/ingest`](https://github.com/pullmanregional/prh-warehouse/tree/main/ingest) | [`prh-warehouse/prefect/.env.prod`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env.prod) | These flows don't get their own env vars. They share the env of `prw_ingest`. They get their configuration as command line args. |
| Datamart (ie. application-specific) subflows | Each application, in `prefect/.env.prod` | eg. [Streamlit apps](https://github.com/pullmanregional/streamlit/tree/main/explore/prefect) |

#### Virtual Environments for Datamart Ingest ####

Ingest scripts (including the stage 1 and 2 scripts under [`prh-warehouse/ingest`](https://github.com/pullmanregional/prh-warehouse/tree/main/ingest)), are run in virtual environments managed by `pipenv`. The Prefect subflows that create application-specific datamarts are also run by `pipenv`.

This requires `pipenv install` for initialization, and special handling is required to make sure the environments are reused. This is because:
  * By default, `pipenv` creates a venv based on the path
  * Application specific subflows clone the source repository to a temporary location, which would mean a new venv is created and persisted for each subflow execution
  * To reuse the venv, the environmental variables [`PIPENV_CUSTOM_VENV_NAME`](https://pipenv.pypa.io/en/latest/virtualenv.html) and [`PIPENV_IGNORE_VIRTUALENVS`](https://pipenv.pypa.io/en/latest/configuration.html#pipenv.environments.Setting.PIPENV_IGNORE_VIRTUALENVS) are set in the Prefect flow that calls the ingest script.
  * Every application will have a namespaced env var defined in `prefect/.env.prod` that sets the venv name. For example, refer to one of the [streamlit application ingest scripts](https://github.com/pullmanregional/streamlit/blob/main/finance/prefect/.env.prod)
  

## Local Testing ##

### Prefect local server ###

When running locally, you can run against a temporary Prefect server each time a workflow is executed by setting up a Prefect profile.

```
# The default Prefect profile is named "ephemeral".
# If PREFECT_SERVER_ALLOW_EPHEMERAL_MODE=true and PREFECT_API_URL, PREFECT_API_DATABASE_CONNECTION_URL, and PREFECT_API_KEY are not set,
# then Prefect runs to run a temporary server when starting workflows.
prefect profile create dev 
prefect profile use dev
prefect config unset PREFECT_API_DATABASE_CONNECTION_URL
prefect -p dev config set PREFECT_SERVER_ALLOW_EPHEMERAL_MODE true

# Print profile settings
prefect profile inspect dev

# Output should be a single configuration setting:
#   Loading .env environment variables...
#   PREFECT_SERVER_ALLOW_EPHEMERAL_MODE='true'
```

To switch back to running against Prefect Cloud, activate the default profile "ephemeral" (or create a new profile
and log in):

```
prefect profile use default
```

**NOTE**: while running an ephemeral server, you may receive a database lock error. As of Prefect 3.2.4, [this can be safely ignored](https://github.com/PrefectHQ/prefect/issues/10956): `sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) database is locked`


### Main Ingest Flow ###
The main ingest data pipeline can be initiated manually by executing [`prw_ingest.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/prw_ingest.py). Set `PRW_ENV=dev` to use the settings in `.env.dev`, which reads / writes locally.

```
cd prh-warehouse/prefect

# Load .env.dev instead of .env.prod, which sets input and output to local files
export PRW_ENV=dev

# Run ingest pipeline. You can add --stage1-only, --stage2-only, and --stage3-only to run specific parts of ingest.
pipenv install
pipenv run python prw_ingest.py
```

**Warning**: if you are logged into Prefect Cloud locally, and `PRW_CONN` is not set in the environment, it will pull the `prw-db-url` secret and write to prod! Also, logs will be sent to Prefect Cloud unless you [specify a different Prefect instance](https://docs.prefect.io/v3/develop/settings-ref#apisettings).

### Individual Ingest Scripts ###

All Stage 1 to 3 ingest scripts are designed to be executable as standalone Python scripts. For example, to ingest patient encounters:

```
# Get a local copy of data to ingest
cd prh-warehouse/ingest
mkdir -p data/encounters
# cp -r <path to encounters data> data/encounters/

pipenv install
pipenv run python ingest_encounters.py -i data/encounters -prw sqlite:///prw.sqlite3 -prwid sqlite:///prw_id.sqlite3

# This will read from data/encounters/, and output is written to prw.sqlite3 and prw_id.sqlite3
```

When running scripts individually, keep in mind that the main data pipeline, [`prw_ingest.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/prw_ingest.py), runs scripts in order, like a dependency graph. This can lead to unexpected results that don't match production:
* For example, [`transform_patient_panel.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/ingest/) expects that [`transform_clean_encounters.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/ingest/) completed, and removed the ID suffixes from the department, encounter type, and provider values.
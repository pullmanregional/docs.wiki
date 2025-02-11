## Entrypoints ##

The main entry point for the ingest data pipeline is at [`prh-warehouse/prefect/prefect_prw_ingest.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/prefect_prw_ingest.py).
* This is the Flow that the Prefect Worker executes on a schedule
* It contains multiple subflows for each ingest stage
* Stages execute sequentially. Subflows in each stage execute in parallel with `asyncio`. 
* Subflows are launched via a shell command

[[Stage 1 and 2|Ingest Design]] are primarily located in [`prh-warehouse/ingest`](https://github.com/pullmanregional/prh-warehouse/tree/main/ingest)
* These subflows are standalone Python scripts. They are **not** dependent on Prefect.
* Scripts execute in a virtual environment (venv), managed by `pipenv`
  * venv dependencies are defined in [`ingest/Pipfile`](https://github.com/pullmanregional/prh-warehouse/blob/main/ingest/Pipfile)
  * To ensure reuse of the venv between runs, the venv name is set in the environment variable `PIPENV_CUSTOM_VENV_NAME`, which is defined in [`prefect/.env.prod`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env.prod). `prefect_prw_ingest.py` reads this file before running `pipenv install` under `ingest/` and launching each subflow.

[[Stage 3|Ingest Design]] subflows, which create application-specific datamarts, are co-located with the target application.
* Scripts to run are defined and executed in [`prefect_prw_ingest.py -> prefect_datamarts.py` by the `DEPLOYMENTS` dict](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/prefect_datamarts.py)
* For script examples, look in the `prefect/` directories within [individual Streamlit projects](https://github.com/pullmanregional/streamlit)
* The subflows follow the same pattern as those in stage 1 and 2:
  * The Prefect flow defined under `prefect/prefect_*.py` executes the actual ingest script `prefect/ingest_*.py`
  * The execution environment is read from `prefect/.env.prod`, which will define things like the source data location

## Dependencies ##

Dependencies are managed in [`prh-warehouse/prefect/Pipfile`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/Pipfile). Dependencies are also listed out on the [[Prefect Operations]] page. 

For local development, you can use a virtual environment to run the ingest pipeline. Use `pipenv` to create the virtual environment. The environment name will be `prefect-prh-warehouse` which is defined in [`prefect/.env`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env):
```
cd prh-warehouse/prefect
pipenv install

# Run ingest commands using pipenv run ...
```

In production, the ingest process is executed by a Prefect Worker, so the user's environment is the ingest execution environment. In this case, dependencies need to be installed into the system python for the user, `prefect`, who owns the Prefect Worker process. Install using `pipenv`:
```
pipenv install --system -v
```

## Environments and Secrets ##

The multiple levels of indirection through Prefect Deployment → Prefect Server → Prefect Worker → Ingest Flow → Staged Subflows → Scripts makes tracking environments and secrets difficult. Here is a complete table:

| Content | Location | Notes |
| :--- | :--- | :--- |
| Secrets | [Prefect Secret Blocks](https://docs.prefect.io/v3/develop/blocks#built-in-blocks) | eg. GitHub credentials, ODBC connection string | 
| Prefect deployment script | None | Can be run anywhere after logged into Prefect Cloud. Does not depend on external env. |
| Prefect Worker | systemd definition file under `/etc/systemd/system/prefect-worker-ingest.service` | Runs python from pyenv shim, which was set up interactively under the `prefect` user |
| Main Ingest flow: `prh-warehouse/prefect/prefect_ingest_prw.py` | [`prh-warehouse/prefect/.env.prod`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env.prod) |  We use `.env.prod` instead of `.env` because Prefect always loads `.env` which interferes with setting the environment by setting `PRW_ENV` |
| Stage 1 and 2 subflows in [`prh-warehouse/ingest`](https://github.com/pullmanregional/prh-warehouse/tree/main/ingest) | [`prh-warehouse/prefect/.env.prod`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env.prod) | eg. `PIPENV_CUSTOM_VENV_NAME`, which defines the virtual environment name |
| Datamart (ie. application-specific) subflows | Each application, in `prefect/.env` | eg. [Streamlit apps](https://github.com/pullmanregional/streamlit/tree/main/explore/prefect).<br>**Warning:** the main process calls subflows as function calls in parallel. Ensure that env var names do not collide. |

#### Virtual Environments for Datamart Ingest ####

Most of the non-prefect specific ingest scripts (including the stage 1 and 2 scripts under [`prh-warehouse/ingest`](https://github.com/pullmanregional/prh-warehouse/tree/main/ingest)), are run in virtual environments managed by `pipenv`. This is the case for the Prefect subflows that create application-specific datamarts.

This require `pipenv install` for initialization. Note, the virtual environment locations need to managed:
  * By default, `pipenv` creates a venv based on the path
  * Application specific subflows clone the source repository to a temporary location, which would mean a new venv is created and persisted for each subflow execution
  * To reuse the venv, the environmental variable [`PIPENV_CUSTOM_VENV_NAME`](https://pipenv.pypa.io/en/latest/virtualenv.html) is defined in the application's `prefect/.env.prod` file
  * `prefect/.venv` is loaded by calling [`load_dotenv()`](https://github.com/theskumar/python-dotenv?tab=readme-ov-file#getting-started) in each the Prefect subflow, `prefect/prefect_*.py`, before calling the actual ingest script `prefect/ingest_*.py`.

## Local Testing ##

### Main Ingest Flow ###
The main ingest data pipeline can be initiated manually by executing [`prefect_prw_ingest.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/prefect_prw_ingest.py). Set `PRW_ENV=dev` to use the settings in `.env.dev`, which reads / writes locally.

```
cd prh-warehouse/prefect

# Load .env.dev instead of .env.prod, which sets input and output to local files
export PRW_ENV=dev

# Run ingest pipeline. You can add --stage1-only, --stage2-only, and --stage3-only to run specific parts of ingest.
pipenv install
pipenv run python prefect_prw_ingest.py
```

Warning, if you are logged into Prefect Cloud locally, it will pull the `prw-db-url` secret and write to prod!
Logs will be sent to Prefect Cloud unless you [specify a different Prefect instance](https://docs.prefect.io/v3/develop/settings-ref#apisettings).

### Individual Ingest Scripts ###
All Stage 1 to 3 ingest scripts can be run as standalone Python scripts. For example, to ingest patient encounters:

```
# Get a local copy of data to ingest
cd prh-warehouse/ingest
mkdir -p data/encounters
# cp -r <path to encounters data> data/encounters/

pipenv install
pipenv run python ingest_encounters.py

# By default, input is read from data/encounters/, and output is written to prw.sqlite3 and prw_id.sqlite3
```

When running scripts individually, keep in mind that the main data pipeline, [`prefect_prw_ingest.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/prefect_prw_ingest.py), runs scripts in order, like a dependency graph. This can lead to unexpected results that don't match production:
* For example, [`transform_patient_panel.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/ingest/) expects that [`transform_clean_encounters.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/ingest/) completed, and removed the ID suffixes from the department, encounter type, and provider values.
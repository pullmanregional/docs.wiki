## Dependencies ##

Because the ingest process is executed by a Prefect Worker, the ingest execution environment is the user's environment. Dependencies should be installed into the system python for the user, `prefect`, who owns the Prefect Worker process.

Dependencies are managed in [`prh-warehouse/prefect/Pipfile`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/Pipfile) and should be installed using `pipenv`:
```
pipenv install --system -v
```

Dependencies are also listed out on the [[Prefect Operations]] page.

## Components ##

The ingest process is divided into 3 stages:

* **Stage 1 (extract)**: ingest raw data to data lake
* **Stage 2 (transform)**: compute common data properties, such as [patient empanelment](https://www.careinnovations.org/resources/part-three-the-four-cut-method/), which are stored back into the main database
* **Stage 3 (load)**: create application-specific datamarts

#### Entrypoints ####

The main entry point is at [`prh-warehouse/prefect/prefect_prw_ingest.py`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/prefect_prw_ingest.py).
* This is the Flow that the Prefect Worker executes on a schedule
* It contains multiple subflows for each ingest stage
* Stages execute sequentially. Subflows in each stage execute in parallel with `asyncio`. 
* Subflows are launched via a shell command

Stage 1 and 2 are primarily located in [`prh-warehouse/ingest`](https://github.com/pullmanregional/prh-warehouse/tree/main/ingest)
* These subflows are standalone Python scripts. They are **not** dependent on Prefect.
* Scripts execute in a virtual environment (venv), managed by `pipenv`
  * venv dependencies are defined in [`ingest/Pipfile`](https://github.com/pullmanregional/prh-warehouse/blob/main/ingest/Pipfile)
  * To ensure reuse of the venv between runs, the venv name is set in the environment variable `PIPENV_CUSTOM_VENV_NAME`, which is defined in [`prefect/.env`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env). `prefect_prw_ingest.py` reads this file before running `pipenv install` under `ingest/` and launching each subflow.

Stage 3 subflows, which create application-specific datamarts, are co-located with the target application.
* For examples, look in the `prefect/` directories within [individual Streamlit projects](https://github.com/pullmanregional/streamlit)
* The subflows follow the same pattern as those in stage 1 and 2:
  * The Prefect flow defined under `prefect/` executes a script under `ingest/`
  * The execution environment is read from `prefect/.env`, which will define things like the source data location

## Environments and Secrets ##

The multiple levels of indirection through Prefect Deployment > Prefect Server > Prefect Worker > Ingest Flow > Staged Subflows > Scripts makes tracking environments and secrets difficult. Here is a complete table:

| Content | Location | Notes |
| :--- | :--- | :--- |
| Secrets | [Prefect Secret Blocks](https://docs.prefect.io/v3/develop/blocks#built-in-blocks) | eg. GitHub credentials, ODBC connection string | 
| Prefect deployment script | None | Can be run anywhere after logged into Prefect Cloud. Does not depend on external env. |
| Main Ingest flow: `prh-warehouse/prefect/prefect_ingest_prw.py` | [`prh-warehouse/prefect/.env`](https://github.com/pullmanregional/prh-warehouse/blob/main/prefect/.env) | `PIPENV_CUSTOM_VENV_NAME`, `PRW_ENCOUNTERS_SOURCE_DIR` |

#### Virtual Environments ####

The main ingest flow and most subflows are run in virtual environments managed by `pipenv`.
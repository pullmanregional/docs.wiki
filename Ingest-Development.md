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

For local development, you use `uv` the exact same way the pipeline does as you will see in the pipeline yaml `.gitlab-ci.yml`. `launch.json` is used to debug the code locally. You must setup and select the proper .venv after building it with 'uv run python <python_file>.py' commands. After doing this once you simply need to select the python interpreter and debug using one of the commands in `launch.json` file. `uv run python <script>.py` builds the .venv and gathers dependencies and executes the code. This keeps the way we build our venv and dependencies consistent from development to production.

## Configuration ##

In production, we use environmental variables and arguments defined in `.gitlab-ci.yml` to parameterize their behavior. See the [section below](#environments-and-secrets) for how environment variables and secrets are managed.

In general:

* Gitlab Runners are configured by environmental variables, command line arguments, and Gitlab secrets. `.gitlab-ci.yml` defines what is being used. 

### Gitlab Runners, Pipelines, and Jobs ###
Every directory that executes using the Gitlab Pipeline define in `.gitlab-ci.yml` will have two .env files:

* `.env.prod`: which defines the execution environment for prod
* `.env.dev`: loaded during local development. Update this file as needed while working locally.

The Gitlab Pipeline define in `.gitlab-ci.yml` handles that .env file to use for the flow. You may need to run `source .env.dev` while working locally. 

The env files are read using `source .env.dev` as defined in each step of the Gitlab Pipeline. Configuration that needs to be passed on, such as a dataset's source data directory, are given as command line arguments to the ingest script(s). These can be found for production in the pipeline yaml `.gitlab-ci.yml` or locally in `launch.json`.

The env vars that are shared in common across all Prefect flows are:

* `PRW_ENV`: `prod` or `dev`
* `PRW_CONN`: connection string for the main PRW database

This pattern applies to both the main ingest, Stage 2, and the datamart, Stage 3, flows.


### Ingest Scripts ###

The main ingest scripts live in `prh-warehouse/ingest/`. Stage 2 ingest scripts are named `ingest_*.py` and transformation scripts are named `transform_*.py`. Stage 3, or datamart ingest scripts, are located in `prh-warehouse/datamart/`.

Configuration is provided to these scripts by command line arguments. Common command line arguments are defined in `prw_common/cli_utils.py` and include:

* `-prw`/`--prw`: connection string for the main PRW database
* `-prwid`/`--prwid`: connection string for the PRW ID database
* `-i`/`--in`: path to input data file or directory
* `-o`/`--out`: path to output data file or directory

## Environments and Secrets ##

The multiple levels of indirection through Gitlab Pipeline → Finance VM → Gitlab Runner → Gitlab Jobs → Ingest Flow → Scripts makes tracking environments and secrets difficult. Here is a complete table:

| Content | Location | Notes |
| :--- | :--- | :--- |
| Secrets | [Gitlab Secrets](https://docs.gitlab.com/ci/secrets/secrets_manager/) | eg. Gitlab credentials, ODBC connection string | 
| Gitlab Pipeline `.gitlab-ci.yml` | None | Can be run anywhere after logged into Gitlab. Does not depend on external env. |
| Gitlab Runner | systemd definition file under `/etc/systemd/system/gitlab-runner.service` | Runs python from pyenv shim, which was set up interactively by installing python via `pyenv` for the `prefect` user |
| Main Ingest flow | <ul><li>`.env.prod`<br><li>Gitlab Secrets</ul> |  We use `.env.prod`, not `.env`.<br>Every Gitlab pipeline loads `.env` on execution. Once an env var is set, [`load_dotenv()`](https://saurabh-kumar.com/python-dotenv/) doesn't override it when loading additional files, so environment specific configuration, like `.env.prod` would not be set. |
| Stage 1 subflow in [`prh-warehouse/ingest`](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main/ingest) | [`prh-warehouse/prefect/.env.prod`](https://gitlab.com/pullmanregional/prh-warehouse/-/blob/main/ingest/.env.prod?ref_type=heads) | These flows don't get their own env vars. They share the env of `prw_ingest`. They get their configuration as command line args. |
| Datamart (ie. application-specific) subflows | Each application, in `<application>/.env.prod` | eg. [Streamlit apps](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main/datamart?ref_type=heads) |

#### Virtual Environments for Datamart Ingest ####

Ingest and datamarts scripts under, are run in virtual environments managed by `uv`.

The Virtual environment is created when you run a uv command when pointed at that uv python interpreter in the directory. 

To add packages to the venv you add them using UV and uv will include them on the next run. 

## Local Testing ##

### Main Ingest Flow ###

Pull the warehouse code to C:\devtools\prh-warehouse\ you can do this by doing the following on a fresh install:
cd C:\
mkdir devtools
cd devtools
git clone https://gitlab.com/pullmanregional/prh-warehouse.git
git submodule update --init --recursive

You can alternatively use your SSH clone if your SSH key is setup within Gitlab. 

Make sure you have uv installed. 
You will need to set the path to your uv install location in the system environment variables path if uv is not found as a terminal command. 
To mirror the windows location that others are using:
pip install uv --target C:\devtools\pythonPackages\

Open a new terminal window or use your existing terminal. 
You can repeat the build steps above for each directory \ingest, \data-mart, \report, \export. 
`cd C:\devtools\prh-warehouse\ingest\`
`uv build`
You now have a .venv file in the path. Be sure this is true do a `dir` to make sure it exists. If it doesn't then troubleshoot uv. 

Now that your .venv is in place. Open your project in VS Code at the root `C:\devtools\prh-warehouse`. 

In your quick access toolbar, enter ">" to get to the "Show and Run Commands >" option. 
Select: "Python Select Interpreter" 
Your first time doing this you need to "Enter interpreter path..." and navigate to C:\devtools\prh-warehouse\ingest\.venv\Scripts\python.exe

You'll now want to copy the data from our file share locally into C:\devtools\prh-warehouse\data\.

With all of those steps complete it is time to test out locally. 

Start with Export. Open C:\devtools\prh-warehouse\ in VS code. Select the Python Interpreter for export. Go to debug on your left-hand spine menu. Run the export script(s) to be sure they export. NOTE: you will need credentials to the data source(s). 

Continue doing the same for ingest, reports, and datamart. Ensure all are working as expected. If you run into any issues let someone know on the Data Analytics team and we can troubleshoot together. 
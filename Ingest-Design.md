## Components ##

The ingest process is divided into 3 stages:

<details open><summary>Diagram</summary>
<img alt="image" src="https://github.com/user-attachments/assets/47f7affc-fd17-4eb8-a2ab-5f3b8a8be1aa">
</details>

* **Stage 1 (extract)**: ingest raw data to data lake
* **Stage 2 (transform)**: compute common data properties, such as [patient empanelment](https://www.careinnovations.org/resources/part-three-the-four-cut-method/), which are stored back into the main database
* **Stage 3 (load)**: create application-specific datamarts

### Stage 1: `prw_ingest` -> `prefect/ingest_*` ###

The Prefect server contains a deployment for the main ingest workflow, named `prw_ingest`, which is run daily. This workflow oversees the execution of stages 1 and 2, both of which are collections of standalone scripts in the `prw_warehouse` repository.

In general, Stage 1 scripts are executed in parallel. Each script is responsible for extracting data from a single source and writing the data to the central Azure SQL database. Minimal transformation of the data is done at this stage. Some simple transformations are applied, which include:

* Partitioning PHI and non-PHI data into separate databases
* Converting column values to the correct data type
* Basic calculations, such as converting DOB to age

### Stage 2: `prefect/transform_*` ###

Once the stage 1 scripts are complete, `prw_ingest` executes stage 2 scripts. In general, these scripts are also executed in parallel, with a few exceptions where specific transformations need to happen in order. For example, provider names need to be transformed into their canonical values before empanelment can be calculated. Ordering these operations is done in code in `prw_ingest` itself.

### Stage 3: `<app>/prefect/flow.py` -> `<app>/prefect/ingest_*` ###

The Prefect server contains a separate deployment for each datamart ingest workflow. In the final stage of the `prw_ingest` workflow, it triggers each datamart ingest workflow, and they are executed by the Prefect worker pool as a normal top-level workflow. The main `prw_ingest` workflow does not depend on or wait for the completion of the datamart ingest workflows.

## Data Model ##

The data model is defined in code as a collection of [SQLModel classes](https://sqlmodel.tiangolo.com/). These classes are used to create the table schema in the warehouse as well as used by the various ingest scripts. These definitions can be found in the [`prw_model` project](https://github.com/pullmanregional/prw-model). This will eventually be published on this wiki in diagram form as well.
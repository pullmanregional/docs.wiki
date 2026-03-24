## Components ##

The ingest process is divided into 3 Steps:

<details open><summary>Diagram</summary>
<img width="616" height="531" alt="Ingest drawio" src="https://github.com/user-attachments/assets/78004995-4957-43af-8d6d-0b4dd41a5b04" />

</details>

* **Step 1 - Stage 2: (extract)**: ingest raw data to data lake
* **Step 2 - Stage 2: (transform)**: compute common data properties, such as [patient empanelment](https://www.careinnovations.org/resources/part-three-the-four-cut-method/), which are stored back into the main database
* **Step 3 - Stage 3: (load)**: Takes place as part of the "Datamart" section of the warehouse

### Step 1 - Stage 2: `/ingest/main.py` -> `~/ingest/ingest_*` ###

Gitlab has a Pipeline which has a Job of Ingest_Sources which gets executed daily using a <a href=https://docs.gitlab.com/runner/>Gitlab Runner</a> that we have hosted on our Finance VM. The Gitlab Runner grabs the Main branch of code and executes the commands defined in the .gitlab-ci.yml file. This is the second step that occurs after successfully running the Export step. 

The Ingest_Sources job oversees the execution of stages 1 and 2, both of which are collections of standalone scripts in the `prw_warehouse/ingest` repository.

In general, Stage 1 scripts are executed in parallel. Each script is responsible for extracting data from a single source and writing the data to the central Azure SQL database. Minimal transformation of the data is done at this stage. Some simple transformations are applied, which include:

* Partitioning PHI and non-PHI data into separate databases
* Converting column values to the correct data type
* Basic calculations, such as converting DOB to age

### Step 2 - Stage 2: `/ingest/main.py` -> `ingest/transform_*` ###

The transform step is part of the execution of the Ingest_Sources Job. Once Stage 1 is complete then this step starts execution. In general, these scripts are also executed in parallel, with a few exceptions where specific transformations need to happen in order. For example, provider names need to be transformed into their canonical values before empanelment can be calculated. Ordering these operations is done in code in `main.py` itself.

### Step 3 - Stage 3: `datamart/*/ingest_datamart.py` ###

<details open><summary>Diagram</summary>
<img width="1212" height="541" alt="Datamart drawio" src="https://github.com/user-attachments/assets/a44f000d-0b98-4599-8e90-9e9bed139995" />
</details>

The Gitlab Pipeline contains a separate Jobs for each datamart ingest workflow. In the final stage of the Pipeline workflow, it triggers each datamart ingest workflow, and they are executed by the Gitlab Runner as a normal top-level workflow. 

## Data Model ##

The data model is defined in code as a collection of [SQLModel classes](https://sqlmodel.tiangolo.com/). These classes are used to create the table schema in the warehouse as well as used by the various ingest scripts. These definitions can be found in the project [`prw_common/model/prw_model.py` project] (https://gitlab.com/pullmanregional/prw_common/). This will eventually be published on this wiki in diagram form as well.
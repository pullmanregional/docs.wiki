## Components ##

The ingest process is divided into 4 Stages:

* **Stage 1: Export**: Gathers data from data sources to csv files
* **Stage 2, step 1: Extract**: Ingest raw data to data lake
* **Stage 2, step 2: Transform**: Compute common data properties, such as [patient empanelment](https://www.careinnovations.org/resources/part-three-the-four-cut-method/), which are stored back into the main database
* **Stage 3: Load**: Create datamarts to supply data to individual dashboards and applications
* **Stage 4: Reports**: Create reports, such as Excel workbooks, based on computed data for individual departments and users

## Orchestration via Gitlab Runner

The components above are executed via a Gitlab CI/CD Pipeline. The pipeline consists of a set of Jobs which gets executed daily using a <a href=https://docs.gitlab.com/runner/>Gitlab Runner</a> that is hosted within our data center. The Gitlab Runner grabs the `main` branch of code and executes the commands defined in `.gitlab-ci.yml`. Each Stage must complete successfully before the next Stage. A Stage can have multiple Jobs that run as part of that stage. 

###  Stage 1: `/export/<source_system>/run_scripts.py` ###

<details open><summary>Diagram</summary>
<img width="616" height="441" alt="Export" src="https://github.com/user-attachments/assets/3676cdb0-9403-4bf7-abb7-89587610b153" />
</details>

In this phase we gather data from source systems. In many cases we plan to tap into SQL directly if we can for consistency. However some systems will only allow access via APIs. We gather the data from the source system and write that data to csv files. This allows us to have truly raw data that with irrelevant data removed. No any major transformations during this step.

### Stage 2, step 1: `/ingest/main.py` -> `~/ingest/ingest_*` ###

<details open><summary>Diagram</summary>
<img width="616" height="531" alt="Ingest drawio" src="https://github.com/user-attachments/assets/fcdbe767-f7cf-4906-808d-f102fc871593" />
</details>

The Ingest_Sources job oversees the execution of steps 2 and 3, both of which are collections of standalone scripts in the `prw_warehouse/ingest` repository.

In general, Stage 1 scripts are executed in parallel. Each script is responsible for extracting data from a single source and writing the data to the central Azure SQL database. Minimal transformation of the data is done at this stage. Some simple transformations are applied, which include:

* Partitioning PHI and non-PHI data into separate databases
* Converting column values to the correct data type
* Basic calculations, such as converting DOB to age

### Stage 2, step 2: `/ingest/main.py` -> `ingest/transform_*` ###

The transform step is part of the execution of the Ingest_Sources Job. Once Stage 1 is complete then this step starts execution. In general, these scripts are also executed in parallel, with a few exceptions where specific transformations need to happen in order. For example, provider names need to be transformed into their canonical values before empanelment can be calculated. Ordering these operations is done in code in `main.py` itself.

### Stage 3: `datamart/*/ingest_datamart.py` ###

<details open><summary>Diagram</summary>
<img width="1212" height="541" alt="Datamart drawio" src="https://github.com/user-attachments/assets/a44f000d-0b98-4599-8e90-9e9bed139995" />
</details>

The Gitlab Pipeline contains a separate Job for each datamart ingest workflow. In Stage 3 of the Pipeline workflow, it triggers each datamart ingest workflow, and they are executed by the Gitlab Runner as a normal top-level workflow. 

###  Stage 4: `/report/*` ###

The reports step generates information that gets written to various reports for leaders to utilize. The majority of these reports are found on the file share that PRH uses. This can be anything from full new files to inserting data into existing datasets. Overall, this is where data gets turned into information that leadership wants to know about in a report format. Dashboard data and data that power users use is housed in the PRH Data warehouses, the S3 buckets seen in the prior stage. 

## Data Model ##

The data model is defined in code as a collection of [SQLModel classes](https://sqlmodel.tiangolo.com/). These classes are used to create the table schema in the warehouse as well as used by the various ingest scripts. These definitions can be found in the project [`prw_common/model/prw_model.py` project] (https://gitlab.com/pullmanregional/prw_common/). This will eventually be published on this wiki in diagram form as well.
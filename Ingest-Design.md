## Components ##

The ingest process is divided into 3 stages:

<details open><summary>Diagram</summary>
<img alt="image" src="https://github.com/user-attachments/assets/6c6dbf23-60a9-4e3a-99e6-e0e99f24385f">
</details>

* **Stage 1 (extract)**: ingest raw data to data lake
* **Stage 2 (transform)**: compute common data properties, such as [patient empanelment](https://www.careinnovations.org/resources/part-three-the-four-cut-method/), which are stored back into the main database
* **Stage 3 (load)**: create application-specific datamarts

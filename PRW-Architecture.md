### Overview ###

At a high level, the data warehouse consists a three main components: an ingest process, the warehouse, and front end interfaces. Supporting components include orchestration, validation, monitoring and logging. The [current architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link) provides an overview of the system.

<details><summary>Component Diagram</summary>
<img width="943" alt="PRH Warehouse Architecture" src="https://github.com/user-attachments/assets/2a3fd7bb-64aa-4737-87a6-66b45be7ab7e" />
</details>
<details><summary>Data Flow Diagram</summary>
<h3>Data Flow</h3>
<img width="801" alt="PRH Warehouse Data Flow" src="https://github.com/user-attachments/assets/a0e42d6a-fb1f-4685-b213-c2c7ada8bff7" />
</details>


### Orchestration ###

The warehouse uses [GitLab Runner](https://docs.gitlab.com/runner/) to schedule and monitor the data pipeline.

<details><summary>Business Requirements</summary>

#### GitLab fulfills these core requirements:

* Initial support for at least 8-10 data sources. As analytics needs grow, will likely increase.
* Low operational complexity with in-data-center security, long term stability, and pricing for a system deployed at a rural hospital with limited resources using [[self Hosted runners|https://docs.gitlab.com/runner/#gitlab-hosted-runners]].
* Observability with automated monitoring and alerting.
* Systems for segregating PHI with a system that handles patient-adjacent information. Runner executes in our local data center.

</details>

An overview of the components is on page 2 of the [architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link).

<details><summary>Diagram</summary>
<img width="969" alt="image" src="https://github.com/user-attachments/assets/23ce8013-a52c-44c8-a365-fc07de057188">
</details>


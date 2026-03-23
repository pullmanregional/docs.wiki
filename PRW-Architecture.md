### Overview ###

At a high level, the data warehouse consists a three main components: an ingest process, the warehouse, and front end interfaces. Supporting components include orchestration and validation, an editorial interface, and monitoring and logging. The [current architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link) provides an overview of the system.

<details><summary>Diagram</summary>
<img width="943" alt="PRH Warehouse Architecture" src="https://github.com/user-attachments/assets/2a3fd7bb-64aa-4737-87a6-66b45be7ab7e" />
</details>


### Orchestration ###

The warehouse uses [GitLab Runner](https://docs.gitlab.com/runner/) to schedule and monitor the data pipeline.

<details><summary>Business Requirements</summary>

#### GitLab fulfills these core requirements:

* Initial support for at least 8-10 data sources. As analytics needs grow, will likely increase.
* Low operational complexity with in data-center security, long term stability, and pricing for a system deployed at a rural hospital with limited resources. [[Self Hosted runners|https://docs.gitlab.com/runner/#gitlab-hosted-runners]] available.
* Observability with automated monitoring and alerting.
* Systems for segregating PHI with a system that handles patient-adjacent information. Runner executes in our local data center.

</details>

An overview of the components is on page 2 of the [architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link).

<details><summary>Diagram</summary>
<img width="881" alt="image" src="https://github.com/user-attachments/assets/5e9457c1-74c3-4c07-8311-1310cb2692e7">
<img width="801" height="1091" alt="Orchestration drawio" src="https://github.com/user-attachments/assets/a0e42d6a-fb1f-4685-b213-c2c7ada8bff7" />
</details>


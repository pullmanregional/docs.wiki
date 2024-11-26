### Overview ###

At a high level, the data warehouse consists a three main components: an ingest process, the warehouse, and front end interfaces. Supporting components include orchestration and validation, an editorial interface, and monitoring and logging. The [current architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link) provides an overview of the system.

<details><summary>Diagram</summary>
<img width="943" alt="image" src="https://github.com/user-attachments/assets/952ad6ba-ad46-4699-a597-2a17a3453193">
</details>


### Orchestration ###

The warehouse currently uses [Prefect](https://docs.prefect.io) to schedule and monitor workflows.

<details><summary>Business Requirements</summary>

#### Prefect fulfills these core requirements:

* Initial support for at least 8-10 data sources. As analytics needs grow, will likely increase.
* Low operational complexity with long term stability and pricing for a system deployed at a rural hospital with limited resources. [[Self Hosted|https://docs.prefect.io/v3/manage/self-host]] and [[Cloud|https://www.prefect.io/pricing]] options available.
* [[Observability|https://docs.prefect.io/v3/automate/index]] with automated monitoring and alerting.
* Systems for segregating PHI with a system that handles patient-adjacent information. [[Prefect Workers|https://docs.prefect.io/v3/deploy/daemonize-processes]] run in our local data center.

</details>

An overview of the components is on page 2 of the [architecture diagram](https://drive.google.com/file/d/1Wa9pcrtSHO6Ker1VGj-Ab4HYA98e1nt-/view?usp=drive_link).

<details><summary>Diagram</summary>
<img width="881" alt="image" src="https://github.com/user-attachments/assets/5e9457c1-74c3-4c07-8311-1310cb2692e7">
</details>
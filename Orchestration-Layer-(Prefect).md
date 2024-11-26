The data warehouse uses Prefect as an orchestration system to scheduling and coordinate ingest and analysis of data from multiple data sources. 

## Additional Information

<details>
<summary>Business Requirements</summary>

### Requirements

Prefect fulfills these core requirements:

* Initial support for at least 8-10 data sources. As analytics needs grow, will likely increase.
* Low operational complexity with long term stability and pricing for a system deployed at a rural hospital with limited resources. [[Self Hosted|https://docs.prefect.io/v3/manage/self-host]] and [[Cloud|https://www.prefect.io/pricing]] options available.
* [[Observability|https://docs.prefect.io/v3/automate/index]] with automated monitoring and alerting.
* Systems for segregating PHI with a system that handles patient-adjacent information. [[Prefect Workers|https://docs.prefect.io/v3/deploy/daemonize-processes]] run in our local data center.
</details>


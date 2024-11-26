## Server ##

Login to the [[cloud interface|https://app.prefect.cloud/auth/sign-in]] using the managing pullmanregional.com email. Email access is required to receive the login link.

## Workers ##

Workers are deployed in local data center. We currently use a single [[daemonized worker process|https://docs.prefect.io/v3/deploy/daemonize-processes]] that is assigned to a single Work Pool named `ingest`.

#### Initial setup ####

* Create a new user account, `prefect`
* Ensure network share access. `mount` is currently run interactively each time the server reset using `/home/prefect/bin/mount-filegroup`. See [[Ubuntu Docs|https://ubuntu.com/server/docs/how-to-mount-cifs-shares-permanently]] to set up auto-mount.
  ```
  sudo apt-get install cifs-utils
  mount -t cifs -o ro,username='<user-with-access>' //<share-ip>/<path-to-share> /home/prefect/<mount-point-for-share>
  ```
* Follow Prefect's [[Daemonize worker processes|https://docs.prefect.io/v3/deploy/daemonize-processes]] instructions through [[Setting up a systemd service for a Prefect worker|https://docs.prefect.io/v3/deploy/daemonize-processes#setting-up-a-systemd-service-for-a-prefect-worker]]. Do not set up a service for .serve.

#### Create a new deployment ####

A [[deployment|https://docs.prefect.io/v3/deploy/index]] in Prefect is more or less equivalent a scheduled process.

* Deployment definitions live in the `prh-warehouse` repo
* Deployments can created/updated from anywhere by executing the `prh-warehouse/prefect/deploy_*.py` scripts
* The Prefect Worker process continues to poll the Prefect Server. It will detect and execute the new deployment by its schedule.
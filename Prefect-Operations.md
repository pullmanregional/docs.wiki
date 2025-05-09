## Server ##

Login to the [[cloud interface|https://app.prefect.cloud/auth/sign-in]] using the managing pullmanregional.com email. Email access is required to receive the login link.

## Workers ##

Workers are deployed in local data center. We currently use a single [[daemonized worker process|https://docs.prefect.io/v3/deploy/daemonize-processes]] that is assigned to a single Work Pool named `ingest`.

### Initial setup ###

* Create a new user account, `prefect`
  ```
  sudo groupadd prefect
  sudo useradd -m -g prefect -G prefect prefect
  sudo passwd -l prefect   # Disable password-based login
  ```
* Ensure network share access. `mount` is currently run interactively each time the server reset using `/home/prefect/bin/mount-filegroup`. See [[Ubuntu Docs|https://ubuntu.com/server/docs/how-to-mount-cifs-shares-permanently]] to set up auto-mount.
  ```
  sudo apt-get install cifs-utils
  mkdir /home/prefect/<mount-point-for-share>
  mount -t cifs -o ro,username='<user-with-access>' //<share-ip>/<path-to-share> /home/prefect/<mount-point-for-share>
  ```
* Follow Prefect's [[Daemonize worker processes|https://docs.prefect.io/v3/deploy/daemonize-processes]] instructions through [[Setting up a systemd service for a Prefect worker|https://docs.prefect.io/v3/deploy/daemonize-processes#setting-up-a-systemd-service-for-a-prefect-worker]]. Do not set up a service for .serve.
  ```
  # Install pyenv to manage Python versions and install python 3. Update .bash_profile per instructions.
  curl https://pyenv.run | bash
  pyenv install 3
  pyenv global 3

  # Install rust, which is required for prefect
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  
  # Install and login to prefect
  pip install prefect
  prefect cloud login -k YOUR_API_KEY

  # Clone the main repository for the worker service file
  git clone https://github.com/pullmanregional/prh-warehouse.git

  # Follow Prefect 3 documentation instructions (link above) to install worker service at prh-warehouse/prefect/prefect-worker-ingest.service
  sudo cp prh-warehouse/prefect/prefect-worker-ingest.service /etc/systemd/system
  sudo systemctl daemon-reload
  sudo systemctl enable prefect-worker-ingest
  sudo systemctl start prefect-worker-ingest

  # Once it is running, you can follow the logs using:
  sudo journalctl -fu prefect-worker-ingest.service
  ```

* Ingest Process Requirements. The processes (i.e. [[Prefect Flows|https://docs-2.prefect.io/latest/concepts/flows/]]) executed by the Prefect Worker will run in the same environment as the Worker as the user `prefect` .

  These are the current requirements to be installed with `apt-get`:

  * `python3`, `git`
  * `mssql-tools18`, `msodbcsql18`: required to connect to Azure SQL. See [[MS Docs|https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?view=sql-server-ver16&tabs=ubuntu18-install%2Cubuntu17-install%2Cdebian8-install%2Credhat7-13-install%2Crhel7-offline]] for more instructions.
  * `alien`, `libaio1`: needed to install Oracle Instant Client rpm

  These Python requirements should be installed using `pip install`:
  ```
  pip install pipenv python-dotenv "prefect[aws,github,shell]"
  ```

  Install the [Oracle Instant Client, Basic Lite version](https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html), using `alien`. SQL*Plus command line client is optional. See [this Gist](https://gist.github.com/bmaupin/1d376476a2b6548889b4dd95663ede58) and [Forum reference](https://help.ubuntu.com/community/Oracle%20Instant%20Client). 
  ```
  wget https://download.oracle.com/otn_software/linux/instantclient/2370000/oracle-instantclient-basiclite-23.7.0.25.01-1.el9.x86_64.rpm
  sudo apt install alien libaio1
  sudo alien -i oracle-instantclient-basiclite-23.7.0.25.01-1.el9.x86_64.rpm
  ```
 
### Create a new deployment ###

A [[deployment|https://docs.prefect.io/v3/deploy/index]] in Prefect is equivalent a scheduled process, like a cron job.

* Deployment definitions live in the `prh-warehouse` repo
* Deployments can created/updated from anywhere by executing the `prh-warehouse/prefect/deploy_*.py` scripts
* The Prefect Worker process continuously polls the Prefect Server. It will detect and execute the new deployment by its schedule.
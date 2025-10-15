## Server

View all workflows on the [Github `prh-warehouse` project page](https://github.com/pullmanregional/prh-warehouse/actions). You must be logged in view logs.

## Runners

[Self-hosted GitHub Actions runners](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners) are deployed in the local data center. We currently use two [daemonized systemd services](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/configure-the-application) that are [configured to the project](https://github.com/pullmanregional/prh-warehouse/settings/actions/runners).

### Initial setup

- Create a new user account. The `prefect` username is legacy from a prior product that was used for orchestration.
  ```
  sudo groupadd prefect
  sudo useradd -m -g prefect -G prefect prefect
  sudo passwd -l prefect   # Disable password-based login
  ```
- Ensure network share access. `mount` is currently run interactively each time the server resets using `/home/prefect/bin/mount-filegroup`. See [Ubuntu Docs](https://ubuntu.com/server/docs/how-to-mount-cifs-shares-permanently) to set up auto-mount.
  ```
  sudo apt-get install cifs-utils
  mkdir /home/prefect/<mount-point-for-share>
  mount -t cifs -o ro,username='<user-with-access>' //<share-ip>/<path-to-share> /home/prefect/<mount-point-for-share>
  ```
- Install runner. Go to the [GitHub project's Settings > Actions > Runners](https://github.com/pullmanregional/prh-warehouse/settings/actions/runners). Click `New self-hosted runner`, and follow the instructions.

  ```
  # Install runner package
  mkdir actions-runner-1 && cd actions-runner-1
  curl -o actions-runner-osx-x64-2.329.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.329.0/actions-runner-osx-x64-2.329.0.tar.gz
  tar xzf ./actions-runner-osx-x64-2.329.0.tar.gz

  # Connect runner to project
  ./config.sh --url https://github.com/pullmanregional/prh-warehouse --token <provided toekn>
  ```

- Create runner service. Follow GitHub's [Configuring the self-hosted runner application as a service](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/configure-the-application) instructions to set up the systemd service.

  ```
  sudo ./svc.sh install prefect
  sudo ./svc.sh start
  sudo ./svc.sh status

  # You can also follow the logs using:
  sudo journalctl -fu actions.runner.pullmanregional-prh-warehouse.<Runner name from installation>.service
  ```

- Install **at least two** runner instances. Repeat the "Install runner" and "Create runner service" steps. The main pipeline workflow spawns child workflows and polls for their completion. Polling occupies one the runners while the second runner executes the child workflow.

- Ingest Process Requirements. The GitHub Actions runners execute under the user specified when executing `svc.sh install <user>`.

  These are the current requirements to be installed with `apt-get`:

  - `python3`, `git`
  - `mssql-tools18`, `msodbcsql18` which are required to connect to Azure SQL. See [MS Docs](https://learn.microsoft.com/en-us/sql/connect/odbc/linux-mac/installing-the-microsoft-odbc-driver-for-sql-server?view=sql-server-ver16&tabs=ubuntu18-install%2Cubuntu17-install%2Cdebian8-install%2Credhat7-13-install%2Crhel7-offline) for more instructions.
  - `alien`, `libaio1` which are needed to install Oracle Instant Client rpm

  Install the [`uv` package manager](https://docs.astral.sh/uv/) after installing python:

  ```
  pipx install uv
  ```

  Install the [Oracle Instant Client, Basic Lite version](https://www.oracle.com/database/technologies/instant-client/linux-x86-64-downloads.html), using `alien`. SQL\*Plus command line client is optional. See [this Gist](https://gist.github.com/bmaupin/1d376476a2b6548889b4dd95663ede58) and [Forum reference](https://help.ubuntu.com/community/Oracle%20Instant%20Client).

  ```
  wget https://download.oracle.com/otn_software/linux/instantclient/2370000/oracle-instantclient-basiclite-23.7.0.25.01-1.el9.x86_64.rpm
  sudo apt install alien libaio1
  sudo alien -i oracle-instantclient-basiclite-23.7.0.25.01-1.el9.x86_64.rpm
  ```

### Create a Workflow

A [GitHub Action workflow](https://docs.github.com/en/actions/get-started/understand-github-actions#workflows) in this project is a scheduled process, like a cron job.

- Workflow definitions live in the `prh-warehouse` repo
- View all workflows in the project's [Actions page](https://github.com/pullmanregional/prh-warehouse/actions)
- Create/update workflows by modifying the YAML files in [.github/workflows](https://github.com/pullmanregional/prh-warehouse/tree/main/.github/workflows). [`pipeline.yml`](https://github.com/pullmanregional/prh-warehouse/blob/main/.github/workflows/pipeline.yml) defines the main data ingest pipeline.

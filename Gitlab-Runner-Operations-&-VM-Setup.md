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
- Ensure network share access. Mounting drives now occurs permanently through `/etc/fstab` using a service account named `svc-smb-finvm` managed by IT. See [Ubuntu Docs](https://ubuntu.com/server/docs/how-to-mount-cifs-shares-permanently) to set up permanent auto-mount.
  ```
  sudo apt-get install cifs-utils

  #contains the username, password, and domain for the connection to the file share(s). 
  /home/prefect/.smbcredentials 

  #on the .smbcredentials file to limit the scope of access to the prefect user.
  chmod 600  
  mkdir /home/prefect/<mount-point-for-share>

  #find the user ID of the prefect user. Currently 1002. 
  cat /etc/passwd 

  #make a backup of the /etc/fstab for rollback if needed
  sudo cp /etc/fstab /etc/fstab.bak 
  sudo vim /etc/fstab
  # update the fstab file with this; update the paths and the user ids. 
  //filegroups.prh.pullmanregional.org/groups/Dashboard /home/prefect/Dashboard cifs credentials=/home/prefect/.smbcredentials,iocharset=utf8,uid=1002,gid=1002,x-systemd.automount,nofail 0 0

  #Verify updates are working and reload
  # to test the new mounts
  sudo mount -a 
  # to check for invalid UUIDs, filesystem types, or mount points.
  sudo findmnt --verify 
  # or blkid to ensure the UUIDs in /etc/fstab match the actual partition UUIDs.
  lsblk -f 
  # **ONLY IF THERE ARE NO ERRORS** to update the system manager with the new fstab changes
  sudo systemctl daemon-reload 
  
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

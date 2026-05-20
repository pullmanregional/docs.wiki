## Server

View all workflows on the [Gitlab `prh-warehouse` project page](https://gitlab.com/pullmanregional/prh-warehouse/-/pipelines). You must be logged in view logs.

## Runners

[Self-hosted Gitlab Runners](https://docs.gitlab.com/runner/) are deployed in the local data center. We currently use [daemonized systemd services](https://docs.gitlab.com/runner/install/linux-repository/) that are [configured to the project](https://gitlab.com/pullmanregional/prh-warehouse/-/settings/ci_cd#js-runners-settings).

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

  #after setting up cifs-utils, set up credentials per current recommendations, ensuring correct permissions
  #create mount point
  mkdir /home/prefect/<mount-point-for-share>

  #find the user ID of the prefect user
  cat /etc/passwd 

  #make a backup of the /etc/fstab for rollback if needed
  sudo cp /etc/fstab /etc/fstab.bak 
  sudo vim /etc/fstab
  # update the fstab file with this; update the paths and the user ids. 
  //filegroups.prh.pullmanregional.org/groups/Dashboard /home/prefect/Dashboard cifs credentials=<credentials-file>,iocharset=utf8,uid=<prefect UID>,gid=<prefect GID>,x-systemd.automount,nofail 0 0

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
- Install runner. Go to the [Gitlab's documentation](https://docs.gitlab.com/runner/). 
  ```
  # Install runner package
  curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" -o script.deb.sh
  less script.deb.sh
  sudo bash script.deb.sh
  sudo apt install gitlab-runner

  # Connect runner to project
  sudo gitlab-runner register
  
  ```

- Create runner service. Follow Gitlab's [Configuring runners](https://docs.gitlab.com/ci/runners/configure_runners/) instructions to set up the systemd service.

- Ingest Process Requirements. The Gitlab Runners execute under the user specified when installing the runner. 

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

A [Gitlab Run workflow](https://docs.gitlab.com/user/get_started/get_started_runner/) in this project is a scheduled process, like a cron job.

- Workflow definitions live in the `prh-warehouse` repo
- View all workflows in the project's [Actions page](https://gitlab.com/pullmanregional/prh-warehouse/-/pipelines)
- Create/update workflows by modifying the YAML file [`.gitlab-ci.yml`](https://gitlab.com/pullmanregional/prh-warehouse/-/ci/editor?branch_name=main) which defines the main data ingest pipeline.

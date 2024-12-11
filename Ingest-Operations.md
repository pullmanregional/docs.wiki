## Locations ##

* Code: https://github.com/pullmanregional/prh-warehouse
* Execution: colocated with [Prefect Worker](https://github.com/pullmanregional/docs/wiki/Prefect-Operations#workers)

## Set up ##

* Clone main repository to `/home/prefect`:
  ```
  git clone https://github.com/pullmanregional/prh-warehouse.git prh-warehouse
  ```
* Install dependencies, which are also listed under [Prefect Operations](https://github.com/pullmanregional/docs/wiki/Prefect-Operations#workers).
  ```
  # Run as prefect worker user
  sudo su - prefect

  # Use pipenv to install from prh-warehouse/prefect/Pipfile to system python, not into a virtual env
  cd ~/prh-warehouse/prefect
  git pull
  pipenv install --system -v
  ```
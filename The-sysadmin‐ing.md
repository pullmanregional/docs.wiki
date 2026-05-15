
<img width="775" height="394" alt="ServerVM" src="https://github.com/user-attachments/assets/f622a20f-8f64-4382-9f2d-863cb9826c02" />


# Our VMs and Config details

## Financial Dashboard VM
This is an Ubuntu VM that is hosted in PRH's data center. It does not have a public IP address, so you have to be on the PRH network to access it. Contrary to its name this VM does not host the dashboards. 

Links:
* Gitlab is connected to the Gitlab Runner to execute the pipeline.
* File shares are connected via the service account `svc-smb-finvm`. 
* SCP via SFTP to the Hetzner VM
* SSH for Data Analytics and IT to access
* XRDP for remote desktop access
* Clarity and Caboodle access for pipleline  

Point of contact if something appears to have failed with the VM:
* PRH IT, Rob Bruner/Chris Jensen

## Hetzner VM
This is an Ubuntu VM that is used to host our website. It is a VM hosted by Hetzner. 

Links:
* SSH for Data Analytics Access
* Port 443 for HTTPS access to sites. Port 80 redirected to 443. 
* SFTP for webstatic user. 
* GIT access to `git pull` the deploy user's files for streamlit and node

Point of contact if SSH isn't working or something else has gone wrong:
* Jonathan Lee

A few processes that are needed that are controlled by systemd are nginx, oauth2-proxy, and redis (which oauth2-proxy needs)

# Patching/updates
In order to patch the servers you can run:
`sudo apt update && sudo apt upgrade -y`
If updates and upgrades go as planned the final terminal message should let you know if you need to reboot. 
In order to reboot run:
`sudo reboot`

# Special Things to know
## Hetzner VM Reboot Script
The deploy user has a script that is supposed to restart all dashboards after a reboot. 
The script can be found in:
`/home/deploy/post_reboot_dashboard_start.sh`
Crontab is used to define the reboot:
`sudo su - deploy`
`crontab -e`
You will see the line: `@reboot sleep 15 && bash -l -c 'bash /home/deploy/post_reboot_dashboard_start.sh >> /home/deploy/reboot_dashboard.log 2>&1'`
When the system is rebooted this is triggered. 
It will log the output to `/home/deploy/reboot_dashboard.log`. 

In the event dashboards do not come back after rebooting the Hetzner VM please run these commands:
`sudo su - deploy`
`bash /home/deploy/post_reboot_dashboard_start.sh `
If that does not work troubleshoot but also let someone else on the team know so they can assist and troubleshooting. 

## Hetzner VM Nginx Config 
If you need to look at or edit the Nginx Config it is located at:
`/etc/nginx/sites-available/dashboards-https-proxy`
Edit it with your preferred editor such as vim. 
`vim /etc/nginx/sites-available/dashboards-https-proxy`
This command tests the config file for errors:
`nginx -t`
This command can be used to reload nginx:
`sudo systemctl reload nginx`

Error and access logs for troubleshooting or auditing can be found at:
`/var/log/nginx/`

##Hetzner SSH Webstatic
The **Public ** key for webstatic user can be found at /home/webstatic/.ssh/authorized_keys.
The Private key is base64 encoded as a private variable in Gitlab so the pipeline can SSH to deliver the static HTML files. 

## Random links to more Special things to know OR Devops related items that are tied to the VMs

### Hetzner OAuth
https://github.com/pullmanregional/docs/wiki/OAuth2-Configuration
### Hetzner Streamlit Config
https://github.com/pullmanregional/docs/wiki/Streamlit-Apps-Operations
### Financial Dashboard VM Gitlab Runner Config
https://github.com/pullmanregional/docs/wiki/Gitlab-Runner-Operations-&-VM-Setup



### Financial Dashboard VM Permanent File Mounts:
svc-smb-finvm - putting the service account here as a searchable breadcrumb

Permanent Mounts (``/etc/fstab``)
Manual mounts disappear after a reboot. To make a mount persistent, you must add an entry to the /etc/fstab file. 

This covers the details of the permanent file mounts for the FinanceVM

`` /home/prefect/.smbcredentials``
	Credentials are located in ``/home/prefect/.smbcredentials``
	It is important to ensure the domain is listed in this file we ran into issues attempting to mount without the domain listed. 
	The credentials should be ``chmod 600`` to limit the scope of access to only the prefect user. 

BEFORE EDITING ``sudo cp /etc/fstab /etc/fstab.bak`` make a copy
/etc/fstab

```
	//filegroups.prh.pullmanregional.org/groups/Dashboard /home/prefect/Dashboard cifs credentials=/home/prefect/.smbcredentials,iocharset=utf8,uid=1002,gid=1002,x-systemd.automount,nofail 0 0
	
	//filegroups.prh.pullmanregional.org/groups/EpicReports /home/prefect/EpicReports cifs credentials=/home/prefect/.smbcredentials,iocharset=utf8,uid=1002,gid=1002,x-systemd.automount,nofail 0 0
	
	//filegroups.prh.pullmanregional.org/groups/EpicReports/CLI/Sources /home/prefect/Sources cifs credentials=/home/prefect/.smbcredentials,iocharset=utf8,uid=1002,gid=1002,x-systemd.automount,nofail 0 0
	
	//filegroups.prh.pullmanregional.org/groups/Finance/Report Card /home/prefect/ReportCard cifs credentials=/home/prefect/.smbcredentials,iocharset=utf8,uid=1002,gid=1002,x-systemd.automount,nofail 0 0
	
	//filegroups.prh.pullmanregional.org/groups/finance/CFO/MONTHLY FINANCIAL REPORTING /home/prefect/MonthlyFinancialReporting cifs credentials=/home/prefect/.smbcredentials,iocharset=utf8,uid=1002,gid=1002,,x-systemd.automount,nofail 0 0

```
	
	
NOTES: uid can be found using "cat /etc/passwd" and grabbing the User ID for the prefect user. I only mention this if we ever update the user that is handling the gitlab runner jobs. It is currently 1002. 
Additional resources:
	
https://askubuntu.com/questions/1341844/how-do-i-permanently-mount-a-windows-network-share-in-ubuntu#:~:text=CIFS%20Mount%20Steps:%20Install%20cifs-utils,%20create%20a,uid/gid,%20and%20options%20like%20vers=3.0%20and%20nounix
	
partitioning - How to mount partition permanently? - Ask Ubuntu
	
Test Mounts: Run ``sudo mount -a``. If no output appears, the file is likely correct.
Validate Entries: Use ``sudo findmnt --verify`` to check for invalid UUIDs, filesystem types, or mount points.
Verify UUIDs: Run ``lsblk -f ``or ``blkid`` to ensure the UUIDs in /etc/fstab match the actual partition UUIDs.
Daemon Reload: For systemd-based systems, run ``sudo systemctl daemon-reload`` to update the system manager with the new fstab changes


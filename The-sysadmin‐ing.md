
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

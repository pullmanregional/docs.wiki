
<img width="775" height="311" alt="MetricsSiteFlow" src="https://github.com/user-attachments/assets/b6d70ac0-5205-4d6c-8882-dad2dec5633c" />


# Interrogatives:
## Who?
PRH Employees
## What?
Core Metrics about PRH that anyone in the hospital might need.  
## Where?
They are currently hosted on [https://data.prh.app/metrics/](https://data.prh.app/metrics/).
Code is in the PRH-Warehouse project. 
## When?
The Metrics are updated daily as part of the Pipeline. 
## Why?
PRH needed to produce a single source of truth for some core metrics that are utilized by people at the hospital. In order to provide consistent and timely insights to users we thought it would be best to offer them on a website, refreshed daily, for anyone to access that is a PRH employee. 
## How?
* Epic and other data sources for the raw data.
* PRH-Warehouse project handles the ETL. 
* HUGO is used to generate the static pages.
* Gitlab Runner - triggers the pipeline to run and moves HTML, CSS, and JS files to our web server via SFTP. 
* Hetzner VM runs our web server, so it is accessible offsite, still requiring a PRH login. It uses Ngnix to host and proxy traffic to /metrics as well as other dashboards that are hosted there. 

# Deeper details for Data Analytics Team:
## [PRH-Warehouse](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main)
### {PRH-Warehouse}/ingest/generate_metrics_site.py
This is the script that is utilized to generate the markdown (.md) files and JSON file for HUGO. 
When this script runs it writes the .md files to {PRH-Warehouse}/metrics-site/content. 
It also writes the data to {PRH-Warehouse}/metrics-site/data/metrics.json
### {PRH-Warehouse}/metrics-site/
This directory contains ./layouts/_shortcodes/json-table.html which is the custom code used to define how to display the datatable on the metrics pages. This is not generated it is custom code we wrote written into the directory. 
In order to generate the static pages you can simply `cd {PRH-Warehouse}/metrics-site/` and run `hugo` this should create and insert or update the ./public directory.
  
## Pipeline Flow and Site Hosting
### Gitlab Pipeline
As you have likely seen in other pieces of our documentation. We are currently using Gitlab pipelines with a Gitlab runner to execute our code. 
Within the .gitlab-ci.yml file, that lives in the prh-warehouse project, you will find "generate_hugo_static_html_files:". This section defines the process for generating the pages for hosting on the Hetzner VM. As described above, it runs generate_metrics_site.py to generate all of the .md files. After completing that it swaps to the metrics-site directory and runs the `hugo` command. It then uses a Gitlab variable to create a temporary private key to use for scp over SFTP to the Hetzner VM. It writes all of the files to a user on the Hetzner VM called `webstatic`. This is important to note as it is separate from our `deploy` user for dashboards. After everything is written to the Hetzner VM we then remove the temporary private key from the server.
### Hosting the site
On the Hetzner VM we are using Ngnix to proxy the traffic to our sites. The configuration for this can be found on the Hetzner VM under: `/etc/nginx/sites-available/dashboards-https-proxy`
If you ever need to find the logs for Ngnix you can find those on the VM here:
`/var/log/nginx/`
Also, if you ever make a configuration change to the config run the following before and after a change to ensure the message is the same:
`nginx -t`
If the messages do not match then DO NOT reload Ngnix. Resolve errors first in the config before reloading. 
In order to reload Ngnix run:
`sudo systemctl reload nginx`

Specifically, the configs we added were the following:
`location /metrics {
    root /home/webstatic/public;
    index index.html;
    try_files $uri $uri/ = 404;
    include /etc/nginx/oauth2-proxy-auth.conf;
  }`

This takes our root url, https://data.prh.app/, and looks for any https://data.prh.app/metrics requests. It redirects those to the /home/webstatic/public directory and looks for index.html to return to the user. If that fails it will send a 404 to the user. Arguably the most important part is `include /etc/nginx/oauth2-proxy-auth.conf;` as this forces the Oauth2 login making the site only available to PRH Employees. 

We also made one other change that keeps the favicon.ico/favicon.png consistent across all of our sites on that host. It gives us one file to manage `/home/webstatic/public/favicon.png` in order to update all favicon.ico/favicon.png. If you also are not a Ngnix regex master, `~ /.*favicon\.(ico|png)$`, looks for any url request and finds favicon.ico or favicon.png where it is the end of the url string ($). So if someone entered `https://data.prh.app/favicon.png/metrics` it would not be redirected as it is not the last piece of the url. However, `https://data.prh.app/josh/thinks/this/is/pretty/cool/favicon.png` will resolve to the favicon, try it out! 

`location ~ /.*favicon\.(ico|png)$ {
    alias /home/webstatic/public/favicon.png;
    expires 1d;
    access_log off;
  }`
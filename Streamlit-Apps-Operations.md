## HTTPS proxy

Streamlit apps are deployed on a VPS behind a HTTPS proxy. See [this article](https://medium.com/@jerome.devops/finally-streamlit-on-https-for-beginners-4543d7793005).

1. Install certbot and reserve a Let's Encrypt certificate. Adapted from [Digital Ocean's tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-certbot-standalone-mode-to-retrieve-let-s-encrypt-ssl-certificates-on-ubuntu-20-04).

   1. Add a DNS A record to map subdomain -> VPS IP
   1. Install `certbot` via `snap`, as recommended by [official certbot docs](https://certbot.eff.org/instructions?ws=other&os=ubuntufocal)

      ```
      # Remove any apt installation and install via snap
      sudo apt remove certbot
      sudo snap install core; sudo snap refresh core
      sudo snap install --classic certbot

      # snap does not install to path, so manually link
      sudo ln -s /snap/bin/certbot /usr/bin/certbot

      # Stop web server (certbot standalone needs port 80), and get certificate
      systemctl stop nginx
      certbot certonly --standalone
        # Enter subdomain to use
        # Read the output, which has the path to the cert, and should say "Certbot has set up a scheduled task to automatically renew..."

      # Verify renewal job was set up by certbot. In Ubuntu with systemd running, cronjob.timer takes precedence, so the
      # systemctl command is what you're looking for. It should include a line snap.certbot.renew.service
      cat /etc/cron.d/certbot
      systemctl list-timers
      certbot renew --dry-run

      # Restart web server
      systemctl start nginx
      ```

1. Install nginx, and make a config for an HTTPS reverse proxy for the subdomain:

   ```
   sudo apt update
   sudo apt install nginx
   sudo vim /etc/nginx/streamlit-proxy-headers.conf             # see contents below
   sudo vim /etc/nginx/sites-available/streamlit-https-proxy    # see contents below
   sudo vim /etc/nginx/sites-available/dashboards-https-proxy  
   sudo chmod 644 /etc/nginx/sites-available/streamlit-https-proxy

   # Verify the nginx config, and enable the reverse proxy
   nginx -t
   sudo ln -s /etc/nginx/sites-available/dashboards-https-proxy /etc/nginx/sites-enabled
   systemctl restart nginx
   ```

   Contents of `streamlit-proxy-headers.conf` used by `streamlit-https-proxy` below:

   ```
   proxy_set_header        Host $host;
   proxy_set_header        X-Real-IP $remote_addr;
   proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
   proxy_set_header        X-Forwarded-Proto $scheme;
   proxy_http_version 1.1;
   proxy_set_header Upgrade $http_upgrade;
   proxy_set_header Connection "upgrade";
   proxy_read_timeout 86400;
   ```

   Contents of `streamlit-https-proxy`. Replace `<url>` appropriately, and adjust port to match streamlit app:

   ```
   server {
     listen 80;
     server_name <url>;

     location /.well-known/acme-challenge/ {
       root /var/www/certbot;
     }

     location / {
       return 301 https://$host$request_uri;
     }
   }
   server {
     listen 443 ssl;
     server_name <url>;

     ssl_certificate /etc/letsencrypt/live/<url>/fullchain.pem;
     ssl_certificate_key /etc/letsencrypt/live/<url>/privkey.pem;

     include /etc/letsencrypt/options-ssl-nginx.conf;
     ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

     # Streamlit apps, map from a path, like /, to local port. Add additional copies of these
     # 8 lines to add more apps.
     location / {
       proxy_pass http://0.0.0.0:8502;
       include /etc/nginx/streamlit-proxy-headers.conf;
     }
     location /_stcore/stream {
       proxy_pass http://0.0.0.0:8502/_stcore/stream;
       include /etc/nginx/streamlit-proxy-headers.conf;
     }
   }
   ```

1. Test HTTPS redirect and check logs
   ```
   curl -I http://<url>
   curl -Iv https://<url>
   tail -f /var/log/nginx/error.log
   ```

## Setup and Configure Streamlit App

1. On your local machine in the prw projects. You will find prw_common. With in prw_common there is an encrypt.py file. 
   ```
   cd C:\devtools\prh-warehouse\prw_common
   uv run --with cryptography --script encrypt.py
   ```
Copy the output of that file to 1Password or another approved password management solution. This will be the KEY for the datamart.
1. Navigate to Gitlab in the browser to [pullmanregional/prh-warehouse > Settings > CI/CD > Variables](https://gitlab.com/pullmanregional/prh-warehouse/-/settings/ci_cd#js-cicd-variables-settings)
1. Add a new key PRH_WarehouseNameHere_DATA_KEY
   1. Fill in the fields
   1. Change setting to masked and hidden
   1. Save
1. Test the datamart connection to S3. This should simply work as connections will share the S3url and S3auth. Within the .gitlab-ci.yml file you will see the datamart section. You'll notice most of them follow a similar pattern. Copy one of those and update the name, the pushd path, and the variables that are specific to the datamart such as "PRH_BIRTHPLACE" should be "PRH_YourDatamartName"
   ```
   datamart_birthplace:
     <<: *datamart_template
	  script: |
	    pushd datamart/birthplace
	    set -a; source .env.${PRW_ENV:-prod}
    uv run python ingest_datamart.py --prw "${PRW_CONN_RO}" --out "${PRH_BIRTHPLACE_ENCRYPTED_DB_FILE}" --key "${PRH_BIRTHPLACE_DATA_KEY}" --s3url "${S3_DATASET_URL}" --s3auth "${S3_DATASET_AUTH}"
   ```
1. Navigate to [build > pipeline schedules](https://gitlab.com/pullmanregional/prh-warehouse/-/pipeline_schedules) and run the warehouse pipeline OR go to [pipelines > new pipeline > Set DATAMARTS to true > and new pipeline](https://gitlab.com/pullmanregional/prh-warehouse/-/pipelines). 
   1. If unsuccessful, troubleshoot and fix the pipeline
1. Assuming this was successful, the next step is to wireup the keys and code on the Hetzner VM.
1. Streamlit apps are in the private monorepo [pullmanregional/dashboards](https://gitlab.com/pullmanregional/prh-warehouse/-/tree/main)
1. Create a Gitlab PAT for a user with access to the organization
   1. Go to [User Settings > Access > Personal access tokens > Fine-grained tokens > Generate new token](https://gitlab.com/-/user_settings/personal_access_tokens?state=active&sort=expires_asc)
   1. Set Resource owner to pullmanregional
   1. Add read-only permissions for: Content and Metadata
1. Checkout with deploy user
   ```
   git clone https://<user>:<token>@gitlab.com:pullmanregional/prh-dashboards.git prh-dashboards
   ```
1. Add prod config and secrets
   ```
   cd prh-dashboards/streamlit/<app>
   touch streamlit.pid
   touch nohup.out
   chmod 664 nohup.out streamlit.pid 2>/dev/null || true
   mkdir .streamlit
   cp config.prod.toml .streamlit/config.toml
   touch .streamlit/secrets.toml && chmod 600 .streamlit/secrets.toml
   vim .streamlit/secrets.toml
   # Add keys for app
   ```
1. Install virtual environment
   ```
   uv sync
   ```
  

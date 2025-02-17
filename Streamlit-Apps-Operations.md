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
   sudo vim /etc/nginx/streamlit-locations.conf                 # see contents below
   sudo vim /etc/nginx/sites-available/streamlit-https-proxy    # see contents below
   sudo chmod 644 /etc/nginx/sites-available/streamlit-https-proxy

   # Verify the nginx config, and enable the reverse proxy
   nginx -t
   sudo ln -s /etc/nginx/sites-available/streamlit-https-proxy /etc/nginx/sites-enabled
   systemctl restart nginx 
   ```
   
   Contents of `streamlit-locations.conf` template used by `streamlit-https-proxy` below. Use regex matching to allow for using variables in location blocks:
   ```
   location ~ ^${streamlit_path}(/|$).* {
       proxy_pass http://0.0.0.0:$streamlit_port;
       proxy_set_header        Host $host;
       proxy_set_header        X-Real-IP $remote_addr;
       proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header        X-Forwarded-Proto $scheme;
       proxy_http_version 1.1;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
   }
   
   location ~ ^${streamlit_path}_stcore/stream {
       proxy_pass http://0.0.0.0:$streamlit_port/_stcore/stream;
       proxy_http_version 1.1;
       proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       proxy_set_header Host $host;
       proxy_set_header Upgrade $http_upgrade;
       proxy_set_header Connection "upgrade";
       proxy_read_timeout 86400;
   }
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
     # three lines to add more apps. Note, streamlit_path must include a trailing '/'.
     set $streamlit_path "/";
     set $streamlit_port 8502;
     include /etc/nginx/streamlit-locations.conf;
   }   
   ```
1. Test HTTPS redirect and check logs
   ```
   curl -I http://<url>
   curl -Iv https://<url>
   tail -f /var/log/nginx/error.log
   ```

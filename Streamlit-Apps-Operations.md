## HTTPS proxy

Streamlit apps are deployed on a VPS behind a https proxy. See [this article](https://medium.com/@jerome.devops/finally-streamlit-on-https-for-beginners-4543d7793005).

1. Install nginx, and make a config for the subdomain:
   ```
   sudo apt update
   sudo apt install nginx
   sudo vim /etc/nginx/sites-available/streamlit-https-proxy
   sudo chmod 644 /etc/nginx/sites-available/streamlit-https-proxy
   ```
1. Install certbot to take care of Let's Encrypt certificates. See [this article](https://www.digitalocean.com/community/tutorials/how-to-use-certbot-standalone-mode-to-retrieve-let-s-encrypt-ssl-certificates-on-ubuntu-20-04).

   1. Create a DNS A record to map subdomain to IP
   1. Install certbot via snap, as recommended by [official certbot docs](https://certbot.eff.org/instructions?ws=other&os=ubuntufocal)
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

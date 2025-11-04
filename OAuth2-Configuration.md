## Overview

User authentication via Microsoft Entra ID is centralized for all web applications authenticate users using [`oauth2-proxy`](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/).

Applications are reverse-proxied by nginx, which defers to `oauth2-proxy` via the [auth_request directive](https://oauth2-proxy.github.io/oauth2-proxy/configuration/integration/#configuring-for-use-with-the-nginx-auth_request-directive).

## Preparation

Prior to deploying oauth2-proxy, ensure these are set up:

1. Microsoft Entra ID tenant
1. Nginx reverse proxy with https configured (see [[Streamlit Apps Operations]])
1. SSL certificates for the target domain

## Microsoft Entra ID App Registration

1. Register application in Microsoft Entra ID
   1. Azure Portal > Microsoft Entra ID > Manage > App registrations > New registration
   1. Account types: Accounts in this organizational directory only
   1. Redirect URI: Web platform, `https://<your-domain>/oauth2callback`
   1. Save the Application (client) ID and Directory (tenant) ID from the Overview page
1. Create a client secret
   1. App > Manage > Certificates & secrets > New client secret
   1. Save the secret
1. Configure token to emit groups
   1. App > Manage > Token configuration > Add groups claim
   1. Select All groups > Save

## Set up oauth2-proxy

1. Create a user and group for a dedicated user to run oauth2-proxy:

   ```
   # Create a user with no login shell.
   #   -r = system user with limited access
   #   -m = home dir (not default with system user)
   #   -s = set shell to nologin to output a message on interactive login attempt
   sudo useradd -r -m -s /usr/sbin/nologin oauth2proxy
   ```

1. Install oauth2-proxy:

   ```
   cd /home/oauth2proxy

   # Download latest release from https://github.com/oauth2-proxy/oauth2-proxy/releases
   wget https://github.com/oauth2-proxy/oauth2-proxy/releases/download/....linux-amd64.tar.gz
   tar -xzf oauth2-proxy-*-linux-amd64.tar.gz
   chmod +x oauth2-proxy
   ```

1. oauth2-proxy configuration

   See [`prh-dashboards/deploy/oauth2-proxy.cfg`](https://github.com/pullmanregional/dashboards/blob/main/deploy/oauth2-proxy.cfg) template:

   ```
   vim /home/oauth2proxy/oauth2-proxy.cfg
   chmod 600 /home/oauth2proxy/oauth2-proxy.cfg
   ```

1. Custom login page templates:

   ```
   mkdir /home/oauth2proxy/oauth2-proxy-templates
   # Copy prh-dashboards/deploy/oauth2-proxy-templates/*
   ```

## Nginx Integration

Production nginx configuration consists of three files:

1. `/etc/nginx/oauth2-proxy-endpoints.conf` defines the OAuth2-proxy endpoints under `/oauth2/` and redirects `/oauth2callback` to oauth2-proxy. It also increases header sizes to pass through cookies:

   See [`prh-dashboards/deploy/etc/nginx/`](https://github.com/pullmanregional/dashboards/tree/main/deploy/etc/nginx/oauth2-proxy-endpoints.conf):

   ```
   sudo cp oauth2-proxy-endpoints.conf /etc/nginx/
   sudo chmod 644 /etc/nginx/oauth2-proxy-endpoints.conf
   ```

1. `/etc/nginx/oauth2-proxy-auth.conf` to include in routing blocks in the main nginx configuration. Configures nginx auth_request to use oauth2-proxy and pass through oauth info as headers:

   See [`prh-dashboards/deploy/etc/nginx/`](https://github.com/pullmanregional/dashboards/tree/main/deploy/etc/nginx/oauth2-proxy-auth.conf)

   ```
   sudo cp /etc/nginx/oauth2-proxy-auth.conf
   sudo chmod 644 /etc/nginx/oauth2-proxy-auth.conf
   ```

1. Site configuration: `/etc/nginx/sites-available/dashboards-https-proxy`

   See [`prh-dashboards/deploy/etc/nginx/sites-available`](https://github.com/pullmanregional/dashboards/tree/main/deploy/etc/nginx/sites-available)

   ```
   sudo cp dashboards-https-proxy /etc/nginx/sites-available/
   sudo ln -s /etc/nginx/sites-available/dashboards-https-proxy /etc/nginx/sites-enabled/
   ```

1. Verify nginx configuration and reload:

   ```
   sudo nginx -t
   sudo systemctl reload nginx
   ```

## Set up oauth2-proxy systemd service

1. Systemd service file. See [`prh-dashboards/deploy/etc/systemd/system`](https://github.com/pullmanregional/dashboards/tree/main/deploy/etc/systemd/system):

   ```
   sudo cp oauth2-proxy.service /etc/systemd/system/
   sudo chmod 644 /etc/systemd/system/oauth2-proxy.service
   ```

1. Start and enable the service:

   ```
   sudo systemctl daemon-reload
   sudo systemctl enable oauth2-proxy
   sudo systemctl start oauth2-proxy
   sudo systemctl status oauth2-proxy
   ```

## Verification

1. Check oauth2-proxy logs:

   ```
   sudo journalctl -u oauth2-proxy -f
   ```

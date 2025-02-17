# HTTPS proxy

Streamlit apps are deployed on a VPS behind a https proxy. See [this article](https://medium.com/@jerome.devops/finally-streamlit-on-https-for-beginners-4543d7793005).

1. Install nginx, and make a config for the subdomain:
```
sudo apt update
sudo apt install nginx
sudo vim /etc/nginx/sites-available/streamlit-https-proxy
sudo chmod 644 /etc/nginx/sites-available/streamlit-https-proxy
```

2. Install certbot to take care of Let's Encrypt certificates
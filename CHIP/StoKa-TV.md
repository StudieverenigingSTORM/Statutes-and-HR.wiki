# StoKa-TV
A TV application for displaying images and ads in the StoKa.  
The code is available in [this repository](https://github.com/StudieverenigingSTORM/StoKa-TV).

## Instructions
* Create a deployment with `podman-compose -f deployment-compose.yaml up --build -d`.  
(Before logging out you might need to run `loginctl enable-linger $UID` to avoid the container being stopped.)
* Remove a deployment with `podman-compose -f deployment-compose.yaml down`.
* To check if the app is ready, you can check if the ports 3100 and 3101 are open using `sudo netstat -tulpna | grep LISTEN`.
* If you change the nginx config, you should run `sudo nginx -s reload`.

## Files for deployment
The following modified files were used to cerate for the deployment.

### Nginx config:
(This file should be placed in `/etc/nginx/sites-enabled/stoka-tv.conf`.)
```conf
server {
  server_name stoka-tv.storm.vu;
  listen 80;
  listen [::]:80;
  location /.well-known {
    root /usr/share/nginx/html/;
  }
  location / {
    return 301 https://$host$request_uri;
  }
}

server {
  server_name stoka-tv.storm.vu;
  listen [::]:443 ssl http2; # managed by Certbot
  listen 443 ssl http2;
  location /.well-known {
    root /usr/share/nginx/html/;
  }

  location / {
    proxy_pass http://localhost:3101;
  }

  location /api {
    proxy_pass http://localhost:3100;
  }

  ssl_certificate <REDACTED>;
  ssl_certificate_key <REDACTED>;
}
```

### Modified Docker Compose file:
```yaml
# Deployment compose file:
version: '3.8'

services:
  backend:
    hostname: backend
    restart: always
    volumes:
      - type: volume
        source: ${MEDIA_VOL}
        target: /srv/media
        read_only: true
    build:
      context: ./backend
    environment:
      - NODE_ENV=$NODE_ENV
      - DEBUG=$BACKEND_DEBUG
    command: [ npm, run, $BACKEND_START_SCRIPT ]
    ports:
      - 3100:8080

  frontend:
    depends_on:
      - backend
    hostname: frontend
    restart: always
    build:
      context: ./frontend
    ports:
      - 3101:80
```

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
      - "/home/<REDACTED>/stoka-tv-media:/srv/media:Z"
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

### Syncing from Google Drive
1. Get root_folder_id from a Google Drive URL (https://drive.google.com/drive/u/0/folders/<root_folder_id>)
2. Follow the [rclone documentation](https://rclone.org/drive/#service-account-support) to create a service account file in the [Google Cloud console](https://console.cloud.google.com/iam-admin) and download the private key as a JSON file.
3. Set up a new entry in the rclone configuration file
```
[google-drive-stoka-tv]
type = drive
scope = drive
root_folder_id = <root_folder_id>
service_account_file = <path/to/service_account_file.json>
```
4. Add a new CRON job that runs every five minutes by running `crontab -e` and adding the following line using the email address of the corresponding Google Drive accounts:
```
# */5 * * * * rclone sync google-drive-stoka-tv: ~/stoka-tv-media --drive-impersonate <REDACTED>
```

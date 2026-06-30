# Reverse Proxy Settings (nginx)

This page provides a sample nginx configuration for running DRES behind a reverse proxy with HTTPS.

The configuration assumes:
- DRES is running on `localhost:8080`
- SSL certificates are managed by Certbot (Let's Encrypt)

## Important: WebSocket Proxying

The `/api/ws/run` location block is required for the real-time viewer updates to work. Without it, WebSocket connections will fail and the run viewer, judgement view, and submissions list will not update live.

## Sample Configuration

```nginx
server {
  server_name HOST;

  listen 443 ssl http2; # managed by Certbot
  ssl_certificate SOME/PATH/  # managed by Certbot
  ssl_certificate_key SOME/PATH/ # managed by Certbot
  include SOME/PATH/ # managed by Certbot
  ssl_dhparam SOME/PATH/ # managed by Certbot

  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-Proto https;
  proxy_set_header X-Forwarded-For $remote_addr;
  proxy_set_header X-Forwarded-Host $remote_addr;

  proxy_redirect off;
  proxy_connect_timeout 1h;
  proxy_send_timeout 1h;
  proxy_read_timeout 1h;
  send_timeout 1h;

  # Required for WebSocket-based live updates in the viewer
  location /api/ws/run {
    proxy_pass http://localhost:8080;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "Upgrade";
    proxy_http_version 1.1;
    proxy_ssl_session_reuse off;
  }

  location / {
    proxy_pass http://localhost:8080;

    proxy_cookie_path / "/; HttpOnly; secure; SameSite=None";
  }
}
```

See [Advanced Setup Options](./Advanced-Setup-Options) for instructions on generating SSL certificates with Let's Encrypt.

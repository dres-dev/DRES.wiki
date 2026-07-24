# Reverse Proxy Settings (nginx)

This page provides a sample nginx configuration for running DRES behind a reverse proxy with HTTPS.

The configuration assumes:
- DRES is running on `localhost:8080`
- SSL certificates are managed by Certbot (Let's Encrypt)

## Important: WebSocket Proxying

**Not yet active:** the `/api/ws/run` endpoint below is part of ongoing work (`pr/reintroduce-websockets-2`) and is not registered on the current release — the block is safe to include ahead of time but has no effect yet. Until that lands, live viewer updates work over plain HTTP polling through the `location /` block, and this section can be omitted. Once merged, this block will be required for the real-time viewer updates to work: without it, WebSocket connections would fail and the run viewer, judgement view, and submissions list would not update live.

## Sample Configuration

Replace the `SOME/PATH` placeholders below with the actual paths Certbot prints after issuing the certificate (typically under `/etc/letsencrypt/live/<domain>/`).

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

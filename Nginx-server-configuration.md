```
upstream dot_api_puma_cable {
  server localhost:7001;
}

server {
  listen 80;
  root /var/www/dot_api/public;
  server_name [SERVER_NAME];

  access_log /var/log/nginx/dot_api.access.log;
  error_log /var/log/nginx/dot_api.error.log info;

  location / {
    proxy_pass http://dot_api_puma_web;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }

  location /cable {
    proxy_redirect     off;
    proxy_set_header   Host $host;
    proxy_set_header   X-Forwarded-Host $host;
    proxy_set_header   X-Forwarded-Server $host;
    proxy_set_header   X-Real-IP        $remote_addr;
    proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
    proxy_http_version 1.1;
    proxy_set_header   Upgrade $http_upgrade;
    proxy_set_header   Connection "Upgrade";
    proxy_set_header   X-Forwarded-Proto https;
    proxy_pass         http://dot_api_puma_cable;
    gzip off;
  }
}
```
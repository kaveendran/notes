# P05 — Secrets & Configs

## Goal
Create and use Docker secrets and configs in a real service deployment.

---

## Lab Steps

### 1. Create secrets
```bash
# Database password
echo "SuperSecret123!" | docker secret create db_password -

# API key
printf "sk-api-key-abc123" | docker secret create api_key -

# SSL cert (from file)
echo "-----BEGIN CERTIFICATE-----
FAKE_CERT_FOR_LAB
-----END CERTIFICATE-----" > /tmp/ssl.crt
docker secret create ssl_cert /tmp/ssl.crt
rm /tmp/ssl.crt

# List secrets
docker secret ls
```

### 2. Create a config
```bash
# Nginx config
cat > /tmp/nginx.conf << 'EOF'
events {}
http {
  server {
    listen 80;
    location / {
      proxy_pass http://api:3000;
    }
    location /health {
      return 200 "healthy\n";
      add_header Content-Type text/plain;
    }
  }
}
EOF

docker config create nginx_conf /tmp/nginx.conf
docker config ls
```

### 3. Deploy Postgres using secret
```bash
docker service create \
  --name postgres \
  --secret db_password \
  --env POSTGRES_USER=myuser \
  --env POSTGRES_DB=mydb \
  --env POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  --network app-net \
  postgres:15-alpine

# Wait for it to start
docker service ps postgres
```

### 4. Verify secret inside container
```bash
# Create the network first if needed
docker network create --driver overlay app-net

# Exec into postgres container
docker exec -it $(docker ps -q -f name=postgres) bash

# Check the secret file
cat /run/secrets/db_password
# → SuperSecret123!

# Check it's not in env vars
env | grep PASSWORD
# → POSTGRES_PASSWORD_FILE=/run/secrets/db_password  (path only, not value)

exit
```

### 5. Deploy nginx with config
```bash
docker service create \
  --name nginx \
  --config source=nginx_conf,target=/etc/nginx/nginx.conf \
  --publish 80:80 \
  --network app-net \
  nginx:alpine

# Verify config is loaded
docker exec -it $(docker ps -q -f name=nginx) cat /etc/nginx/nginx.conf
```

### 6. Rotate a secret (zero downtime)
```bash
# Create new version
echo "NewSuperSecret456!" | docker secret create db_password_v2 -

# Update service
docker service update \
  --secret-rm db_password \
  --secret-add source=db_password_v2,target=db_password \
  postgres

# Old secret is still accessible until removed
docker secret rm db_password

# Verify in container
docker exec -it $(docker ps -q -f name=postgres) cat /run/secrets/db_password
# → NewSuperSecret456!
```

### 7. Update a config
```bash
# Configs are immutable — create new version
cat > /tmp/nginx_v2.conf << 'EOF'
events {}
http {
  server {
    listen 80;
    server_tokens off;
    location / {
      proxy_pass http://api:3000;
      proxy_set_header X-Real-IP $remote_addr;
    }
  }
}
EOF

docker config create nginx_conf_v2 /tmp/nginx_v2.conf

docker service update \
  --config-rm nginx_conf \
  --config-add source=nginx_conf_v2,target=/etc/nginx/nginx.conf \
  nginx

docker config rm nginx_conf
```

### 8. Clean up
```bash
docker service rm postgres nginx
docker secret rm db_password_v2 api_key ssl_cert
docker config rm nginx_conf_v2
docker network rm app-net
```

---

## Checkpoint Questions
- [ ] Why is `/run/secrets/` safer than environment variables?
- [ ] Can you read a secret's value with `docker secret inspect`?
- [ ] Why can't you update a config or secret in-place?
- [ ] What `mode` would you use for a read-only secret file?

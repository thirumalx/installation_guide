# Install OpenProject Using Docker Compose (Separate PostgreSQL)

Production deployment guide for **OpenProject** on Ubuntu  using **Docker Compose** with its own isolated **PostgreSQL** container, stored on `/data`, and exposed through the existing **Nginx** reverse proxy on port **`8080`** (`/openproject/`).

---

## 1. Architecture Overview

* **Isolation:** OpenProject runs its own `openproject-postgres` (`postgres:18-alpine`) and `openproject` (`openproject/openproject:latest`) containers under a dedicated **`openproject`** Linux service user in `/data/openproject/`, completely independent from Dependency-Track.
* **Storage:** All Docker images and named volumes (`openproject-pgdata`, `openproject-assets`) reside under `/data/docker` on the 100 GB `/data` partition.
* **Single Open Port (`8080`):** Connects to the shared external **`proxy-net`** Docker network so the standalone `/data/nginx/` (`shared-nginx`) reverse proxy routes `/openproject/` to `openproject:80` with no extra firewall ports needed.

---

## 2. Create Dedicated Service User & Project Directory

```bash
# 1. Create dedicated 'openproject' service user with home on /data and docker access
sudo useradd -r -m -d /data/openproject -s /bin/bash -G docker openproject

# 2. Ensure ownership & permissions (750 so other users cannot read .env secrets)
sudo chown -R openproject:openproject /data/openproject
sudo chmod 750 /data/openproject

# 3. Switch to the openproject user
sudo -iu openproject
cd /data/openproject
```

Create `/data/openproject/.env`:

```bash
cat <<EOF > .env
POSTGRES_DB=openproject
POSTGRES_USER=openproject
# Use alphanumeric/URL-safe characters only (avoid :, @, <, >, &, #, $, %) because DATABASE_URL is parsed by bash/URI
POSTGRES_PASSWORD=$(openssl rand -hex 20)
OPENPROJECT_SECRET_KEY_BASE=$(openssl rand -hex 64)
SERVER_HOST=10.10.150.21
EOF
```

---

## 3. Create `docker-compose.yml`

```bash
cat <<'EOF' > /data/openproject/docker-compose.yml
volumes:
  openproject-pgdata:
  openproject-assets:

networks:
  default:
  proxy-net:
    external: true

services:
  openproject-postgres:
    image: postgres:18-alpine
    container_name: openproject-postgres
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - openproject-pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - default
      - proxy-net
    restart: unless-stopped

  openproject:
    image: openproject/openproject:18
    container_name: openproject
    depends_on:
      openproject-postgres:
        condition: service_healthy
    environment:
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@openproject-postgres:5432/${POSTGRES_DB}
      SECRET_KEY_BASE: ${OPENPROJECT_SECRET_KEY_BASE}
      OPENPROJECT_HOST__NAME: ${SERVER_HOST}:8080
      OPENPROJECT_HTTPS: "false"
      OPENPROJECT_RAILS__RELATIVE__URL__ROOT: /openproject
    volumes:
      - openproject-assets:/var/openproject/assets
    networks:
      - default
      - proxy-net
    restart: unless-stopped
EOF
```

---

## 4. Add `/openproject/` Route to Standalone Nginx (`/data/nginx/nginx.conf`)

Edit `/data/nginx/nginx.conf` and add this `location` block inside `server { ... }` (above `location /`):

```nginx
    location = /openproject {
        return 301 http://$http_host/openproject/;
    }

    location /openproject/ {
        proxy_pass http://openproject:80;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 300s;
    }

    location /hocuspocus {
        proxy_pass http://openproject:80;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 300s;
    }
```

---

## 5. Start OpenProject & Reload Nginx

```bash
# 1. Start OpenProject + its PostgreSQL container
cd /data/openproject
docker compose up -d

# 2. Watch first-boot DB migrations & seeding (takes ~2-4 minutes)
docker compose logs -f openproject

# 3. Validate & reload standalone Nginx
docker exec shared-nginx nginx -t
docker exec shared-nginx nginx -s reload
```

---

## 6. First Login & Optional pgAdmin Connection

### OpenProject Web UI
1. Open `http://10.10.150.21:8080/openproject/` in your browser.
2. Sign in with the default credentials:
   * **Username:** `admin`
   * **Password:** `admin`
3. Change the admin password immediately when prompted.

### Optional: Manage via Existing pgAdmin
In `http://10.10.150.21:8080/pgadmin/`, register a second server:
* **Host name/address:** `openproject-postgres`
* **Port:** `5432`
* **Maintenance database:** `openproject`
* **Username:** `openproject`
* **Password:** `<POSTGRES_PASSWORD from /data/openproject/.env>`

---

## 7. Useful Operations

```bash
# Check status
cd /data/openproject && docker compose ps

# View logs
docker compose logs -f openproject

# Upgrade OpenProject
docker compose pull
docker compose up -d

# Database backup
docker exec openproject-postgres pg_dump -U openproject openproject > openproject_$(date +%F).sql
```

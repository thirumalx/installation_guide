# GitLab CE Setup (Ubuntu + Docker Compose + Shared Nginx)

Production deployment guide for **GitLab Community Edition (`gitlab/gitlab-ce:latest`)**, stored on `/data/gitlab/`, and exposed under `/gitlab/` through the shared **`shared-nginx`** reverse proxy on port **`8080`**.

---

## 1. Resource Sizing Note

> [!IMPORTANT]
> GitLab CE (Omnibus) uses **4–6 GB RAM** by default. Since (16 GB RAM) is already running Dependency-Track (~4–5 GB) and OpenProject (~2–3 GB), this configuration includes **low-memory tuning** (`puma` workers = 2, `sidekiq` concurrency = 5, Prometheus disabled) to keep total RAM comfortable.

---

## 2. Create Dedicated Service User & Directories

```bash
# 1. Create dedicated 'gitlab' user with home on /data and docker access
sudo useradd -r -m -d /data/gitlab -s /bin/bash -G docker gitlab

# 2. Create persistent subdirectories and set permissions
sudo mkdir -p /data/gitlab/{config,logs,data}
sudo chown -R gitlab:gitlab /data/gitlab
sudo chmod 750 /data/gitlab

# 3. Switch to gitlab user
sudo -iu gitlab
cd /data/gitlab
```

---

## 3. Create `/data/gitlab/docker-compose.yml`

```bash
cat <<'EOF' > /data/gitlab/docker-compose.yml
networks:
  proxy-net:
    external: true

services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    hostname: gitlab.local
    shm_size: '256m'
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        # Subpath URL behind shared-nginx on port 8080
        external_url 'http://10.10.150.21:8080/gitlab'

        # Internal Omnibus Nginx listens on HTTP :80 (shared-nginx handles :8080)
        nginx['listen_port'] = 80
        nginx['listen_https'] = false

        # Git SSH port (avoids conflict with host SSH)
        gitlab_rails['gitlab_shell_ssh_port'] = 2222

        # Low-memory tuning (recommended alongside Dependency-Track + OpenProject)
        puma['worker_processes'] = 2
        sidekiq['concurrency'] = 5
        postgresql['shared_buffers'] = "256MB"
        prometheus_monitoring['enable'] = false
    ports:
      - "2222:22"   # Git over SSH
    volumes:
      - /data/gitlab/config:/etc/gitlab
      - /data/gitlab/logs:/var/log/gitlab
      - /data/gitlab/data:/var/opt/gitlab
    networks:
      - proxy-net
    restart: unless-stopped
EOF
```

---

## 4. Add `/gitlab/` Route to Shared Nginx (`/data/nginx/nginx.conf`)

Switch to `webproxy` (`sudo -iu webproxy`) and add these blocks inside `server { ... }` in `/data/nginx/nginx.conf` (above `location /`):

```nginx
    location = /gitlab {
        return 301 http://$http_host/gitlab/;
    }

    location /gitlab/ {
        proxy_pass http://gitlab:80;
        proxy_http_version 1.1;
        client_max_body_size 0;
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 300s;
    }
```

Restart `shared-nginx` so the updated bind-mounted config is loaded:

```bash
cd /data/nginx
docker compose restart nginx
```

---

## 5. Firewall Rule (Optional: For Git SSH)

* **HTTP UI & Git HTTP (`8080`):** Already open.
* **Git SSH (`2222`):** Open only if developers will clone via `ssh://`:
  ```bash
  sudo ufw allow 2222/tcp
  ```

---

## 6. Start GitLab & Retrieve Initial Root Password

```bash
cd /data/gitlab
docker compose up -d

# Watch startup (first boot takes ~3-5 minutes for reconfigure & DB setup)
docker compose logs -f gitlab
```

Wait until `docker compose ps` shows `(healthy)`, then get the auto-generated `root` password:

```bash
docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

---

## 7. First Login & Verification

1. Open `http://10.10.150.21:8080/gitlab/` in your browser.
2. Sign in with:
   * **Username:** `root`
   * **Password:** *(from `/etc/gitlab/initial_root_password`)*
3. Change the `root` password immediately (**User Settings → Password**).

### Test Git Clone
* **HTTP:** `git clone http://10.10.150.21:8080/gitlab/<group>/<repo>.git`
* **SSH:** `git clone ssh://git@10.10.150.21:2222/<group>/<repo>.git`

---

## 8. Useful Operations

```bash
# Check status
cd /data/gitlab && docker compose ps

# Check memory usage across all containers
docker stats --no-stream

# Upgrade GitLab
docker compose pull
docker compose up -d

# Create full GitLab backup
docker exec -t gitlab gitlab-backup create
```

## Default User and Password

UserName: root

```bash
# Option 1: Read directly from the host volume
cat /data/gitlab/config/initial_root_password | grep Password:

# Option 2: Read from inside the container
docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```
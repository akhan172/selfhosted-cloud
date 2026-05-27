# Self-Hosted Cloud Storage with Nextcloud + Cloudflare Tunnel

Your own private cloud — running on your PC, accessible from anywhere in the world, secured with HTTPS. No monthly fees, no third-party storing your files, no port forwarding required.

**Stack:** Nextcloud · MariaDB · Cloudflare Tunnel · Docker Compose  
**Works on:** Linux, Windows (WSL2)  
**Bypasses:** Jio/BSNL CGNAT — no public IP needed

---

## How it works

```
Your phone (anywhere)
      │  HTTPS
      ▼
Cloudflare Edge  ◄──── your domain (e.g. khankloud.in)
      │  Tunnel (outbound, no open ports)
      ▼
cloudflared container
      │  http://app:80 (Docker internal network)
      ▼
Nextcloud container  ◄──► MariaDB container
      │
      ▼
Your disk partition (100 GB)
```

The key insight: instead of opening ports on your router (which doesn't work with CGNAT), your server reaches *out* to Cloudflare and holds a persistent tunnel. Traffic flows back through that tunnel. No port forwarding, no public IP needed.

---

## Prerequisites

- **OS:** Ubuntu 22.04+ / Windows 11 with WSL2 (Ubuntu)
- **Docker:** Docker Engine (Linux) or Docker Desktop with WSL2 backend (Windows)
- **Domain:** A domain you own with nameservers pointed to Cloudflare (free Cloudflare account)
- **Disk:** A partition or drive to store your data — mounted at a path you control
- **Cloudflare Tunnel:** Created via Cloudflare Zero Trust dashboard (free)

---

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/akhan172/selfhosted-cloud.git
cd selfhosted-cloud
```

### 2. Create your data directory

**Linux:**
```bash
sudo mkdir -p /mnt/ncdata
# mount your partition here — see Phase 1 of the full guide
```

**Windows (WSL2) — easiest:**
```bash
mkdir -p /mnt/d/nextcloud-data   # use your actual drive letter
```

### 3. Configure docker-compose.yml

Edit `docker-compose.yml` and replace:

| Placeholder | Replace with |
|---|---|
| `your_root_password` | Strong MariaDB root password |
| `your_db_password` | Strong MariaDB user password |
| `your_admin_password` | Your Nextcloud admin password |
| `yourdomain.com` | Your actual domain (e.g. khankloud.in) |
| `/mnt/d/nextcloud-data` | Your actual data directory path |
| `YOUR_CLOUDFLARE_TUNNEL_TOKEN` | Token from Cloudflare Zero Trust tunnel |

### 4. Get your Cloudflare tunnel token

1. Go to [Cloudflare Zero Trust](https://one.dash.cloudflare.com) → Networks → Tunnels
2. Create a tunnel → name it anything → copy the token (starts with `eyJ...`)
3. Paste it in `docker-compose.yml`

### 5. Start everything

```bash
docker compose up -d
docker compose ps   # all 3 should show "running"
```

### 6. Configure the tunnel public hostname

In Cloudflare Zero Trust → Tunnels → your tunnel → Public Hostnames → Add:

| Field | Value |
|---|---|
| Subdomain | *(leave blank)* |
| Domain | yourdomain.com |
| Type | HTTP |
| URL | app:80 |

### 7. Set trusted domains and proxy config

Run once after first startup:

```bash
docker compose exec app php occ config:system:set trusted_domains 0 --value='localhost'
docker compose exec app php occ config:system:set trusted_domains 1 --value='yourdomain.com'
docker compose exec app php occ config:system:set trusted_proxies 0 --value='172.20.0.0/16'
docker compose exec app php occ config:system:set overwriteprotocol --value='https'
docker compose exec app php occ config:system:set overwritehost --value='yourdomain.com'
```

### 8. Access your cloud

| From | URL |
|---|---|
| Home (laptop) | http://localhost:8080 |
| Anywhere (mobile data, other networks) | https://yourdomain.com |

Install the **Nextcloud** app on your phone, enter your domain, and log in. Enable auto photo backup in the app settings.

---

## Security checklist

- [ ] Change all default passwords in `docker-compose.yml` before first run
- [ ] Enable 2FA: Profile → Settings → Security → Two-Factor Authentication (use Google Authenticator or Authy)
- [ ] Nextcloud admin panel → Security → run the security scan

---

## Maintenance

Update all containers monthly:

```bash
docker compose pull
docker compose down
docker compose up -d
```

---

## Troubleshooting

**502 Bad Gateway on mobile data**  
Run `docker ps` and check for duplicate cloudflared containers from a previous session. Stop and remove the old one — it won't be on the correct Docker network.

**"Access through untrusted domain" error**  
Re-run the `php occ config:system:set trusted_domains` commands from Step 7.

**localhost:8080 not reachable**  
Check that the `ports: - "8080:80"` line is present under the `app` service in your compose file.

**Cloudflare logs show `lookup app: no such host`**  
All three services must be on the same Docker network. Verify all have `networks: - cloud` and run `docker compose down --remove-orphans && docker compose up -d`.


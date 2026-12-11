# n8n on Synology NAS: Docker Compose with PostgreSQL and Task Runners

[![n8n](https://img.shields.io/badge/n8n-self--hosted-EA4B71?logo=n8n&logoColor=white)](https://n8n.io/)
[![PostgreSQL 17](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Synology DSM](https://img.shields.io/badge/Synology-DSM%207-B5B5B6?logo=synology&logoColor=white)](https://www.synology.com/dsm)
[![Portainer](https://img.shields.io/badge/Portainer-stack-13BEF9?logo=portainer&logoColor=white)](https://www.portainer.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/scdemanett/n8n-docker-synology?style=flat&logo=github)](https://github.com/scdemanett/n8n-docker-synology/stargazers)

A ready-to-deploy **Docker Compose stack for self-hosting [n8n](https://n8n.io/) on a Synology NAS**, with a **PostgreSQL 17** database and **external task runners** for JavaScript and Python Code nodes. Deploy it as a **Portainer stack**, a **Synology Container Manager project** (DSM 7.2+), or with plain `docker compose` over SSH.

n8n is an open-source, self-hostable workflow automation tool (an alternative to Zapier and Make). Running it on your own NAS keeps your workflows, credentials and data at home, with no per-execution fees.

## 📑 Contents

- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start) (Docker Compose, Portainer, Container Manager)
- [Environment Variables](#-environment-variables)
- [LAN-Only (HTTP, No Domain)](#-lan-only-http-no-domain)
- [HTTPS via Synology Reverse Proxy](#-https-via-synology-reverse-proxy)
- [Troubleshooting](#-troubleshooting)
- [Updates](#-updates)
- [FAQ](#-faq)

## 🚀 Features

- **Environment variable configuration** for security and portability
- **Synology NAS optimized** with proper volume mapping
- **Portainer compatible** with easy UI deployment
- **PostgreSQL 17** database with health checks
- **External task runners** (JavaScript and Python Code nodes) in a separate container
- **HTTPS ready** with proper SSL cookie configuration
- **Automatic restarts** and health monitoring

## 📋 Prerequisites

- Synology NAS that runs **Container Manager** (DSM 7.2+) or the older **Docker** package (DSM 7.0/7.1), on an x86-64 or ARM64 CPU
- At least 4 GB of RAM recommended (the stack's memory limits add up to about 3.5 GB)
- SSH access to your Synology NAS
- Domain name configured (for HTTPS setup)
- OpenSSL for key generation

## ⚡ Quick Start

### Option 1: Docker Compose (Command Line)

1. **Clone this repository** or download the files:
   ```bash
   git clone https://github.com/scdemanett/n8n-docker-synology.git
   cd n8n-docker-synology
   ```

2. **Create environment file**:
   ```bash
   cp env.example .env
   ```

3. **Generate encryption key**:
   ```bash
   openssl rand -hex 32
   ```

4. **Edit `.env` file** with your values:
   - Update `POSTGRES_PASSWORD` with a strong password
   - Set `N8N_ENCRYPTION_KEY` to the generated key
   - Set `N8N_RUNNERS_AUTH_TOKEN` to a second generated key
   - Configure `N8N_HOST` and `N8N_WEBHOOK_URL` with your domain
   - Adjust other settings as needed

5. **Create data directories** (SSH into Synology):
   ```bash
   mkdir -p /volume1/docker/n8n/db
   mkdir -p /volume1/docker/n8n/data
   mkdir -p /volume1/docker/n8n/files
   ```

6. **Deploy**:
   ```bash
   docker-compose up -d
   ```

### Option 2: Portainer (Recommended)

1. **Generate encryption key and runners token** (run twice, one value for each):
   ```bash
   openssl rand -hex 32
   ```

2. **Create data directories** (SSH into Synology):
   ```bash
   mkdir -p /volume1/docker/n8n/db
   mkdir -p /volume1/docker/n8n/data
   mkdir -p /volume1/docker/n8n/files
   ```

3. **Deploy in Portainer**:
   - Go to **Stacks** → **Add stack**
   - Name your stack (e.g., `n8n`)
   - Copy and paste the `docker-compose.yml` contents
   - Add environment variables (see section below)
   - Click **Deploy the stack**

> **Note:** Change variables on the **stack** (Stacks → your stack → Editor → Environment variables → Update the stack), not on the container. Container-level edits are overwritten on the next stack redeploy.

### Option 3: Synology Container Manager (DSM 7.2+)

1. Create the data directories as in Option 2, plus a project folder such as `/volume1/docker/n8n/project`.
2. Copy `docker-compose.yml` into the project folder, and copy `env.example` there as `.env` with your values filled in (Container Manager reads `.env` from the project folder).
3. In **Container Manager → Project → Create**, name the project `n8n`, set **Path** to the project folder, choose **Use existing docker-compose.yml**, and finish the wizard.

## 🔧 Environment Variables

All configuration is done via environment variables. See `env.example` for a complete template.

### Required Variables

| Variable             | Description        | Example                              |
|----------------------|--------------------|--------------------------------------|
| `POSTGRES_PASSWORD`  | Database password  | `your_secure_password_here`          |
| `N8N_ENCRYPTION_KEY` | n8n encryption key | Generate with `openssl rand -hex 32` |
| `N8N_RUNNERS_AUTH_TOKEN` | Shared secret for task runners | Generate with `openssl rand -hex 32` |
| `N8N_HOST`           | Your domain name   | `n8n.yourname.synology.me`           |
| `N8N_WEBHOOK_URL`    | Full webhook URL   | `https://n8n.yourname.synology.me`   |

### Optional Variables (with defaults)

| Variable            | Default               | Description                         |
|---------------------|-----------------------|-------------------------------------|
| `POSTGRES_DB`       | `n8n`                 | Database name                       |
| `POSTGRES_USER`     | `n8ndbuser`           | Database username                   |
| `N8N_PROTOCOL`      | `https`               | Protocol (http/https)               |
| `N8N_PORT`          | `5678`                | External port                       |
| `N8N_SECURE_COOKIE` | `true`                | Secure cookies (set false for HTTP) |
| `N8N_PROXY_HOPS`    | `0`                   | Set `1` behind a reverse proxy      |
| `TIMEZONE`          | `America/New_York`    | System timezone                     |
| `DATA_PATH`         | `/volume1/docker/n8n` | Data storage path                   |
| `N8N_VERSION`       | `latest`              | Tag for both n8n and runners images |
| `NODE_HEAP_SIZE_MB` | `1536`                | Node heap for n8n (below the 2G limit) |

### Portainer Environment Variables Setup

In Portainer's Stack interface, add these in the "Environment variables" section:

| Name                 | Value                              | Notes                          |
|----------------------|------------------------------------|--------------------------------|
| `POSTGRES_DB`        | `n8n`                              | Database name                  |
| `POSTGRES_USER`      | `n8ndbuser`                        | Database user                  |
| `POSTGRES_PASSWORD`  | `your_secure_password`             | **Must be strong!**            |
| `N8N_HOST`           | `n8n.yourname.synology.me`         | Your domain                    |
| `N8N_WEBHOOK_URL`    | `https://n8n.yourname.synology.me` | Full URL                       |
| `N8N_ENCRYPTION_KEY` | `generated_key_from_openssl`       | **Required!**                  |
| `N8N_RUNNERS_AUTH_TOKEN` | `generated_key_from_openssl`   | **Required!** (different value) |
| `N8N_PROTOCOL`       | `https`                            | Or `http` for testing          |
| `N8N_PORT`           | `5678`                             | External port                  |
| `N8N_SECURE_COOKIE`  | `true`                             | Set `false` if not using HTTPS |
| `N8N_PROXY_HOPS`     | `1`                                | `1` behind a reverse proxy     |
| `TIMEZONE`           | `America/New_York`                 | Your timezone                  |
| `DATA_PATH`          | `/volume1/docker/n8n`              | Synology path                  |

## 📁 Directory Structure

```
/volume1/docker/n8n/
├── db/          # PostgreSQL data
├── data/        # n8n workflows and settings
└── files/       # n8n file storage
```

## 🛠 Deployment Steps

### Docker Compose Deployment

1. Ensure all prerequisites are met
2. Configure your `.env` file
3. Create required directories
4. Run: `docker-compose up -d`
5. Check logs: `docker-compose logs -f`

### Portainer Deployment

1. **Pre-deployment checklist**:
   - ✅ Generated encryption key
   - ✅ Created data directories
   - ✅ Configured domain/DNS
   - ✅ Port 5678 available

2. **In Portainer**:
   - Navigate to **Stacks** → **Add stack**
   - Name your stack (e.g., `n8n`)
   - Paste `docker-compose.yml` contents
   - Add all environment variables from table above
   - Click **Deploy the stack**

3. **Monitor deployment**:
   - Check container health status
   - View logs if any issues occur
   - Wait for both containers to be healthy

## 🎯 Post-Deployment

1. **Access n8n**:
   - HTTP: `http://your-synology-ip:5678`
   - HTTPS: `https://your-domain.synology.me`

2. **Complete setup wizard**:
   - Create admin account
   - Configure additional settings
   - Test webhook functionality

3. **Verify functionality**:
   - Database connection working
   - Workflows can be created
   - File storage accessible

## 🔒 Security Notes

- **Never commit `.env`** to version control (already in `.gitignore`)
- **Use strong passwords** (minimum 16 characters with mixed case, numbers, symbols)
- **Generate unique encryption key** for each installation
- **Keep environment variables secure**:
  ```bash
  chmod 600 .env  # If using Docker Compose
  ```
- **Use HTTPS in production** with valid SSL certificates
- **Regular backups** of `/volume1/docker/n8n/` directory
- **Keep containers updated** regularly

## 🏠 LAN-Only (HTTP, No Domain)

The simplest setup if n8n never needs to be reached from the internet. No certificates, no reverse proxy, no port forwarding.

1. Stack variables (replace `192.168.1.10` with your NAS's LAN IP):

   | Name                | Value                       |
   |---------------------|-----------------------------|
   | `N8N_HOST`          | `192.168.1.10`              |
   | `N8N_PROTOCOL`      | `http`                      |
   | `N8N_WEBHOOK_URL`   | `http://192.168.1.10:5678/` |
   | `N8N_SECURE_COOKIE` | `false`                     |
   | `N8N_PROXY_HOPS`    | `0`                         |

2. Redeploy the stack and browse to `http://192.168.1.10:5678`.
3. Make sure your router has **no port forward** to port 5678. Traffic is unencrypted, so keep it on your LAN.

Limitations: external services (GitHub, Stripe, etc.) cannot reach your webhooks, and use an `http://` URL — not `https://` — or the browser will fail with `ERR_SSL_PROTOCOL_ERROR`.

## 🔐 HTTPS via Synology Reverse Proxy

n8n itself only serves plain HTTP on port 5678. For HTTPS, let DSM terminate TLS:

1. **Control Panel → Login Portal → Advanced → Reverse Proxy → Create**
   - Source: `HTTPS`, hostname `n8n.example.com`, port `443`
   - Destination: `HTTP`, `localhost`, port `5678`
   - **Custom Header → Create → WebSocket** (required by the n8n editor)
2. **Control Panel → Security → Certificate → Settings**: assign a certificate covering the hostname (e.g. a `*.example.com` wildcard) to the new reverse proxy entry.
3. Point DNS for the hostname at the NAS (a local DNS record on your router is enough for LAN-only access).
   - If port 443 is forwarded to the NAS for other services, anyone can still reach n8n by sending its hostname. Keep it LAN-only with **Reverse Proxy → Access Control Profile**: allow your LAN subnet (e.g. `192.168.1.0/24`), deny all, and attach the profile to the n8n entry.
4. Stack variables: `N8N_HOST=n8n.example.com`, `N8N_PROTOCOL=https`, `N8N_WEBHOOK_URL=https://n8n.example.com/`, `N8N_SECURE_COOKIE=true`, `N8N_PROXY_HOPS=1`.

## 🚨 Troubleshooting

### Common Issues

| Issue                          | Solution                                          |
|--------------------------------|---------------------------------------------------|
| **Database connection failed** | Ensure `POSTGRES_PASSWORD` matches in all places  |
| **Cookie/session errors**      | Set `N8N_SECURE_COOKIE=false` if not using HTTPS  |
| **`ERR_SSL_PROTOCOL_ERROR`**   | n8n only speaks HTTP; `N8N_PROTOCOL=https` does not enable TLS. Use a reverse proxy (see above) or `http://` |
| **Permission denied**          | Check directory permissions and ownership         |
| **Port already in use**        | Change `N8N_PORT` to an available port            |
| **Webhook not working**        | Verify `N8N_WEBHOOK_URL` and firewall settings    |
| **`JavaScript heap out of memory`** | Raise `NODE_HEAP_SIZE_MB` (and the n8n memory limit with it). If it keeps growing, prune execution data |
| **Code node: task runner not connecting** | `N8N_RUNNERS_AUTH_TOKEN` must be set, and `N8N_VERSION` must be the same for both images |
| **Container won't start**      | Check logs: `docker-compose logs` or in Portainer |

### Health Checks

The database and n8n containers include health checks:
- **PostgreSQL**: Uses `pg_isready` command
- **n8n**: Checks port 5678 availability

Monitor these in Portainer's container view or via:
```bash
docker-compose ps
```

### Log Monitoring

**Docker Compose**:
```bash
docker-compose logs -f          # All services
docker-compose logs -f n8n      # n8n only
docker-compose logs -f db       # Database only
```

**Portainer**: Use the built-in log viewer in the container details.

## 🔄 Updates

### Updating n8n

1. **Backup your data** first
2. **Pull new image**:
   ```bash
   docker-compose pull
   docker-compose up -d
   ```
3. **In Portainer**: Redeploy the stack

### Upgrading from an older version of this stack

Newer n8n releases deprecate some variables and need more memory. When you update the stack:

1. Rename the stack variable `WEBHOOK_URL` to `N8N_WEBHOOK_URL` (same value).
2. Add `N8N_RUNNERS_AUTH_TOKEN` (generate with `openssl rand -hex 32`).
3. Paste the new `docker-compose.yml` and redeploy. This adds an `n8n-runners` container that runs Code nodes, Python included, and sets an explicit Node heap size so n8n doesn't crash with `JavaScript heap out of memory`.

### Updating PostgreSQL

⚠️ **Major version updates require special care** - backup database first!

## 📦 What's Included

- **docker-compose.yml**: Main orchestration file
- **env.example**: Environment variables template  
- **README.md**: This comprehensive guide
- **.gitignore**: Protects sensitive files
- **.github/ISSUE_TEMPLATE/**: Bug report form for this stack
- **LICENSE**: MIT

## 🤝 Portainer Benefits

- **Secure variable storage**: Environment variables encrypted
- **Easy updates**: Redeploy stacks without file editing
- **Visual monitoring**: Container health, logs, and metrics
- **User-friendly**: No command line required
- **Multi-environment**: Reuse configurations across environments

## ❓ FAQ

### Can I run n8n on a Synology NAS?

Yes. Any Synology model that runs Container Manager (or the older Docker package) on an x86-64 or ARM64 CPU can run this stack. The n8n, runners and PostgreSQL images are published for both architectures.

### Why PostgreSQL instead of the default SQLite?

PostgreSQL handles concurrent executions and large execution histories better, and it is the database n8n recommends for production. Its data lives in `${DATA_PATH}/db`, separate from n8n's own files.

### What are the n8n task runners for?

Recent n8n versions run Code node scripts (JavaScript and Python) in a separate runner process. This stack runs them in their own `n8n-runners` container, so a misbehaving script can't take down the main n8n process.

### Do I need a domain name or HTTPS?

No. For home use you can run [LAN-only over HTTP](#-lan-only-http-no-domain). You need a public HTTPS URL only when outside services (GitHub, Stripe, Telegram, etc.) must reach your webhooks; see [HTTPS via Synology Reverse Proxy](#-https-via-synology-reverse-proxy).

### How do I back up n8n on Synology?

Back up the whole `DATA_PATH` folder (default `/volume1/docker/n8n`), for example with Hyper Backup, and keep your `N8N_ENCRYPTION_KEY` somewhere safe. Without that key, saved credentials can't be decrypted after a restore. Stop the stack first, or use `pg_dump`, for a consistent database copy.

## 📞 Support

For issues specific to this setup, check the troubleshooting section above, then [open an issue](https://github.com/scdemanett/n8n-docker-synology/issues). If this stack saved you time, a ⭐ helps other Synology users find it. For n8n-specific questions, refer to the [official n8n documentation](https://docs.n8n.io/).

## 📄 License

Released under the [MIT License](LICENSE). n8n itself is distributed under its own [Sustainable Use License](https://docs.n8n.io/sustainable-use-license/). 
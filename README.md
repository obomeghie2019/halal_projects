# Halal Projects

A PHP + MySQL web application for tracking and showcasing development projects (e.g., "Featured Projects" by state/LGA), containerized with Docker and deployed to an Azure VM.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Local Development](#local-development)
- [Environment Variables / Configuration](#environment-variables--configuration)
- [Database](#database)
- [Deployment (Azure VM)](#deployment-azure-vm)
- [phpMyAdmin Access](#phpmyadmin-access)
- [CI/CD Pipeline](#cicd-pipeline)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)

## Overview

This project is a PHP web application backed by MySQL, running in Docker containers. It displays project data (states, LGAs, featured projects, admins) and is deployed on an Azure Ubuntu VM using Docker Compose.

## Tech Stack

- **Backend:** PHP 8.3 (mysqli / PDO)
- **Database:** MySQL 8.0
- **Web Server:** Apache (via official PHP Docker image)
- **DB Admin UI:** phpMyAdmin
- **Containerization:** Docker & Docker Compose
- **Hosting:** Azure Virtual Machine (Ubuntu)
- **CI/CD:** GitHub Actions (basic lint/build checks on PR, expanding to SonarCloud + auto-deploy)

## Project Structure

```
halal_projects/
├── docker-compose.yml       # Defines web, db, and phpmyadmin services
├── Dockerfile                # Builds the PHP/Apache web image
├── database.sql              # Initial DB schema + seed data
├── .github/
│   └── workflows/
│       └── ci.yml             # GitHub Actions CI workflow
├── src/                      # PHP application source (mounted into web container)
│   ├── config.php             # DB connection config
│   ├── index.php
│   └── ...
├── project_images/           # Static project images
├── uploads/                   # User-uploaded files
└── README.md
```

## Local Development

### Prerequisites

- Docker Desktop (Windows/Mac) or Docker Engine (Linux)
- Git

### Setup

```bash
git clone https://github.com/YOUR_USERNAME/halal_projects.git
cd halal_projects
docker compose up -d --build
```

The app will be available at `http://localhost:8080`.

### Services

| Service     | Container Name        | Port (host:container)   | Purpose                       |
|-------------|-----------------------|-------------------------|------------------------------ |
| web         | halal_php_app         | 8080:80                 | PHP application               |
| db          | halal_mysql           | (internal only) 3306    | MySQL database                |
| phpmyadmin  | halal_phpmyadmin      | 8234:80                 | Database administration UI    |

## Environment Variables / Configuration

Database credentials are currently set directly in `docker-compose.yml` and mirrored in `src/config.php`:

```php
define('DB_HOST', 'db');
define('DB_USER', 'root');
define('DB_PASS', '<see internal docs / secrets manager>');
define('DB_NAME', 'projects_work');
```

> **Note:** Root password was rotated from the original default. Do not commit real credentials to this repository — a `.env`-based configuration is a planned improvement (see [Roadmap](#roadmap)).

## Database

- **Engine:** MySQL 8.0
- **Database name:** `projects_work`
- **Tables:** `admins`, `states`, `lgas`, `projects` (with foreign keys linking `lgas` → `states`, and `projects` → `states` / `lgas`)
- **Initial schema/data:** `database.sql`, mounted to `/docker-entrypoint-initdb.d/` on first container start (only runs once, on a fresh/empty volume)

### Manually (re)importing the schema

If you need to import the schema into an already-running database container:

```bash
docker exec -i halal_mysql mysql -uroot -p'<password>' projects_work < database.sql
```

### Backing up the database

```bash
docker exec halal_mysql mysqldump -uroot -p'<password>' projects_work > backup_$(date +%Y%m%d).sql
```

## Deployment (Azure VM)

The app runs on an Azure Ubuntu VM using Docker Compose directly (no orchestrator like Kubernetes at this stage).

### One-time VM setup

- Docker & Docker Compose plugin installed
- Project files copied to `~/app` on the VM
- Azure NSG (Network Security Group) inbound rules opened for:
  - `8080` (web app)
  - `8234` (phpMyAdmin — ideally restricted to a specific source IP, not "Any")
  - `22` (SSH)

### Deploying changes

From your local machine:

```bash
scp -i /path/to/key.pem -r . user@<VM_IP>:~/app
```

Then on the VM:

```bash
cd ~/app
docker compose up -d --build
```

### Checking status

```bash
docker compose ps
docker compose logs web
docker compose logs db
```

## phpMyAdmin Access

phpMyAdmin uses **cookie-based authentication** (login form), not auto-login — you must enter credentials each time:

- URL: `http://<VM_IP>:8234`
- Server: `db`
- Username: `root`
- Password: *(rotated — see internal secrets)*

> **Security note:** Restrict the Azure NSG rule for port 8234 to trusted IP addresses only. Exposing a database admin panel broadly, even with authentication, increases attack surface.

## CI/CD Pipeline

A GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every pull request and push to `main`:

- **PHP lint check** — validates syntax of all `.php` files in `src/`
- **docker-compose validation** — catches YAML/schema errors in `docker-compose.yml` before they reach deployment

### Planned pipeline additions

1. **SonarCloud integration** — static code analysis and quality gate checks on every PR
2. **Automated deployment** — merges to `main` trigger an SSH-based deploy to the Azure VM
3. **Live metrics/monitoring** — container health, resource usage, and app-level metrics dashboard

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `mysqli_sql_exception: No such file or directory` | `DB_HOST` set to `localhost` instead of `db` in a containerized setup | Set `DB_HOST` to `db` (the Compose service name) |
| `Access denied for user 'root'@'...'` | Password mismatch between `config.php` / phpMyAdmin and MySQL's actual current password | Verify with `docker exec -it halal_mysql mysql -uroot -p'<pw>' -e "SELECT 1;"`; update `ALTER USER` for both `'root'@'%'` and `'root'@'localhost'` |
| `Table 'projects_work.projects' doesn't exist` | `database.sql` never imported (e.g., mounted path was a directory, not a file) | Manually import via `docker exec -i halal_mysql mysql -uroot -p'<pw>' projects_work < database.sql` |
| Page unreachable externally but works via `curl localhost` on the VM | Azure NSG inbound rule missing for that port | Add an inbound rule for the relevant port in Azure Portal → VM → Networking |
| `docker compose up` YAML parse error | Typo/indentation issue in `docker-compose.yml` | Run `docker compose config` to validate before `up`; rewrite the file with a heredoc (`cat > file << 'EOF' ... EOF`) if editing in `vi`/`nano` introduces errors |

## Roadmap

- [ ] Move secrets (DB passwords) out of `docker-compose.yml` into a `.env` file (git-ignored)
- [ ] Add SonarCloud static analysis + quality gate to CI
- [ ] Add automated deployment workflow (merge to `main` → deploy to Azure VM)
- [ ] Add HTTPS via a reverse proxy (Nginx) + Let's Encrypt, once a domain name is attached to the VM
- [ ] Add a live metrics/monitoring dashboard (e.g., container health, resource usage)
- [ ] Restrict phpMyAdmin access to trusted IPs only at the network level

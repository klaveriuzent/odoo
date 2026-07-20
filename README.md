# Odoo 19 Development Environment

This project provides an **Odoo 19** development environment using Docker Compose, with PostgreSQL 15 and custom module support.

## Prerequisites

- [Docker](https://docs.docker.com/engine/install/) (24+)
- [Docker Compose](https://docs.docker.com/compose/install/) (2.20+)

## Directory Structure

```
.
├── addons/                 # Custom Odoo modules
├── docker-compose.yml      # Docker service configuration
├── .env.example            # Environment template
├── .gitignore
└── README.md
```

## Setup

### 1. Clone the repository

```bash
git clone <repo-url>
cd odoo-19
```

### 2. Configure environment

Copy `.env.example` to `.env` and fill in the values:

```bash
cp .env.example .env
```

Example `.env`:

```ini
DB_USER=odoo
DB_PASSWORD=odoo
DB_NAME_DEFAULT=postgres
ODOO_DB_NAME=odoo_db
```

### 3. Start containers

```bash
docker compose up -d
```

Odoo will be available at [http://localhost:8069](http://localhost:8069).

## Adding Custom Modules

1. Create a module directory inside `addons/`:

```bash
mkdir addons/my_module
```

2. Create the standard Odoo module structure (`__manifest__.py`, `__init__.py`, models, views, etc.)

3. The web container already mounts `./addons` to `/mnt/extra-addons`, so the module will be detected automatically after restart:

```bash
docker compose restart web
```

## Useful Commands

| Command | Description |
|---|---|
| `docker compose up -d` | Start all containers in background |
| `docker compose down` | Stop and remove containers |
| `docker compose logs -f web` | Follow Odoo logs |
| `docker compose restart web` | Restart Odoo service |
| `docker compose exec web odoo -d odoo_db -i base` | Install base module on a specific database |
| `docker compose exec db psql -U odoo odoo_db` | Access Odoo database via psql |

## Ports

| Port | Service |
|---|---|
| `8069` | Odoo (HTTP) |
| `8072` | Odoo (longpolling) |

## Notes

- `.env` is listed in `.gitignore` and will not be committed.
- Database and filestore data are stored in Docker volumes (`odoo-db-data`, `odoo-web-data`).
- To delete all data (including volumes):

```bash
docker compose down -v
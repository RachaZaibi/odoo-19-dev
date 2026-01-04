
# 📦 Odoo 19 Local Development Setup

## 📋 Overview

This guide covers setting up Odoo 19 for local development on Windows 11. Odoo is an open-source ERP and CRM system.

## 🚀 Quick Start

### Prerequisites

- **Python 3.9** (not 3.10+)
- **PostgreSQL 16**
- **Git** (optional)
- **Node.js** (for frontend assets)

### Installation Steps

1. **Clone the Repository**

```bash
git clone --depth 1 --branch 19.0 https://github.com/odoo/odoo.git odoo-19
cd odoo-19
```

2. **Setup Virtual Environment**

```bash
python -m venv venv
venv\Scripts\activate
```

3. **Install Dependencies**

```bash
pip install --upgrade pip
pip install -r requirements.txt
pip install psycopg2-binary pillow python-ldap
```

4. **Setup PostgreSQL Database**

```bash
# Using pgAdmin or psql:
# 1. Create user: odoo19 with password: odoo19pass
# 2. Create database: odoo19_db owned by odoo19
```

5. **Configure Odoo**
   Create `odoo.conf`:

```ini
[options]
admin_passwd = admin
db_host = localhost
db_port = 5432
db_user = odoo19
db_password = odoo19pass
db_name = odoo19_db
addons_path = addons
http_port = 8069
```

6. **Initialize Database**

```bash
python odoo-bin -c odoo.conf -i base --stop-after-init
```

7. **Run Odoo**

```bash
python odoo-bin -c odoo.conf
```

8. **Access Odoo**

- URL: `http://localhost:8069`
- Email: `admin`
- Password: `admin/localhost:8069` with database `odoo19_db`

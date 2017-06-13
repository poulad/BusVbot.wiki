# Configure Postgres database for deployment

Create user for bot

```bash
sudo su - postgres

createuser --createdb -P myttcbot
```

```sql
CREATE DATABASE myttcbot with OWNER = myttcbot;
```

> Open port 5432 through firewall.
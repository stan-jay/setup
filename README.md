# Stan Jay Local Setup

Shared local Docker services for Stan Jay Solutions projects.

## Services

- PostgreSQL
- Redis
- MinIO
- MinIO bucket bootstrap
- Mailpit
- pgAdmin

## Setup

```bash
cp .env.example .env
docker network create sjs_shared
docker compose up -d
```

Update `.env` with local passwords before starting services.

## Databases

The `init-sjs-databases.sql` file lists the standard local databases:

- `sj_tme`
- `general_election_platform`
- `self_checkout_db`
- `erp_database`
- `churchhub_db`

## Security

Do not commit `.env` or real local credentials.

# Database Migration Strategy

## Current State
BookIQ uses Django's built-in migration system with SQLite.

**Applied Migrations:**
- `books/0001_initial` — Book and ChatHistory models
- `books/0002_aifeedback` — AIFeedback model for thumbs up/down

---

## Migration Workflow

### Creating a Migration
```bash
# After changing models.py
python manage.py makemigrations
python manage.py migrate
```

### Checking Migration Status
```bash
python manage.py showmigrations
```

### Rolling Back
```bash
# Rollback to specific migration
python manage.py migrate books 0001_initial
```

---

## Production Migration (Railway)

```bash
# Run migration on Railway production
railway run python manage.py migrate
```

**Important:** Always run migrations before deploying new code that changes models.

---

## Schema Change Guidelines

1. **Never delete migrations** — breaks production
2. **Always makemigrations locally first** — test before pushing
3. **Backup before migrating** — run `dumpdata` first
4. **Test rollback** — ensure previous migration works

---

## Future: PostgreSQL Migration

When scaling beyond SQLite:
1. Install `psycopg2`: `pip install psycopg2-binary`
2. Update `DATABASE_URL` in Railway Variables
3. Run `migrate` on new database
4. Use `dumpdata/loaddata` to transfer existing data
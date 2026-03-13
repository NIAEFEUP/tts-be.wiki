# Database

The backend uses **SQLite** for local development and stores it at `django/tts_be/database.db`. The database is pre-populated with real course and schedule data scraped from Sigarra.

---

## Getting the database

### Option A — Download from Google Drive (recommended)

Download `database.db` from the [NIAEFEUP Google Drive](https://drive.google.com/drive/folders/17vEa8E6kUp3EiIO7f4zYzcua2g-zZKeP) (NIAEFEUP members only) and place it at:

```
tts-be/django/tts_be/database.db
```

### Option B — Generate it yourself

If you don't have Drive access, you can scrape the data directly from Sigarra using [uporto-schedule-scrapper](https://github.com/NIAEFEUP/uporto-schedule-scrapper). Follow the instructions in that repository — it will output a `database.db` file you can drop in at the same path.

---

## Environment variables

The backend reads database connection settings from `django/.env.dev`. The defaults from `.env.example` work for local development:

```bash
POSTGRES_DB=tts
POSTGRES_USER=root
POSTGRES_PASSWORD=root
POSTGRES_HOST=db          # name of the Docker container
POSTGRES_PORT=5432
```

> `POSTGRES_HOST` must match the service name in `docker-compose.yaml` — it is `db` by default. If you change the service name, update this variable too.

For the SQLite database used directly by Django (schedule data), no extra config is needed — Django finds it at the path hardcoded in `settings.py`.

---

## Schema overview

The database contains data scraped from Sigarra, organised into these main tables:

| Table | Contents |
|-------|----------|
| `faculty` | Faculties at UPorto (FEUP, FCUP, …) |
| `course` | Degree programmes per faculty |
| `course_unit` | Curricular units per course |
| `class` | Individual classes (turmas) per course unit |
| `class_slot` | Schedule slots (day, time, room) per class |
| `teacher` | Teachers assigned to classes |

Exchange and collaborative session features add their own tables on top of this base data.

---

## Migrations

Django migrations track changes to the ORM models. Whenever a model changes, a migration must be created and applied.

```bash
# Generate a migration after changing a model
docker compose exec django python manage.py makemigrations

# Apply pending migrations
docker compose exec django python manage.py migrate
```

> Always commit migrations together with the model change that required them. Reviewers will check for this.

---

## Mock data for Exchange

If you're working on the **Feup Exchange** feature you'll want dummy marketplace data:

```bash
# From the tts-be root — replace 202300001 with your UP number
./scripts/marketplace/mock_data.sh 202300001
```

This script:
1. Wipes the `marketplace_exchange` and `direct_exchange` tables
2. Inserts sample exchange requests with the given UP number set as the exchange admin

> **Only run this on your local dev database.** It deletes real data from those tables.

To test exchanges between two users without two Sigarra accounts, you can hot-swap the logged-in user:

```bash
./scripts/marketplace/change_login.sh 202405731
```

This directly updates the session in the database to authenticate as the given mechanographic number. Run it again with your own number to switch back.

---

## Resetting the database

To fully reset to a clean state, replace `database.db` with a fresh copy from Drive (or re-run the scraper), then reapply migrations:

```bash
docker compose exec django python manage.py migrate
```

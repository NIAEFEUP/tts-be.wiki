# Running the Project (Backend)

This page covers **backend** setup. The frontend must already be running before you start the backend — see the [frontend setup guide](https://github.com/NIAEFEUP/tts-fe/wiki/Running-the-project) if you haven't done that yet.

> **Before you start:** Make sure you have been added to the NIAEFEUP GitHub organisation. If you haven't, ask a coordinator.

---

## Prerequisites

| Tool | Why | Install guide |
|------|-----|---------------|
| **Git** | Clone the repository | [git-scm.com](https://git-scm.com/downloads) |
| **Docker Desktop** | Run the project in containers | [docker.com](https://www.docker.com/products/docker-desktop/) |

> **Linux users:** After installing Docker, follow the [post-install steps](https://docs.docker.com/engine/install/linux-postinstall/) so you can run `docker` without `sudo`.

---

## Step 1 — Add the TTS domain to your hosts file

The backend runs behind an nginx reverse proxy on a local HTTPS domain (`tts-dev.niaefeup.pt`). You need to tell your machine that this domain points to your own computer. This only needs to be done once.

### Linux / macOS

```bash
sudo nano /etc/hosts
```

Add this line at the bottom:

```
127.0.0.1 tts-dev.niaefeup.pt
```

Save with `Ctrl+O`, then exit with `Ctrl+X`.

### Windows

1. Open **File Explorer** → `C:\Windows\System32\drivers\etc`
2. Right-click `hosts` → **Open with Notepad** (as administrator)
3. Add at the bottom: `127.0.0.1 tts-dev.niaefeup.pt`
4. Save the file.

### Verify

```bash
ping tts-dev.niaefeup.pt
# Should show replies from 127.0.0.1
```

---

## Step 2 — Clone the repository

```bash
git clone git@github.com:NIAEFEUP/tts-be.git
cd tts-be
```

---

## Step 3 — Set up the environment file

```bash
cp django/.env.example django/.env.dev
```

Open `django/.env.dev` and fill in the required values:

```bash
SIGARRA_USERNAME=20XXXXXXX    # your UP number (digits only, no "up" prefix)
SIGARRA_PASSWORD=your_password
```

These credentials are used by the fetcher service to pull schedule data from Sigarra.

**Non-federated auth (simpler, recommended to start):**

```bash
FEDERATED_AUTH=0
```

**Federated auth (real Sigarra login via OIDC):**

```bash
FEDERATED_AUTH=1
OIDC_RP_CLIENT_ID=     # ask a coordinator or project manager
OIDC_RP_CLIENT_SECRET= # ask a coordinator or project manager
```

Everything else in `.env.dev` can be left as the defaults from `.env.example` for local development. The database credentials (`POSTGRES_*`) are only used internally between Docker containers and don't need to be changed.

---

## Step 4 — Add the database

The backend needs a pre-populated SQLite database with real course and schedule data scraped from Sigarra.

1. Download `database.db` from the [NIAEFEUP Google Drive](https://drive.google.com/drive/folders/17vEa8E6kUp3EiIO7f4zYzcua2g-zZKeP) (NIAEFEUP members only).
   - No Drive access? You can generate the database yourself using [uporto-schedule-scrapper](https://github.com/NIAEFEUP/uporto-schedule-scrapper).
2. Place the file at: `tts-be/django/tts_be/database.db`

See [Database](Database) for more detail on the database structure and how to regenerate it.

---

## Step 5 — Build and run

```bash
cd tts-be
docker compose build
docker compose up
```

This starts three containers:
- **django** — the Django REST API on port `8100` internally, exposed through nginx
- **nginx** — reverse proxy on port `443`, terminating HTTPS at `https://tts-dev.niaefeup.pt`
- **fetcher** — background service that periodically scrapes Sigarra for updated schedule data

> **Certificate warning in browser:** This is expected the first time. The nginx container uses a self-signed local CA cert. To remove the warning permanently, install the local CA by following step 2 of the [frontend federated auth guide](https://github.com/NIAEFEUP/tts-fe/wiki/Federated-authentication-in-development-environment).

Once both frontend and backend are running, open **`https://tts-dev.niaefeup.pt/planner`** in your browser.

---

## Step 6 — (Optional) Populate exchange mock data

If you're working on the **Feup Exchange** milestone you'll want mock marketplace data in the database.

```bash
cd tts-be
# Replace 202300001 with your UP number — this makes you the exchange admin
./scripts/marketplace/mock_data.sh 202300001
```

> **Warning:** This script wipes the `marketplace_exchange` and `direct_exchange` tables and refills them with dummy data. Only run it on your local dev database, never on production.

To switch to a different logged-in user without going through a Sigarra login (useful for testing exchanges between two accounts):

```bash
./scripts/marketplace/change_login.sh 202405731
```

This updates the session in the database to point to the given UP number. Run `change_login.sh` with your own UP number again to switch back.

See [Exchange](Exchange) for more context on the exchange feature.

---

## Stopping

```bash
docker compose down
```

To also remove the database volume (full reset):

```bash
docker compose down -v
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `docker: command not found` | Make sure Docker Desktop is installed and running |
| `https://tts-dev.niaefeup.pt` not reachable | Check that `127.0.0.1 tts-dev.niaefeup.pt` is in your hosts file |
| Certificate warning in browser | Install the local CA cert (see step 5 above) |
| Backend can't find `database.db` | File must be at `django/tts_be/database.db` |
| `django` container crashes on startup | Check `django/.env.dev` — all required variables must be set |
| API returns 401 on every request | `FEDERATED_AUTH` mismatch between frontend and backend `.env` files |
| `Permission denied (publickey)` on git clone | [Add your SSH key to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) |

Welcome to the backend wiki for [TTS — Time Table Selector](https://tts.niaefeup.pt), developed by [NIAEFEUP](https://ni.fe.up.pt).

The backend is responsible for **cleaning and serving university data** and providing the **REST API** consumed by the [frontend](https://github.com/NIAEFEUP/tts-fe).

---

## Getting Started

| | |
|---|---|
| **New to the project?** | Start with [Database](https://github.com/NIAEFEUP/tts-be/wiki/Database) and [API](https://github.com/NIAEFEUP/tts-be/wiki/API) |
| **Want to contribute?** | Read the [Contributing guide](https://github.com/NIAEFEUP/tts-be/blob/develop/.github/CONTRIBUTING.md) |
| **API reference?** | See [tts-niaefeup.readme.io](https://tts-niaefeup.readme.io/) |

### Prerequisites

- `docker`
- `docker-compose`

```bash
# Clone and set up
git clone git@github.com:NIAEFEUP/tts-be.git
cp django/.env.example django/.env  # fill in required values
docker compose build
docker compose up
```

See [Database](https://github.com/NIAEFEUP/tts-be/wiki/Database) for loading the initial data.

---

## Wiki Pages

- [Database](https://github.com/NIAEFEUP/tts-be/wiki/Database)
- [API](https://github.com/NIAEFEUP/tts-be/wiki/API)
- [Exchange](https://github.com/NIAEFEUP/tts-be/wiki/Exchange)
- [Contributing guide](https://github.com/NIAEFEUP/tts-be/blob/develop/.github/CONTRIBUTING.md)

---

## Active Milestones

| Milestone | Focus |
|-----------|-------|
| [Feup Exchange](https://github.com/NIAEFEUP/tts-be/milestone/3) | Schedule exchange feature |
| [Collaborative Sessions](https://github.com/NIAEFEUP/tts-be/milestone/6) | Real-time collaborative planning |

---

## Related

- [TTS Frontend](https://github.com/NIAEFEUP/tts-fe)
- [API Documentation](https://tts-niaefeup.readme.io/)
- [NIAEFEUP](https://ni.fe.up.pt)

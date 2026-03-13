# Contributing

The full contributing guide lives alongside the code so it's always in sync with the `develop` branch:

**[→ CONTRIBUTING.md](https://github.com/NIAEFEUP/tts-be/blob/develop/.github/CONTRIBUTING.md)**

---

## Quick Reference

### Workflow

```
Find/open issue → get assigned by PM → branch from milestone branch
→ implement → PR into milestone branch → review → merge
                                                      ↓
                          milestone branch → develop (when milestone is stable)
```

> Issues are assigned by the **project manager** — do not self-assign. Ask to be assigned.

### Milestone branches

| Milestone | Branch to target |
|-----------|-----------------|
| Feup Exchange | `feature/exchange` |
| Collaborative Sessions | `feature/collaborative-sessions` |

### Branch naming

```
feat/<description>   fix/<description>   refactor/<description>
chore/<description>  docs/<description>  test/<description>
```

Branch from the milestone branch, not from `develop`:
```bash
git checkout feature/exchange
git checkout -b feat/my-feature
```

### Every PR must have

- `Closes #<issue>` in the description
- The correct **milestone branch** as the target
- A **milestone** assigned in the sidebar
- A **reviewer** assigned

### Commit format

```
feat(exchange): add approval endpoint
fix(auth): validate admin flag before returning user data
chore(db): add migration for collaborative sessions
```

### Architecture rule

```
Views (HTTP only) → Controllers (all logic) → Models (data only)
```

Views must be thin. All business logic lives in controllers.

---

See the [full guide](https://github.com/NIAEFEUP/tts-be/blob/develop/.github/CONTRIBUTING.md) for code standards, migration rules, test expectations, and wiki update requirements.

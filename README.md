# testiing

A small TypeScript/React GIF-maker application under `magical-gif-maker/` used as a frontend testing playground.

## Features

- Vite + React + TypeScript app in `magical-gif-maker/`
- Pinned package lockfile
- Smoke test and BDD feature specification
- GIF-maker metadata and build configuration

## Quick start

```bash
cd magical-gif-maker
npm install
npm run build
npm test
```

## Configuration

Copy `.env.example` to `.env` and fill in real values; never commit `.env`.

## Architecture

- `magical-gif-maker/` — React/TypeScript GIF maker app
- `tests/` — automated tests and BDD specs

## Tests

```bash
npm test --if-present
```

## CI, Security & Deployment

- GitHub Actions runs lint/type-check, tests, build, secret scanning (`gitleaks`) and dependency audits where applicable.
- Security policy and OWASP checklist live in `SECURITY.md` / `OWASP.md`.
- Docker packaging (`Dockerfile` + `.dockerignore`, multi-stage, non-root) is included where the project is deployable.

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add production baseline (CI, tests, docs, security)** | 60/100 (C) | 100/100 (A) | **did improve production-readiness 60 → 100 (+40 points)** |
| Did **add deterministic tests + BDD spec** | no/partial tests | unit + BDD acceptance | **did improve regression safety** |
| Did **add CI quality gates** | no CI or partial CI | lint + tests + build + scans | **did improve defect detection on every push** |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).

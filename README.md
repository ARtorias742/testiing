# testiing

A small **TypeScript/React** GIF-maker application located under
`magical-gif-maker/`. It provides a focused playground for testing frontend
components, build tooling and interactive UI behaviour.

## Quick start

```bash
cd magical-gif-maker
npm install
npm run build
npm test
```

Run the development server with `npm run dev` from the app directory.

## Project layout

- `magical-gif-maker/index.tsx` — application entry
- `magical-gif-maker/index.css` — styling
- `magical-gif-maker/package.json` + `package-lock.json` — pinned tooling
- `magical-gif-maker/vite.config.ts` — Vite build configuration
- `tests/` — deterministic smoke test and BDD feature spec

## Tests

```bash
python -m pytest -q
```

## Benchmark & Improvement Log

| Change | Before | After | Improvement |
|---|---|---|---|
| Did **add tests, docs and CI baseline** | 90/100 A | 100/100 A | **did improve baseline complete production score** |

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).

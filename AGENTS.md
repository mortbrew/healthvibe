# Agent guide

healthvibe is a self-hosted Apple Health dashboard: Rust (Axum + SQLite) and a React app. Docs describe the app itself and stay reverse-proxy agnostic.

## Layout

- `crates/healthvibe-core` — storage, import, HAE ingest, profiles, dashboards. SQL migrations live in `crates/healthvibe-core/migrations/` (latest: `0020_dashboard_builtin_nav.sql`).
- `crates/healthvibe-server` — HTTP API and static web serving. Integration tests in `crates/healthvibe-server/tests/`.
- `crates/healthvibe-cli` — `healthvibe` binary.
- `crates/healthvibe-themes` — theme data.
- `web/` — Vite + React (`web/src`). Node tests in `web/tests/*.test.ts` (`node:test`).
- `scripts/gen_synthetic_export.py` — fake Apple Health export for local import. Never real data.
- `compose.yaml`, `Dockerfile`, `.env.example` — local container run. `appdata/` is runtime data.

## Build and test

Rust (repo root). CI (`.github/workflows/ci.yml`) runs these on `dev` and `main`:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

`cargo fmt` (without `--check`) rewrites sources. Server: `cargo run -p healthvibe-server`.

Web (`web/`, Node 22, lockfile `web/package-lock.json`). `npm run build` is `tsc -b && vite build`.

```sh
cd web
npm ci
npx tsc -b
npx vite build
node --experimental-strip-types --test tests/*.test.ts
```

Dev server: `npm run dev` (Vite proxies `/api` to `127.0.0.1:8000`).

Run only the tests that cover what you changed, then report a few-line pass/fail summary (command, counts, anything that failed). Do not run the full workspace suite unless the change is cross-cutting.

## Conventions

- Check `vision.md` before deciding a change; escalate anything it doesn't clearly cover to Toby (Captain decision hold).
- Show only imported Apple Health data. Do not add derived analysis, computed awards, or inferred metrics.
- Never commit real health data. Fixtures and `scripts/gen_synthetic_export.py` are synthetic demo data only. Exports (`export.xml`, `export.zip`, `apple_health_export/`), `appdata/`, and database files stay untracked.
- Privacy is per user. Dates and “today” follow that user’s time zone (`profiles.timezone`), not the server’s.
- `dev` is the only working branch. One open pull request, `dev` into `main`. Do not push or merge to `main` without Toby’s OK. Do not force-push.
- Docs stay reverse-proxy agnostic: do not prescribe a proxy product, host, or TLS terminator.

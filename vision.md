# Vision
## Purpose
A self-hosted, privacy-first Apple Health dashboard for full-history `export.xml` import, iPhone sync, multi-user use, and a themeable web UI.
## In scope
Health Auto Export ingest, manual Activity ring goals (export goals win on the same day), CSV export, Rust/Axum/SQLite API and React UI, per-user time zones, native Fitness and Health browsers, custom dashboards, lb/kg display of imported readings, and Docker Compose local installs.
## Out of scope
Derived analysis (show imported Apple Health data only); committing real health data; a read-only MCP server (planned, not built); a free first-party iPhone sync app; promoting the hidden DIY Shortcut ingest path in v1 Help.
## Design principles and non-negotiables
Share vibekit theming and style. Never commit real health data; synthetic demo data only. Per-user privacy and time zones. Docs stay reverse-proxy agnostic. The repo is public and auditable. Git is `dev`-only, one `dev`→`main` PR at a time, and no push or merge to `main` without Toby's OK. Agents run only relevant tests and report a short pass/fail summary.
## Bots may decide alone
In-scope UI and API work already described; visual polish listed under Next that does not change data meaning; relevant tests; proxy-agnostic docs.
## Captain decision hold (needs Toby)
Behavior changes, new dependencies, and anything security- or data-related, including ingest tokens, health records, login cookies/HTTPS, recovery-key design, the MCP server, and a free iOS sync app (depends on covering the Apple developer fee). Any push or merge to `main`.

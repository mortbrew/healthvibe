# Status

## Done

- Rust / Axum / SQLite API and React web app.
- Manual Activity ring goals (export goals win on the same day).
- Per-user time zones.
- Native Fitness and Health browsers.
- Blank Summary and custom dashboards: Add Card and an editable sidebar (migration `0020_dashboard_builtin_nav`).
- Animated activity rings and Move / Exercise bars.
- Sleep chart restyle.
- Pounds and kilograms as a display preference (`lb` / `kg`); stored readings stay as imported.

## Next

- Verify ring and bar animation on a real iPhone in Safari.
- Remaining sleep visual gaps, including the 6M view.
- Open questions: recovery-key design (`docs/design/recovery-key.md`) and a read-only MCP server (not built).

## Decisions

- Show imported Apple Health data only. No derived analysis.
- Never commit real health data. Synthetic demo data only.
- Per-user privacy and time zones.
- `dev` is the only working branch. One `dev` → `main` pull request. No push or merge to `main` without Toby’s OK.
- Docs stay reverse-proxy agnostic.
- Agents run only tests relevant to what they touched and report a few-line pass/fail summary.

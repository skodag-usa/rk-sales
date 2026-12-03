# Architecture Status

## Last verified commit

- `3dbb4d7` ("docs: add design spec for Firebase Firestore with 5-minute Google Sheets sync") + PI number lookup validation fixes (lightweight active FY PI lookup index `existingPIs` in `getDashboardData`, public `checkPIDuplicate` RPC API, real-time client-side warning `#piDuplicateWarning` with `border-rose-500` and debounced backend verification, self-edit exemption, form submission validation guard, and cache index clearing on `deleteEntry`).

## Status

- `docs/architecture/` created as persistent architecture knowledge (2026-11-22).
- Backend: single-file `Code.gs`; frontend: single `Index.html`; tests: `test/*.js`.

## Known discrepancies

- None. Data is strictly saved to month-specific tabs (`MMM-YYYY`) with live `TOTAL` summary rows, and Dashboard tab is maintained via `updateDashboardSheet_` with multi-tab aggregation and chunked `CacheService`. `All Entries` is completely eliminated.

## Gotchas

- `HEADERS`' last column must remain `Response ID` — `ID_COL`, `findRow_`, and `upsert_` depend on it (`Code.gs:41-42`).
- Single-file GAS: no modules; `Index.html` script block must stay syntactically valid (frontend test compiles it).
- No `clasp` config; deployment is manual paste.

## Verification

- Run all eight test suites from repo root before treating changes as verified:
  `node test/test_code_gs.js`, `test/test_e2e_simulation.js`, `test/test_email_report.js`, `test/test_frontend.js`, `test/test_backup.js`, `test/test_app_flow_simulation.js`, `test/test_performance.js`, `test/test_10k_records.js`.
- No build/lint/typecheck scripts; `package.json` is empty.

Source: `Code.gs`, `AGENTS.md`, tests in `test/`.

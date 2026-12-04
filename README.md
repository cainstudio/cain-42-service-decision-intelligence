# CAIN-42 service — decision-intelligence

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

CAIN Decision Intelligence Microservice

**Status:** prototype service · **tests:** 2 test files, `================== 40 passed, 1 skipped, 2 warnings in 3.11s ===================` on this host.

## API

| Method | Path |
|---|---|
| POST | `/api/v1/decision/intelligence` |
| GET | `/api/v1/decision/intelligence/{decision_id}` |
| GET | `/api/v1/decision/intelligence` |
| POST | `/api/v1/decision/intelligence/security/test` |
| GET | `/health` |
| GET | `/metrics` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `================== 40 passed, 1 skipped, 2 warnings in 3.11s ===================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `blc-blocked-redecision-2026-11-30` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `dg7-decision-grade-2026-11-30` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `evidence-genesis-corpus-2026-11-29` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `level-e6-evidence-curve-2026-12-01` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `rsi-evidence-audit-2026-12-01` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `rsi-r6-evidence-2026-12-01` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

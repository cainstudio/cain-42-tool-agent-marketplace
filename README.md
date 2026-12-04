# CAIN-42 service — agent-marketplace

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Agent Marketplace - real CRUD registry for publishing and discovering

**Status:** prototype service · **tests:** 1 test files, `============================== 17 passed in 1.98s ==============================` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| GET | `/health/ready` |
| GET | `/metrics` |
| POST | `/listings` |
| GET | `/catalog` |
| GET | `/listings/{listing_id}` |
| DELETE | `/listings/{listing_id}` |
| POST | `/listings/{listing_id}/ratings` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 17 passed in 1.98s ==============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `real-memory-multi-agent-2026-11-29` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

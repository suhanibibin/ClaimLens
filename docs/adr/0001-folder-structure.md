# ADR 0001: Folder structure

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

ClaimLens is a long-lived open-source project with a Python (FastAPI) backend and a React frontend in one repository. The structure must stay easy to navigate as rules, document types and contributors grow.

## Decision

1. **One repository** with `backend/` and `frontend/` side by side, plus `docs/`, `scripts/` and `samples/`.
2. **Backend grouped by feature**, with one folder per pipeline step (`ingest/`, `extract/`, `rules/`, `payable/`…), not by file type (all models in one place, all routes in another).
3. **Python `src/` layout:** application code lives in `backend/src/claimlens/`, so tests run against the installed package rather than whatever happens to be on the path.
4. **Tests mirror the source tree** (`backend/tests/rules/` ↔ `src/claimlens/rules/`).
5. **All design and process docs in `docs/`**, with decisions recorded as numbered ADRs in `docs/adr/`. The root holds only standard community files (README, LICENSE, NOTICE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY).

## Consequences

- New rules or document types go in a predictable place and don't touch unrelated folders.
- The backend must be installed (`pip install -e backend`) before running tests or the CLI.
- Links to the design docs use `docs/…` paths.

## References

- [FastAPI best practices (zhanymkanov)](https://github.com/zhanymkanov/fastapi-best-practices): organise by domain
- [PyPA: src layout vs flat layout](https://packaging.python.org/discussions/src-layout-vs-flat-layout/)

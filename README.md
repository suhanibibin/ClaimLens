# ClaimLens

ClaimLens checks a hospital insurance claim from end to end. It reads every claim document, finds where they disagree, and explains each mismatch with a citation to the exact document and page or policy clause.

> **Status:** early planning. No code yet. See the design documents below.

## Why

One hospital claim is spread across many documents from the hospital, pharmacy, lab, insurer and TPA. Patients and hospital billing teams often see deductions they cannot explain, and checking every line by hand is slow and error-prone.

## Who it is for

- Hospital insurance / billing desks
- TPA and insurer claim processors
- Patients and families checking a settlement

## How it works

1. **Extract:** Claude reads each document (bill, discharge summary, pharmacy invoice, lab reports, policy, pre-authorisation letter, settlement letter) and pulls out structured data, noting the page each value came from.
2. **Cross-check:** Deterministic Python rules compare the documents, e.g. days billed vs days stayed, bill vs authorised amount, medicines billed vs prescribed, room rent vs policy limit.
3. **Flag:** Every mismatch becomes a discrepancy with its rupee impact.
4. **Explain:** Claude writes a plain-language explanation of each discrepancy, citing the exact document and page or policy clause.
5. **Report:** A summary of billed, authorised, payable and paid amounts, and every discrepancy with its evidence.

**Key principle:** Claude reads and explains; Python rules decide. A discrepancy is only ever raised by a rule, so results are consistent, repeatable and traceable.

## Documents

- [Concept definition](docs/concept-definition.md): what ClaimLens is and why
- [Developer handoff (MVP)](docs/developer-handoff.md): architecture, data model, rules catalogue, roadmap
- [Workflow](docs/WORKFLOW.md): branches, pull requests and commit rules
- [Decision records](docs/adr/): why key choices were made

## Planned stack

Python (FastAPI) backend, React (Vite + TypeScript) frontend, Claude via the Anthropic API, Docker for local runs.

**Bring your own API key:** ClaimLens is free to use, but each person who runs it uses their own Anthropic API key and pays for their own usage.

## Disclaimer

ClaimLens is an assistant tool. It does not judge medical necessity or replace your insurer's decision. Verify with your insurer/TPA before acting.

## License

Licensed under the [Apache License 2.0](LICENSE). Copyright 2026 Suhani Salan.

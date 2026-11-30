# ClaimLens — Concept Definition

## Concept

ClaimLens checks a hospital insurance claim from end to end. It reads every claim document, finds where they disagree, and explains each mismatch with a citation to the exact document and page or policy clause.

## Problem

One hospital claim is spread across many documents from the hospital, pharmacy, lab, insurer and TPA. Patients and hospital billing teams often see deductions they cannot explain, and checking every line by hand is slow and error-prone.

## Who it is for

- Hospital insurance / billing desks
- TPA and insurer claim processors
- Patients and families checking a settlement

## Documents it reads

Hospital bill, discharge summary, pharmacy invoice, lab reports, insurance policy, TPA pre-authorisation letter, and insurer settlement letter.

## How it works

1. **Extract:** Claude reads each document and pulls out structured data (dates, amounts, line items, limits), noting the page each value came from.
2. **Cross-check:** Deterministic Python rules compare the documents, e.g. days billed vs days stayed, bill vs authorised amount, medicines billed vs prescribed, room rent vs policy limit.
3. **Flag:** Every mismatch becomes a discrepancy with its rupee impact.
4. **Explain:** Claude writes a plain-language explanation of each discrepancy, citing the exact document and page or policy clause.
5. **Report:** A summary report lists billed, authorised, payable and paid amounts, and every discrepancy with its evidence.

## Key principle

Claude reads and explains; Python rules decide. A discrepancy is only raised by a rule, so results are consistent, repeatable and traceable.

## Output

A summary report with the claim totals, a list of discrepancies sorted by amount, and a cited explanation for each.

## Out of scope (for now)

Judging medical necessity, fraud detection, and submitting claims or disputes on the user's behalf.

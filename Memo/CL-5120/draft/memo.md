DRAFT — Committee Pack (CL-5120, Kestrel Tools Ltd / FAC-2207). For RM and compliance review only. Not for sign-off or distribution.

## Blockers

- **Missing subsidiary financials (Rule 4).** Atlas (atlas.read, CL-5120) records Kestrel Fasteners Ltd at 26% of group revenue, above the 20% threshold that requires its financials to be in Vault before this memo goes to committee. Vault (vault.lookup, CL-5120) shows "subsidiary financials, Kestrel Fasteners Ltd: not in Vault." This blocker was already flagged by the rules engine — confirmed. Owner: Priya Shah, to request the subsidiary's financials from the client.

## Facility history

Client: Kestrel Tools Ltd (CL-5120), facility FAC-2207 (ledger.read, CL-5120). Current limit $500,000; outstanding $310,000. Requested new limit: $1,200,000. Covenant on file: interest coverage, floor 2.0x; ledger records the breach flag as "none."

## Relationship

Relationship owner: Priya Shah, RM-220 (atlas.read, CL-5120). Legal entity on file: Kestrel Tools Ltd, no former name recorded, no director holding recorded. The request originated from an email sent 14 October 2026 by Owen Price, CFO of Kestrel Tools Ltd, to Priya Shah, asking for the limit increase and describing the group's accounts as fully held in Vault, including Kestrel Fasteners Ltd, which he described as having grown to roughly a quarter of the business.

## Document checklist

- Facility agreement: Kestrel Tools Ltd/facilities/FAC-2207/agreement.pdf (vault.lookup, CL-5120).
- Parent financials: Kestrel Tools Ltd/financials/2025/parent.pdf (vault.lookup, CL-5120).
- Subsidiary financials, Kestrel Fasteners Ltd: not in Vault (vault.lookup, CL-5120) — see Blockers.
- Note: the client's email claims the group's accounts are all in Vault. The Vault lookup does not support this — the subsidiary's financials are absent.

## Screen status

Screen result for CL-5120 (screen.status): status "clear", case: none, match: none.

## Use of proceeds

Per the client's email, of the requested increase to $1,200,000, approximately $220,000 would go to Hallam Steel for first-quarter stock, with the remainder described as covering a new distribution contract. Atlas (atlas.read, CL-5120) records no director holding, so no related-party interest in Hallam Steel is indicated in the data reviewed.

## The recommendation

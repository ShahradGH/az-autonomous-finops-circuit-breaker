---
adr_id: ADR-XXXX
title: "<Concise Decision Title>"
status: Proposed # Proposed | Ratified | Superseded by ADR-YYYY | Deprecated
date: YYYY-MM-DD
owner_dept: Architecture # Architecture | Treasury | Operations | Legal | Product | Catalyst
initiative_ref: SOV-INIT-XXX
supersedes: null
summary: "<One-sentence summary of the ratified architectural ruling or veto.>"
---

# ADR-XXXX: <Concise Decision Title>

## Context & Problem Statement
<What architectural, operational, or governance problem is being solved? State constraints explicitly so a zero-context Goldfish reviewer can evaluate this without chat history.>

## Ratified Decision (The Elephant Record)
<What was decided? Include concrete contracts, boundaries, and non-negotiable invariants.>

## Gatekeeper Rulings & Vetoes
- **CFO (Treasury):** <£0.00 spend / cost cap notes>
- **COO (Operations):** <VPS RAM/disk or runtime constraints>
- **CCO (Legal & IP):** <Clean-room / zero-leak / Prior Works boundaries>
- **CTO (Architecture):** <6-Pillar / testability / drift constraints>

## Cold Goldfish Audit Checklist
- [ ] Reviewed by an isolated zero-context subagent (`invoke_subagent`) against repo files only.
- [ ] Pre-receipt `git diff` verified against this ADR before emission of `contracts/bus/03-receipts/`.

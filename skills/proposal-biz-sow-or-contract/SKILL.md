---
name: proposal-biz-sow-or-contract
category: legal
roles: [sales, consulting, agencies, owner]
complexity: intermediate
prerequisites: [Proposal.biz]
description: Draft a statement of work, MSA or NDA in Proposal.biz from an agreed scope or call notes, structure deliverables, milestones, payment terms or parties, and flag gaps for review. Use when someone asks for an SOW, contract, MSA, NDA or agreement.
tags: [proposal-biz, sow, contracts, nda, msa, legal]
version: "0.1.0"
metadata:
  visibility: public
---

# Proposal.biz SOW, MSA or NDA

Build a formal document from the agreed scope, and make the missing pieces visible before anyone relies on it.

---

## Prerequisites

Required tools: `initialize_chat`, `check_website`, `create_proposal`, `get_proposal_status`.
Optional: `search_past_work` to reuse an earlier SOW or agreement, `edit_proposal` for changes.

---

## What the user provides

- **Document type**: SOW, MSA, NDA (mutual or one-way) or other agreement.
- **Parties**: names of both sides. Ask if missing.
- **Scope**: services, deliverables, milestones, dates.
- **Fees and payment terms**: only as stated.
- **Special terms**: optional.

---

## Workflow

1. Call `initialize_chat` once if needed, then `check_website`.
2. If the user wants to base it on earlier work, call `search_past_work` with the client or document type.
3. Structure the content in Markdown. For an SOW: background, scope, deliverables, timeline, fees, assumptions, client responsibilities. For an NDA: parties, definition of confidential information, obligations, term, and governing law if given.
4. List gaps, such as a missing party name or payment date, and ask the user. Use a clear placeholder such as "[Governing law]" only if the user agrees.
5. Show the draft and get approval.
6. Call `create_proposal` with `renderType: "document"`. For longer formal documents, you may pass `headerFooter` with a page number.
7. Wait with `get_proposal_status`, then give the link.

---

## Do not

- Do not present the draft as legal advice. Say that a qualified person should review contracts before signing.
- Do not invent legal terms, dates or amounts.

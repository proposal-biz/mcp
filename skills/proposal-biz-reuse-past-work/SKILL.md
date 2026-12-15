---
name: proposal-biz-reuse-past-work
category: sales
roles: [sales, owner, agencies, consulting]
complexity: intermediate
prerequisites: [Proposal.biz]
description: Find an earlier Proposal.biz document or conversation for the same client, service or topic, reuse its scope, pricing and wording, and create a new document from it. Use when someone says "like the last proposal we did for..." or wants a renewal, upsell or repeat proposal.
tags: [proposal-biz, reuse, renewals, sales]
version: "0.1.0"
metadata:
  visibility: public
---

# Proposal.biz Reuse Past Work

Start from what already worked instead of a blank page.

---

## Prerequisites

Required tools: `search_past_work`, `create_proposal`, `get_proposal_status`.
Optional: `list_documents`, `open_proposal`, `initialize_chat`, `check_website`.

---

## Workflow

1. Call `search_past_work` with the client, topic or title the user named.
2. If several results match, list them and ask which one to reuse.
3. Open the chosen result by id if the search allows it, and note its scope, pricing and wording.
4. Ask what changes for the new document: client, dates, scope, prices. Keep old prices only if the user confirms them.
5. Call `initialize_chat` once if needed, then `check_website`.
6. Draft the new content in Markdown, show it, and get approval.
7. Call `create_proposal`, wait with `get_proposal_status`, and give the link.

---

## Do not

- Do not copy another client's confidential details into a new client's document. Check names and figures before creating.

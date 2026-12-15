---
name: proposal-biz-document-status
category: sales
roles: [sales, owner, ops]
complexity: basic
prerequisites: [Proposal.biz]
description: Find Proposal.biz documents and report their status, for example draft, sent or signed, as the workspace records it. Use when someone asks whether a document is ready, what state a proposal is in, or wants a list of recent documents.
tags: [proposal-biz, status, documents, tracking]
version: "0.1.0"
metadata:
  visibility: public
---

# Proposal.biz Document Status

Answer "is the Acme proposal ready?" or "what did we send last week?" from the workspace's own records.

---

## Prerequisites

Required tools: `list_documents`.
Optional: `get_proposal_status` for a document made or changed in this chat, `open_proposal` to show it, `search_past_work` to search by client or topic.

---

## Workflow

1. If the document was made in this chat and you have its `proposalId`, call `get_proposal_status`. If it is still writing or editing, call it again with `waitSeconds`.
2. Otherwise call `list_documents` with `query` set to the client or title. Add a `status` or render type filter if the user gave one.
3. If several documents match, list title, status and last updated time, and ask which one.
4. If none match, try `search_past_work` with the same words once, then say nothing was found.
5. Report the status exactly as returned. Do not infer that a client opened or signed a document unless the status says so.
6. If the user asks to see it, call `open_proposal` with the `proposalId`.

---

## Do not

- Do not change anything. This skill only reads.
- Members only see documents they created or collaborate on. If a document is missing, say that access may be the reason.

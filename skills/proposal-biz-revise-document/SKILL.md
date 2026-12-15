---
name: proposal-biz-revise-document
category: sales
roles: [sales, owner, agencies, consulting]
complexity: intermediate
prerequisites: [Proposal.biz]
description: Change an existing Proposal.biz document in place, such as rewriting a section, changing pricing, adding or reordering pages, or adjusting the theme, while keeping the same link. Use when someone asks to edit, shorten, update or restyle a proposal, quote or deck.
tags: [proposal-biz, edit, revisions, documents]
version: "0.1.0"
metadata:
  visibility: public
---

# Proposal.biz Revise a Document

Apply the change the user asked for to the same document, so the link they already shared stays the same.

---

## Prerequisites

Required tools: `edit_proposal`, `get_proposal_status`.
Optional: `get_proposal_outline` when the change refers to a page or slide, `list_documents` to find the document, `open_proposal` to show the result.

---

## Workflow

1. Identify the document. Use the `proposalId` from this chat, or find it with `list_documents`. If several match, ask.
2. Check it is ready with `get_proposal_status`. If it is still writing, wait.
3. If the user refers to a page or slide ("slide 5", "the pricing page"), call `get_proposal_outline` and pass the page numbers to `edit_proposal` as `pages`.
4. Restate the change in one sentence and confirm it if it removes content or changes prices.
5. Call `edit_proposal` with `proposalId` and `instruction` in plain words. Do not send Markdown for the whole document.
6. If it returns editing, call `get_proposal_status` until it is ready.
7. Report what changed, using the reply from Proposal.biz, and give the link.

---

## Do not

- Do not create a new document for a change. Use `edit_proposal`.
- Do not call `get_card_state` or `get_viewer`.

---
name: proposal-biz-proposal-from-brief
category: sales
roles: [sales, owner, consulting, agencies]
complexity: intermediate
prerequisites: [Proposal.biz]
description: Turn a deal brief, bullet points, an email thread or an RFP summary into a new branded Proposal.biz proposal, confirm the content with the user, then return the document link. Use when someone asks for a proposal, pitch or offer for a client.
tags: [proposal-biz, proposals, sales, documents]
version: "0.1.0"
metadata:
  visibility: public
---

# Proposal.biz Proposal From a Brief

Take what the user already has (a brief, notes, a thread) and turn it into a designed Proposal.biz proposal that they review before it goes to the client.

---

## Prerequisites

The Proposal.biz MCP server must be connected. Required tools: `initialize_chat`, `check_website`, `create_proposal`, `get_proposal_status`.
Optional: `search_past_work` to reuse an earlier proposal, `open_proposal` to show the result.
If the tools are missing, tell the user Proposal.biz is not connected and point them to https://www.proposal.biz/features/mcp-server-connect/.

---

## What the user provides

- **Client name**: required. Ask if it is missing.
- **What the client needs**: the problem, the solution or services, and the outcome.
- **Pricing**: optional. Use only prices the user gives or that come from earlier Proposal.biz work. Never invent prices.
- **Timeline and deliverables**: optional.
- **Format**: document by default. Use `renderType: "webpage"` for a proposal webpage or `"presentation"` for a deck, only if the user asks.

---

## Workflow

### Step 1: Start the chat once

If this is the first Proposal.biz request in the conversation, call `initialize_chat` once with a short paraphrase of the request. Leave out names, emails and URLs. Do not call it again in the same chat.

### Step 2: Check the workspace website

Call `check_website`. Continue whatever the status is. If the status is missing, do not ask for the website in chat. The `create_proposal` card lets the user add it or skip.

### Step 3: Collect the facts

Read the brief. List any missing required facts and ask for them in one message. If the user wants to reuse earlier work, call `search_past_work` with the client name or topic.

### Step 4: Draft and confirm

Write the proposal content as plain Markdown: headings, paragraphs, lists and tables. Show the outline or the draft to the user and ask for approval before you create the document.

### Step 5: Create the proposal

Call `create_proposal` with:
- `title`: for example "Proposal for <client>"
- `markdown`: the approved content as plain Markdown only. Do not send JSON, HTML or page objects.
- `brief`: what the conversation established about purpose, reader, tone and length. Do not repeat the content.
- `currency`: only if the document has prices and the currency is clear.
- `websiteUrl`: only if the user typed their own website in chat.

### Step 6: Wait until it is ready

If the result status is not ready, call `get_proposal_status` with the `proposalId`. Repeat while it is still writing.

### Step 7: Hand back the link

Give the user the document link and title. Remind them to check facts, pricing and scope in the Proposal.biz builder before they send it.

---

## Do not

- Do not call `get_card_state` or `get_viewer`. They are for the Proposal.biz card only.
- Do not use `create_proposal` to change an existing document. Use `edit_proposal`.

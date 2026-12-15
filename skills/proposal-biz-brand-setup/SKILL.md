---
name: proposal-biz-brand-setup
category: sales
roles: [owner, marketing, agencies]
complexity: basic
prerequisites: [Proposal.biz]
description: Make sure new Proposal.biz documents use the user's own brand by checking whether the workspace has their website, saving it when the user gives it, and applying a custom look only when the user asks for one. Use when someone asks for on-brand documents, or mentions their logo, colors or fonts.
tags: [proposal-biz, branding, website, theme]
version: "0.1.0"
metadata:
  visibility: public
---

# Proposal.biz Brand Setup

Proposal.biz takes the logo, colors, company details and service descriptions from the user's own website. This skill keeps that setup correct without nagging the user.

---

## Prerequisites

Required tools: `check_website`.
Optional: `set_website`, `create_proposal` (its `theme` and `websiteUrl` inputs), `account`.

---

## Workflow

1. Call `check_website` before drafting a new document.
2. If the workspace has a website, continue with the document.
3. If the user types their own website in chat, call `set_website` with `websiteUrl`. Use the user's own site, never a client's.
4. If the user declines in chat, call `set_website` with `skip: true`.
5. If a card asks for the website, let the card speak and wait. Do not send a separate chat message about it.
6. If the user asks for specific colors, fonts or a look for one document, pass them as `theme` to `create_proposal`. Otherwise omit `theme` so the workspace theme is used.
7. If the user asks what their plan allows, call `account`.

---

## Do not

- Do not invent colors the user did not ask for.
- Do not call `set_website` just to check. Use `check_website`.

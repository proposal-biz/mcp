---
name: proposal-biz-quote-from-notes
category: sales
roles: [sales, owner, agencies]
complexity: intermediate
prerequisites: [Proposal.biz]
description: Build a priced quote in Proposal.biz from call notes or a message, with line items, quantities, discounts and currency taken only from what the user gave, check the figures with the user, then create the quote. Use when someone wants a quote, estimate or price offer for a client.
tags: [proposal-biz, quotes, pricing, sales]
version: "0.1.0"
metadata:
  visibility: public
---

# Proposal.biz Quote From Call Notes

Turn "quote Acme for the website package, 10% off" into a Proposal.biz quote whose numbers match what the user said.

---

## Prerequisites

Required tools: `initialize_chat`, `check_website`, `create_proposal`, `get_proposal_status`.
Optional: `search_past_work` to find earlier quotes or price lists, `edit_proposal` to fix a figure after creation.

---

## What the user provides

- **Client name**: required.
- **Line items**: description, quantity and unit price for each. If a price is missing, ask. Never guess a price.
- **Discount, tax or fees**: only if the user states them.
- **Currency**: only if stated or clear from the notes.
- **Validity or payment terms**: optional.

---

## Workflow

1. Call `initialize_chat` once if this is the first Proposal.biz request in the chat.
2. Call `check_website`.
3. Pull the line items out of the notes into a table. Mark anything unclear.
4. Compute the subtotal, discount and total yourself and show the table to the user. Ask them to confirm the figures.
5. Call `create_proposal` with the confirmed Markdown table and a `brief` that says this is a short quote. Pass `currency` if it is known. Leave out `headerFooter` for a short quote.
6. Call `get_proposal_status` until the quote is ready.
7. Give the link. If a figure is wrong, call `edit_proposal` with a plain instruction, for example "Change the discount to 10%".

---

## Do not

- Do not add prices, taxes or discounts the user did not give.
- Do not send the quote to the client. This server has no send tool. The user sends it from Proposal.biz.

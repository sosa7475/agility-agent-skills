---
name: agility-agent-crm
description: Look up a customer by email, check recent interactions or maintain a contact in Agility Agent CRM. Use for customer records and follow-up history.
---

# Agility Agent CRM

Use the connected Agility Agent CRM tools. If unavailable, offer [setup](https://crm.agilityworkspace.com/) with Streamable HTTP at `https://agilityos.co/api/mcp/agility-contacts/mcp`. Sign in through the host's OAuth screen. Never ask for passwords or tokens in chat. Stop if consent includes unrelated workspace permissions.

## Workflow

1. Use `find_contact` with the smallest useful identifier. Distinguish no matches from an access error. If there are duplicates, ask which record to use.

2. Use `contact_touchpoints` on the confirmed contact ID. Summarize the latest relevant interaction and outstanding follow-up without reproducing private notes.

3. Before creating a contact check for an existing record. Change only the requested fields and verify with `get_contact`. Treat outreach, suppression and deletion as distinct actions requiring clear authorization.

If the connection lacks permission, explain the missing capability. Do not switch accounts or broaden access automatically.

## Read-only example

Find the contact for alex@example.com and summarize the last interaction.

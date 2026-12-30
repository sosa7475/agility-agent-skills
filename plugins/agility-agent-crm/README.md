# Agility Agent CRM

Find and update shared contacts, log customer meetings and track lifecycle stages across AI agents.

## Connect

Add `https://agilityos.co/api/mcp/agility-contacts/mcp` as a Streamable HTTP MCP server. Open the host's OAuth prompt, choose the intended workspace and review permissions. Start with read access. Enable writes only for requested changes.

## Try it

> Find the contact for alex@example.com and summarize the last interaction.

1. Use `find_contact` with the smallest useful identifier. Distinguish no matches from an access error. If there are duplicates, ask which record to use.

2. Use `contact_touchpoints` on the confirmed contact ID. Summarize the latest relevant interaction and outstanding follow-up without reproducing private notes.

3. Before creating a contact check for an existing record. Change only the requested fields and verify with `get_contact`. Treat outreach, suppression and deletion as distinct actions requiring clear authorization.

[Product and setup](https://crm.agilityworkspace.com/) · [Skill instructions](skills/agility-agent-crm/SKILL.md) · [Agility connections](https://agilityos.co/connect)

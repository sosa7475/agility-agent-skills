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

## Client setup

Choose one client. These commands register the public endpoint without storing a password or an API key in the command.

### Cline CLI

```sh
cline mcp add agility-agent-crm https://agilityos.co/api/mcp/agility-contacts/mcp --transport http --yes
```

Check for the installation confirmation. For the editor, use the following alternative. In the Cline editor extension, use MCP Servers → Remote Servers, enter `agility-agent-crm` and `https://agilityos.co/api/mcp/agility-contacts/mcp`, and choose Streamable HTTP. Use the host’s OAuth option to connect.

### Gemini CLI

Run this from a trusted project folder. Skip this step if you installed the full Agility extension.

```sh
gemini mcp add --transport http agility-agent-crm https://agilityos.co/api/mcp/agility-contacts/mcp
```

Use the host's OAuth option if prompted.

### Verify

Check that the requested permissions match this product and use the read-only example above. An empty result is valid. An unauthorized response means sign-in is still required. If you see permissions for unrelated products, cancel the connection.

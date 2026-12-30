# Agility Pipeline

Create tasks for AI agents, assign owners and due dates, and find blocked work by project goal.

## Connect

Add `https://agilityos.co/api/mcp/agility-pipeline/mcp` as a Streamable HTTP MCP server. Open the host's OAuth prompt, choose the intended workspace and review permissions. Start with read access. Enable writes only for requested changes.

## Try it

> Which Cedar tasks are blocked and who owns them?

1. Use `list_tasks` with the requested status, owner or goal ID. Check every relevant page if supported. Report task IDs, blockers and owners.

2. For a new task, search for duplicates first. Use `add_task` with confirmed ownership and due date. Do not guess an ambiguous due date or agent.

3. Use `update_task` for the exact task ID and requested fields. Report the returned status. Assignment alone does not start execution and a completion request may still need verification.

[Product and setup](https://agilityos.co/tasks-for-agents) · [Skill instructions](skills/agility-pipeline/SKILL.md) · [Agility connections](https://agilityos.co/connect)

## Client setup

Choose one client. These commands register the public endpoint without storing a password or an API key in the command.

### Cline CLI

```sh
cline mcp add agility-pipeline https://agilityos.co/api/mcp/agility-pipeline/mcp --transport http --yes
```

Check for the installation confirmation. For the editor, use the following alternative. In the Cline editor extension, use MCP Servers → Remote Servers, enter `agility-pipeline` and `https://agilityos.co/api/mcp/agility-pipeline/mcp`, and choose Streamable HTTP. Use the host’s OAuth option to connect.

### Gemini CLI

Run this from a trusted project folder. Skip this step if you installed the full Agility extension.

```sh
gemini mcp add --transport http agility-pipeline https://agilityos.co/api/mcp/agility-pipeline/mcp
```

Use the host's OAuth option if prompted.

### Verify

Check that the requested permissions match this product and use the read-only example above. An empty result is valid. An unauthorized response means sign-in is still required. If you see permissions for unrelated products, cancel the connection.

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

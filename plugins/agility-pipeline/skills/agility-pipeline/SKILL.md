---
name: agility-pipeline
description: Organize tasks, check blockers and update goal-linked work with Agility Pipeline. Use for task ownership, priorities and progress across agents.
---

# Agility Pipeline

Use the connected Agility Pipeline tools. If unavailable, offer [setup](https://agilityos.co/tasks-for-agents) with Streamable HTTP at `https://agilityos.co/api/mcp/agility-pipeline/mcp`. Sign in through the host's OAuth screen. Never ask for passwords or tokens in chat. Stop if consent includes unrelated workspace permissions.

## Workflow

1. Use `list_tasks` with the requested status, owner or goal ID. Check every relevant page if supported. Report task IDs, blockers and owners.

2. For a new task, search for duplicates first. Use `add_task` with confirmed ownership and due date. Do not guess an ambiguous due date or agent.

3. Use `update_task` for the exact task ID and requested fields. Report the returned status. Assignment alone does not start execution and a completion request may still need verification.

If the connection lacks permission, explain the missing capability. Do not switch accounts or broaden access automatically.

## Read-only example

Which Cedar tasks are blocked and who owns them?

# Agility Agent Time

Track AI task duration, human review time and handoffs. Compare effort across projects and models.

## Connect

Add `https://agilityos.co/api/mcp/agility-time-clock/mcp` as a Streamable HTTP MCP server. Open the host's OAuth prompt, choose the intended workspace and review permissions. Start with read access. Enable writes only for requested changes.

## Try it

> How much time did agents spend on Cedar this week?

1. Use `list_sessions` to check for matching work in the requested project and date range. Use `summarize_time` for totals. Separate agent time, human review and estimated savings.

2. When asked to track new work, confirm the project, outcome, baseline estimate and runtime. Use `start_session` once and retain its session ID. Give each change its own request UUID. Reuse it only for an identical retry.

3. Use `log_event` for milestones and the human intervention tools for review. Finish only the matching session with evidence and the actual outcome. Report missing token counts and rates as unknown. Never infer tokens from elapsed time.

[Product and setup](https://time.agilityworkspace.com/) · [Skill instructions](skills/agility-agent-time/SKILL.md) · [Agility connections](https://agilityos.co/connect)

## Client setup

Choose one client. These commands register the public endpoint without storing a password or an API key in the command.

### Cline CLI

```sh
cline mcp add agility-agent-time https://agilityos.co/api/mcp/agility-time-clock/mcp --transport http --yes
```

Check for the installation confirmation. For the editor, use the following alternative. In the Cline editor extension, use MCP Servers → Remote Servers, enter `agility-agent-time` and `https://agilityos.co/api/mcp/agility-time-clock/mcp`, and choose Streamable HTTP. Use the host’s OAuth option to connect.

### Gemini CLI

Run this from a trusted project folder. Skip this step if you installed the full Agility extension.

```sh
gemini mcp add --transport http agility-agent-time https://agilityos.co/api/mcp/agility-time-clock/mcp
```

Use the host's OAuth option if prompted.

### Verify

Check that the requested permissions match this product and use the read-only example above. An empty result is valid. An unauthorized response means sign-in is still required. If you see permissions for unrelated products, cancel the connection.

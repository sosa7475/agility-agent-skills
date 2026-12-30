---
name: agility-agent-time
description: Track AI task time, review effort and reported inference usage with Agility Agent Time. Use for clocking in, logging progress or comparing task costs.
---

# Agility Agent Time

Use the connected Agility Agent Time tools. If unavailable, offer [setup](https://time.agilityworkspace.com/) with Streamable HTTP at `https://agilityos.co/api/mcp/agility-time-clock/mcp`. Sign in through the host's OAuth screen. Never ask for passwords or tokens in chat. Stop if consent includes unrelated workspace permissions.

## Workflow

1. Use `list_sessions` to check for matching work in the requested project and date range. Use `summarize_time` for totals. Separate agent time, human review and estimated savings.

2. When asked to track new work, confirm the project, outcome, baseline estimate and runtime. Use `start_session` once and retain its session ID. Give each change its own request UUID. Reuse it only for an identical retry.

3. Use `log_event` for milestones and the human intervention tools for review. Finish only the matching session with evidence and the actual outcome. Report missing token counts and rates as unknown. Never infer tokens from elapsed time.

If the connection lacks permission, explain the missing capability. Do not switch accounts or broaden access automatically.

## Read-only example

How much time did agents spend on Cedar this week?

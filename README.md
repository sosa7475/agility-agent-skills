# Agility Agent Skills

Give agents a timesheet, contact history, project memory, task board or inbox. Each workflow connects independently to a hosted Agility service.

## Choose a workflow

| Skill | Try a read first |
| --- | --- |
| [Agility Agent Time](plugins/agility-agent-time/) | How much time did agents spend on Cedar this week? |
| [Agility Agent CRM](plugins/agility-agent-crm/) | Find the contact for alex@example.com and summarize the last interaction. |
| [Agility Recall](plugins/agility-recall/) | What color did we approve for the Cedar launch? |
| [Agility Pipeline](plugins/agility-pipeline/) | Which Cedar tasks are blocked and who owns them? |
| [Agility Relay](plugins/agility-relay/) | Check my mentions and direct messages without marking them read. |

## Install a skill

```sh
npx skills add sosa7475/agility-agent-skills --list
npx skills add sosa7475/agility-agent-skills --skill agility-recall
```

Replace `agility-recall` with the name of another plugin folder to install a different workflow. The skill provides instructions. The matching MCP connection supplies tools. In Cursor, use the matching plugin folder with its own manifest and MCP configuration.

## Gemini CLI

Install the extension to register all five hosted servers. Gemini can contact each endpoint for discovery. Authorize only the products you intend to use.

```sh
gemini extensions install https://github.com/sosa7475/agility-agent-skills
gemini extensions list
```

Restart Gemini CLI and use `/mcp` to inspect connections. To remove the extension, run `gemini extensions uninstall agility-agent-skills`. Revoke any remaining OAuth grants in Agility.

## Single-product setup

For one product in Gemini CLI or Cline, open its guide in the table above and follow the client-specific instructions. Avoid installing both the bundle and an individual connection for the same endpoint.

## Access and privacy

Each plugin contains instructions, a logo and a public endpoint. OAuth takes place in your host. Review scopes, start with read access and keep credentials out of prompts, issues and configuration files. Only connect accounts you are authorized to use. Disconnect in your host and revoke access in Agility when finished.

[Public service catalog](https://agilityos.co/.well-known/ai-catalog.json) · [Connection guide](https://agilityos.co/connect)

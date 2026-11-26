# Capgemini – MCP governance demo

| # | Topic | Where |
| --- | --- | --- |
| 1 | Allowed and denied MCP servers | [`.vscode/mcp.json`](.vscode/mcp.json) + [`policy/`](policy/mk_stellantis_enterprise_team.json) |
| 2 | Private MCP registry (v0.1, GitHub Pages) | [`docs/v0.1`](docs/v0.1) → https://micheliknechtel.github.io/capgemini-mcp-governance-demo/v0.1/servers |
| 3 | Runtime guardrails | `permissions` in [`policy/`](policy/mk_stellantis_enterprise_team.json); `.env` and `src/` are test targets |
| 4 | Restricting MCP in VS Code | [`mdm/`](mdm) |

Presenter guides: [EN](guides/presenter-guide-en.md) · [FR](guides/presenter-guide-fr.md) · [PT-BR](guides/presenter-guide-pt-br.md)

The live policy is `copilot/teams/mk_stellantis_enterprise_team.json` in `copilot-managed-settings/.github-private`; `policy/` holds a copy of it.
`.env` contains a fake value used only for the guardrail demo.

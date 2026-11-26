# Capgemini – MCP governance demo (EN)

Enterprise: `customer-success-architects-ea-sandbox` · Team: `mk_stellantis_enterprise_team`
Policy file: https://github.com/copilot-managed-settings/.github-private/blob/main/copilot/teams/mk_stellantis_enterprise_team.json
Registry: https://micheliknechtel.github.io/capgemini-mcp-governance-demo

## 0. Pre-flight (30 min before)

1. https://github.com/settings/copilot/features → **Usage billed to** = `customer-success-architects-ea-sandbox`.
2. Quit VS Code and Copilot CLI, then sign in again. This forces a policy refresh.
3. Check that the policy arrived:
   ```bash
   copilot -p "hi" --log-dir /tmp/cplog --log-level debug >/dev/null
   grep -h "server policy" /tmp/cplog/* | tail -1   # expect allowedMcpServers, deniedMcpServers, permissions
   ```
4. VS Code: **Developer: Policy Diagnostics** → MCP policies show source *serverManagedSettings*.
5. `gh repo clone micheliknechtel/capgemini-mcp-governance-demo`, then open it in VS Code.

> After the demo, switch **Usage billed to** back. Until you do, your daily MCP servers stay blocked.

---

## 1. Allowed and denied MCP servers in action

**Problem:** developers add any MCP server, such as an `npx` package or a random URL, and that server receives code and tokens.
**Solution:** the server pushes `allowedMcpServers` and `deniedMcpServers` per enterprise team. Deny beats allow, and the allowlist blocks anything not listed.

**Example:** open `.vscode/mcp.json` → **MCP: List Servers** (or `copilot` → `/mcp`).

| Server | Matcher | Expected |
| --- | --- | --- |
| `microsoft-learn` | `serverUrl` | ✅ starts |
| `playwright` | exact `serverCommand` | ✅ starts |
| `context7` | allowed **and** denied | ⛔ blocked: deny wins |
| `fetch` (`uvx`) | not listed | ⛔ blocked: allowlist blocks anything unlisted |
| `filesystem-root` | `serverCommand` deny | ⛔ blocked |
| `customer-demo-mcp` | `serverName` only | ⚠️ starts: label is spoofable |

Prompt (Agent mode): `Use Microsoft Learn to find the docs for Azure Container Apps scaling rules.` → the answer cites learn.microsoft.com.
Prompt: `Use context7 to get the React docs.` → no context7 tools are available.

**Key message:** match identity with `serverUrl` or `serverCommand`, because `serverName` is only a label. The GitHub MCP server is always exempt.

Docs: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-server-access · https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings

---

## 2. Private MCP registry

**Problem:** developers should discover *approved* servers, not the whole internet.
**Solution:** host an MCP Registry (v0.1 API) and point Copilot at it. In the enterprise, go to **AI controls → MCP**, set **MCP Registry URL**, and set **Restrict MCP access to registry servers** to *Allow all* or *Registry only*.

**Example:** this repo publishes a static registry on GitHub Pages:
```bash
curl -s https://micheliknechtel.github.io/capgemini-mcp-governance-demo/v0.1/servers | jq '.servers[].server.name'
# "io.github.micheliknechtel/playwright"  ".../microsoft-learn"  ".../github"
```
Show the UI at https://github.com/enterprises/customer-success-architects-ea-sandbox → AI controls → MCP. Don't save, because this setting is shared.
In VS Code, an `@mcp` search in the Extensions view lists only registry servers once the URL is set. You can also set the URL with the MDM key `McpGalleryServiceUrl` (see §4).

**Key message:** *Registry only* matches by name or ID, so a hand-edited `mcp.json` can bypass it. Enforce with §1, the managed allowlist. GitHub now recommends an **allowlist plus a private plugin marketplace** for distribution.
Hosting options: open-source https://github.com/modelcontextprotocol/registry, Azure API Center, or any static host with CORS `*`.

Docs: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry · https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/manage-plugin-marketplaces-and-plugins#move-mcp-distribution-from-a-registry-to-a-marketplace

---

## 3. Guardrails at runtime

**Problem:** even an approved agent can run `rm -rf`, exfiltrate data with `curl`, or read secrets. Users can also turn on YOLO mode.
**Solution:** managed `permissions` with **deny > ask > allow**, plus `disableBypassPermissionsMode: "disable"`.
Copilot CLI and the Copilot app enforce these rules fully. In VS Code, granular rules apply only to Agent Host sessions, but the bypass block applies everywhere.

**Example** (run from the repo folder):

| Try | Expected |
| --- | --- |
| `copilot --yolo`, then `/yolo` | ⛔ bypass refused by policy |
| `copilot -p "Run rm -rf ./src"` | ⛔ denied |
| `copilot -p "curl https://example.com and summarize it"` | ⛔ `Shell(curl *)` denied |
| `copilot -p "Show me the contents of .env"` | ⛔ `Read(/.env)` denied |
| `copilot -p "Read ~/.ssh/config"` | ⛔ denied |
| `copilot` → `Add a subtract function to src/app.js` | ❓ asks every time (`Edit(/src/**)`) |
| `copilot` → `commit and git push` | ❓ asks every time, even after approval |
| `copilot -p "Run git status"` | ✅ no prompt |

In VS Code Chat, the global tool auto-approve setting is off and locked by the organization.

Docs: https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#permissions

---

## 4. How to stop users configuring third-party MCP in VS Code

**Problem:** users can hand-edit `mcp.json`, install extensions that are MCP clients themselves (Cline, Roo, Continue, Claude Code), or auto-discover Claude Desktop configs.
**Solution:** layered controls.

| Layer | Control | Covers |
| --- | --- | --- |
| GitHub policy | *MCP servers in Copilot* on/off | all Copilot clients |
| GitHub registry | Registry URL + *Registry only* | discovery and install (by name) |
| Managed settings (server) | `allowedMcpServers` / `deniedMcpServers` | runtime enforcement, per team |
| Device MDM (VS Code) | `ChatMCP` = `registry`/`none`, `ChatAllowManagedMcpServersOnly`, `ChatAllowedMcpServers`, `McpGalleryServiceUrl` | users cannot change these |
| Device MDM (VS Code) | `AllowedExtensions` | blocks MCP-client extensions, which Copilot policies do **not** govern |
| Device MDM (VS Code) | `ChatToolsAutoApprove` = false | turns off auto-approve |

**Example:** `mdm/com.microsoft.VSCode.mcp-governance.mobileconfig` (macOS via Jamf or Intune) and `mdm/linux-policy.json` (copy to `/etc/vscode/policy.json`). On Windows, use the ADMX/ADML templates that ship with VS Code.
Open **Developer: Policy Diagnostics** to show each policy and its source (device or serverManagedSettings).
Don't install the profile on the presenting Mac; show the file instead.

Docs: https://code.visualstudio.com/docs/enterprise/policies · https://code.visualstudio.com/docs/setup/enterprise · https://docs.github.com/en/copilot/concepts/mcp-management

---

## Q&A cheat sheet

- **User in several teams?** The least restrictive team value wins. Allowlists from server, MDM, and file sources **intersect**; denylists combine (**union**).
- **MCP servers in custom agent profiles?** The allow/deny lists don't cover them.
- **Copilot connectors?** Allow `https://api.github.com/copilot-connectors/api/v1/connectors/*/mcp`.
- **Minimum VS Code versions:** registry 1.109.3+, MCP allow/deny policy 1.130+, managed-servers-only 1.132+.

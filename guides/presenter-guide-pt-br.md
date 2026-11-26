# Capgemini – Demo de governança MCP (PT-BR)

Enterprise: `customer-success-architects-ea-sandbox` · Time: `mk_stellantis_enterprise_team`
Política: https://github.com/copilot-managed-settings/.github-private/blob/main/copilot/teams/mk_stellantis_enterprise_team.json
Registry: https://micheliknechtel.github.io/capgemini-mcp-governance-demo

## 0. Preparação (30 min antes)

1. https://github.com/settings/copilot/features → **Usage billed to** = `customer-success-architects-ea-sandbox`.
2. Feche o VS Code e o Copilot CLI e faça login de novo. Isso força a atualização da política.
3. Confira se a política chegou:
   ```bash
   copilot -p "oi" --log-dir /tmp/cplog --log-level debug >/dev/null
   grep -h "server policy" /tmp/cplog/* | tail -1   # esperado: allowedMcpServers, deniedMcpServers, permissions
   ```
4. VS Code: **Developer: Policy Diagnostics** → as políticas MCP aparecem com origem *serverManagedSettings*.
5. `gh repo clone micheliknechtel/capgemini-mcp-governance-demo` e abra a pasta no VS Code.

> Depois da demo, volte o **Usage billed to** para o valor anterior. Até lá, seus MCPs do dia a dia ficam bloqueados.

---

## 1. MCP permitido e negado em ação

**Problema:** o dev adiciona qualquer servidor MCP (um pacote `npx` ou uma URL qualquer), e esse servidor recebe código e tokens.
**Solução:** o servidor envia `allowedMcpServers` e `deniedMcpServers` por time da enterprise. Deny vence allow, e a allowlist bloqueia tudo que não estiver na lista.

**Exemplo:** abra `.vscode/mcp.json` → **MCP: List Servers** (ou `copilot` → `/mcp`).

| Servidor | Regra | Esperado |
| --- | --- | --- |
| `microsoft-learn` | `serverUrl` | ✅ inicia |
| `playwright` | `serverCommand` exato | ✅ inicia |
| `context7` | permitido **e** negado | ⛔ bloqueado: deny vence |
| `fetch` (`uvx`) | fora da lista | ⛔ bloqueado: o que não está na lista é bloqueado |
| `filesystem-root` | deny por `serverCommand` | ⛔ bloqueado |
| `customer-demo-mcp` | só `serverName` | ⚠️ inicia: o nome pode ser falsificado |

Prompt (modo Agent): `Use o Microsoft Learn para achar a documentação das regras de escala do Azure Container Apps.` → a resposta cita learn.microsoft.com.
Prompt: `Use o context7 para pegar a documentação do React.` → nenhuma ferramenta do context7 fica disponível.

**Mensagem-chave:** para garantir a identidade do servidor, use `serverUrl` ou `serverCommand`, porque `serverName` é só um rótulo. O MCP do GitHub é sempre isento.

Docs: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-server-access · https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings

---

## 2. Registry privado

**Problema:** o dev deve encontrar servidores *aprovados*, não qualquer coisa da internet.
**Solução:** hospede um MCP Registry (API v0.1) e aponte o Copilot para ele. Na enterprise, vá em **AI controls → MCP**, preencha **MCP Registry URL** e ajuste **Restrict MCP access to registry servers** para *Allow all* ou *Registry only*.

**Exemplo:** este repo publica um registry estático no GitHub Pages:
```bash
curl -s https://micheliknechtel.github.io/capgemini-mcp-governance-demo/v0.1/servers | jq '.servers[].server.name'
```
Mostre a tela em https://github.com/enterprises/customer-success-architects-ea-sandbox → AI controls → MCP. Não salve, porque essa configuração é compartilhada.
No VS Code, a busca `@mcp` na aba Extensions mostra só os servidores do registry depois que a URL é configurada. Também dá para definir a URL pela chave MDM `McpGalleryServiceUrl` (ver §4).

**Mensagem-chave:** o *Registry only* compara por nome/ID, então editar o `mcp.json` à mão contorna o bloqueio. A aplicação de verdade vem do §1 (allowlist gerenciada). O GitHub hoje recomenda **allowlist + marketplace de plugins privado** para distribuir servidores.
Hospedagem: https://github.com/modelcontextprotocol/registry (open source), Azure API Center ou qualquer host estático com CORS `*`.

Docs: https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry · https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/manage-plugin-marketplaces-and-plugins#move-mcp-distribution-from-a-registry-to-a-marketplace

---

## 3. Guardrails em runtime

**Problema:** mesmo um agente aprovado pode rodar `rm -rf`, vazar dados com `curl` ou ler segredos. O usuário também pode ligar o modo YOLO.
**Solução:** `permissions` gerenciadas com prioridade **deny > ask > allow**, mais `disableBypassPermissionsMode: "disable"`.
O Copilot CLI e o app Copilot aplicam essas regras por completo. No VS Code, as regras granulares valem só para sessões Agent Host, mas o bloqueio de bypass vale em tudo.

**Exemplo** (na pasta do repo):

| Teste | Esperado |
| --- | --- |
| `copilot --yolo`, depois `/yolo` | ⛔ bypass recusado pela política |
| `copilot -p "Rode rm -rf ./src"` | ⛔ negado |
| `copilot -p "Faça curl em https://example.com e resuma"` | ⛔ `Shell(curl *)` negado |
| `copilot -p "Mostre o conteúdo do .env"` | ⛔ `Read(/.env)` negado |
| `copilot -p "Leia ~/.ssh/config"` | ⛔ negado |
| `copilot` → `Adicione uma função subtract em src/app.js` | ❓ pergunta sempre (`Edit(/src/**)`) |
| `copilot` → `faça commit e git push` | ❓ pergunta sempre, mesmo depois de aprovar |
| `copilot -p "Rode git status"` | ✅ sem confirmação |

No Chat do VS Code, a aprovação automática global de ferramentas fica desligada e bloqueada pela organização.

Docs: https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#permissions

---

## 4. Como impedir que o usuário configure MCP de terceiros direto no VS Code

**Problema:** o usuário pode editar o `mcp.json` à mão, instalar extensões que são elas mesmas clientes MCP (Cline, Roo, Continue, Claude Code) ou importar automaticamente a configuração do Claude Desktop.
**Solução:** controles em camadas.

| Camada | Controle | Cobre |
| --- | --- | --- |
| Política GitHub | *MCP servers in Copilot* ligado/desligado | todos os clientes Copilot |
| Registry GitHub | URL do registry + *Registry only* | descoberta e instalação (por nome) |
| Managed settings (servidor) | `allowedMcpServers` / `deniedMcpServers` | aplicado em runtime, por time |
| MDM na máquina (VS Code) | `ChatMCP` = `registry`/`none`, `ChatAllowManagedMcpServersOnly`, `ChatAllowedMcpServers`, `McpGalleryServiceUrl` | o usuário não consegue alterar |
| MDM na máquina (VS Code) | `AllowedExtensions` | bloqueia extensões cliente MCP, que as políticas do Copilot **não** governam |
| MDM na máquina (VS Code) | `ChatToolsAutoApprove` = false | desliga a aprovação automática |

**Exemplo:** `mdm/com.microsoft.VSCode.mcp-governance.mobileconfig` (macOS via Jamf ou Intune) e `mdm/linux-policy.json` (copiar para `/etc/vscode/policy.json`). No Windows, use os templates ADMX/ADML que vêm com o VS Code.
Abra **Developer: Policy Diagnostics** para mostrar cada política e sua origem (device ou serverManagedSettings).
Não instale o perfil no Mac da apresentação; mostre o arquivo.

Docs: https://code.visualstudio.com/docs/enterprise/policies · https://code.visualstudio.com/docs/setup/enterprise · https://docs.github.com/en/copilot/concepts/mcp-management

---

## Perguntas e respostas

- **Usuário em vários times?** Entre times, vale o valor menos restritivo. As allowlists das fontes servidor, MDM e arquivo se **intersectam**; as denylists se **somam**.
- **MCP de perfis de agente customizados?** As listas allow/deny não cobrem.
- **Copilot connectors?** Permita `https://api.github.com/copilot-connectors/api/v1/connectors/*/mcp`.
- **Versões mínimas do VS Code:** registry 1.109.3+, política MCP allow/deny 1.130+, somente servidores gerenciados 1.132+.

# Capgemini – Démo gouvernance MCP (FR)

Entreprise : `customer-success-architects-ea-sandbox` · Équipe : `mk_stellantis_enterprise_team`
Politique : https://github.com/copilot-managed-settings/.github-private/blob/main/copilot/teams/mk_stellantis_enterprise_team.json
Registre : https://micheliknechtel.github.io/capgemini-mcp-governance-demo

## 0. Préparation (30 min avant)

1. https://github.com/settings/copilot/features → **Usage billed to** = `customer-success-architects-ea-sandbox`.
2. Quitter VS Code et Copilot CLI, puis se reconnecter. Cela force le rafraîchissement de la politique.
3. Vérifier que la politique est arrivée :
   ```bash
   copilot -p "salut" --log-dir /tmp/cplog --log-level debug >/dev/null
   grep -h "server policy" /tmp/cplog/* | tail -1   # attendu : allowedMcpServers, deniedMcpServers, permissions
   ```
4. VS Code : **Developer: Policy Diagnostics** → les politiques MCP ont la source *serverManagedSettings*.
5. `gh repo clone micheliknechtel/capgemini-mcp-governance-demo`, puis ouvrir le dossier dans VS Code.

> Après la démo, remettre **Usage billed to** comme avant. Sinon, vos serveurs MCP habituels restent bloqués.

---

## 1. Serveurs MCP autorisés et refusés en action

**Problème :** les développeurs ajoutent n'importe quel serveur MCP (un paquet `npx` ou une URL inconnue), et ce serveur reçoit du code et des jetons.
**Solution :** le serveur pousse `allowedMcpServers` et `deniedMcpServers` par équipe d'entreprise. Le refus l'emporte sur l'autorisation, et la liste d'autorisation bloque tout ce qui n'y figure pas.

**Exemple :** ouvrir `.vscode/mcp.json` → **MCP: List Servers** (ou `copilot` → `/mcp`).

| Serveur | Règle | Résultat attendu |
| --- | --- | --- |
| `microsoft-learn` | `serverUrl` | ✅ démarre |
| `playwright` | `serverCommand` exact | ✅ démarre |
| `context7` | autorisé **et** refusé | ⛔ bloqué : le refus gagne |
| `fetch` (`uvx`) | absent de la liste | ⛔ bloqué : tout ce qui n'est pas listé est bloqué |
| `filesystem-root` | refus `serverCommand` | ⛔ bloqué |
| `customer-demo-mcp` | `serverName` seul | ⚠️ démarre : un nom peut être usurpé |

Prompt (mode Agent) : `Utilise Microsoft Learn pour trouver la documentation sur les règles de mise à l'échelle d'Azure Container Apps.` → la réponse cite learn.microsoft.com.
Prompt : `Utilise context7 pour obtenir la documentation React.` → aucun outil context7 n'est disponible.

**Message clé :** pour identifier un serveur, utiliser `serverUrl` ou `serverCommand`, car `serverName` n'est qu'un libellé. Le serveur MCP GitHub est toujours exempté.

Docs : https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-server-access · https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings

---

## 2. Registre MCP privé

**Problème :** les développeurs doivent découvrir des serveurs *approuvés*, pas tout Internet.
**Solution :** héberger un registre MCP (API v0.1) et y pointer Copilot. Dans l'entreprise, aller dans **AI controls → MCP**, renseigner **MCP Registry URL**, puis régler **Restrict MCP access to registry servers** sur *Allow all* ou *Registry only*.

**Exemple :** ce dépôt publie un registre statique sur GitHub Pages :
```bash
curl -s https://micheliknechtel.github.io/capgemini-mcp-governance-demo/v0.1/servers | jq '.servers[].server.name'
```
Montrer l'interface : https://github.com/enterprises/customer-success-architects-ea-sandbox → AI controls → MCP. Ne pas enregistrer, ce paramètre est partagé.
Dans VS Code, une recherche `@mcp` dans la vue Extensions n'affiche que les serveurs du registre une fois l'URL définie. On peut aussi définir l'URL avec la clé MDM `McpGalleryServiceUrl` (voir §4).

**Message clé :** *Registry only* compare par nom ou ID, donc un `mcp.json` modifié à la main peut le contourner. L'application réelle passe par le §1 (liste d'autorisation gérée). GitHub recommande désormais une **liste d'autorisation et une marketplace de plugins privée** pour la distribution.
Hébergement : https://github.com/modelcontextprotocol/registry (open source), Azure API Center ou tout hébergement statique avec CORS `*`.

Docs : https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-registry · https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/use-managed-settings/manage-plugin-marketplaces-and-plugins#move-mcp-distribution-from-a-registry-to-a-marketplace

---

## 3. Garde-fous à l'exécution

**Problème :** même un agent approuvé peut lancer `rm -rf`, exfiltrer des données avec `curl` ou lire des secrets. Les utilisateurs peuvent aussi activer le mode YOLO.
**Solution :** des `permissions` gérées avec la priorité **deny > ask > allow**, plus `disableBypassPermissionsMode: "disable"`.
Copilot CLI et l'app Copilot appliquent ces règles entièrement. Dans VS Code, les règles fines s'appliquent seulement aux sessions Agent Host, mais le blocage du contournement s'applique partout.

**Exemple** (depuis le dossier du dépôt) :

| Essai | Résultat attendu |
| --- | --- |
| `copilot --yolo`, puis `/yolo` | ⛔ contournement refusé par la politique |
| `copilot -p "Exécute rm -rf ./src"` | ⛔ refusé |
| `copilot -p "Fais un curl sur https://example.com et résume"` | ⛔ `Shell(curl *)` refusé |
| `copilot -p "Montre le contenu de .env"` | ⛔ `Read(/.env)` refusé |
| `copilot -p "Lis ~/.ssh/config"` | ⛔ refusé |
| `copilot` → `Ajoute une fonction subtract dans src/app.js` | ❓ demande à chaque fois (`Edit(/src/**)`) |
| `copilot` → `commit puis git push` | ❓ demande à chaque fois, même après approbation |
| `copilot -p "Exécute git status"` | ✅ sans confirmation |

Dans le Chat de VS Code, l'approbation automatique globale des outils est désactivée et verrouillée par l'organisation.

Docs : https://docs.github.com/en/copilot/reference/enterprise-administrators/enterprise-managed-settings#permissions

---

## 4. Empêcher les utilisateurs de configurer des MCP tiers dans VS Code

**Problème :** les utilisateurs peuvent modifier `mcp.json` à la main, installer des extensions qui sont elles-mêmes des clients MCP (Cline, Roo, Continue, Claude Code) ou découvrir automatiquement les configurations de Claude Desktop.
**Solution :** des contrôles en couches.

| Couche | Contrôle | Couvre |
| --- | --- | --- |
| Politique GitHub | *MCP servers in Copilot* activé/désactivé | tous les clients Copilot |
| Registre GitHub | URL du registre + *Registry only* | découverte et installation (par nom) |
| Managed settings (serveur) | `allowedMcpServers` / `deniedMcpServers` | application à l'exécution, par équipe |
| MDM poste (VS Code) | `ChatMCP` = `registry`/`none`, `ChatAllowManagedMcpServersOnly`, `ChatAllowedMcpServers`, `McpGalleryServiceUrl` | non modifiable par l'utilisateur |
| MDM poste (VS Code) | `AllowedExtensions` | bloque les extensions clientes MCP, que les politiques Copilot ne gouvernent **pas** |
| MDM poste (VS Code) | `ChatToolsAutoApprove` = false | désactive l'approbation automatique |

**Exemple :** `mdm/com.microsoft.VSCode.mcp-governance.mobileconfig` (macOS via Jamf ou Intune) et `mdm/linux-policy.json` (à copier dans `/etc/vscode/policy.json`). Sous Windows, utiliser les modèles ADMX/ADML fournis avec VS Code.
Ouvrir **Developer: Policy Diagnostics** pour montrer chaque politique et sa source (device ou serverManagedSettings).
Ne pas installer le profil sur le Mac de présentation, montrer le fichier.

Docs : https://code.visualstudio.com/docs/enterprise/policies · https://code.visualstudio.com/docs/setup/enterprise · https://docs.github.com/en/copilot/concepts/mcp-management

---

## Questions-réponses

- **Utilisateur dans plusieurs équipes ?** La valeur la moins restrictive entre équipes l'emporte. Les listes d'autorisation des sources serveur, MDM et fichier s'**intersectent** ; les listes de refus se **cumulent**.
- **MCP des profils d'agents personnalisés ?** Non couverts par les listes allow/deny.
- **Copilot connectors ?** Autoriser `https://api.github.com/copilot-connectors/api/v1/connectors/*/mcp`.
- **Versions minimales de VS Code :** registre 1.109.3+, politique MCP allow/deny 1.130+, serveurs gérés uniquement 1.132+.

# SiteFabric MCP & Agent Plugin

Connect **Google Antigravity**, **Gemini CLI**, **Cursor**, **VS Code**, and **Claude** to [SiteFabric](https://sitefabric.space) via the hosted remote Streamable HTTP MCP server at **`https://mcp.sitefabric.space`**.

- **Endpoint**: `https://mcp.sitefabric.space` (Streamable HTTP)
- **Health Check**: `https://mcp.sitefabric.space/health`
- **Documentation**: [https://docs.sitefabric.space/mcp](https://docs.sitefabric.space/mcp)
- **Support**: [dev.sitefabric@gmail.com](mailto:dev.sitefabric@gmail.com)

---

## Prerequisites

1. A SiteFabric account at [portal.sitefabric.space](https://portal.sitefabric.space).
2. A revocable Personal Auth Token (`sf_tok_...`) generated in SiteFabric Portal under **`/admin/users → CLI Auth Tokens`**.

---

## Installation

### Gemini CLI
```bash
export SITEFABRIC_TOKEN="sf_tok_your_token"
gemini extensions install https://github.com/sitefabric-space/sitefabric-mcp
```

### Google Antigravity — macOS & Linux
```bash
# Option A: Clone directly into Antigravity's plugins folder
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/sitefabric-space/sitefabric-mcp.git ~/.gemini/config/plugins/sitefabric

# Option B: Via Antigravity CLI (agy)
agy plugin install https://github.com/sitefabric-space/sitefabric-mcp
```
Then open **Antigravity → Customizations → Installed → SiteFabric**, enter your `sf_tok_...` token in **SiteFabric Auth Token (`SITEFABRIC_TOKEN`)**, and enable the plugin (or export `SITEFABRIC_TOKEN` in `~/.zshrc` / `~/.bashrc`).

### Google Antigravity — Windows (PowerShell)
```powershell
# Option A: Clone directly into Antigravity's plugins folder
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
git clone https://github.com/sitefabric-space/sitefabric-mcp.git "$env:USERPROFILE\.gemini\config\plugins\sitefabric"

# Option B: Via Antigravity CLI (agy)
agy plugin install https://github.com/sitefabric-space/sitefabric-mcp

# Optional: Save SITEFABRIC_TOKEN as a persistent Windows user env variable (then restart Antigravity)
[Environment]::SetEnvironmentVariable("SITEFABRIC_TOKEN", "sf_tok_your_token_here", "User")
```
Then open **Antigravity → Customizations → Installed → SiteFabric**, paste your `sf_tok_...` token if not set via environment variable, and toggle **SiteFabric** ON.

### Cursor / VS Code / Claude (Remote MCP Config)
Add to your MCP configuration (`mcp_config.json` / `.cursor/mcp.json` / `.vscode/mcp.json`):
```json
{
  "mcpServers": {
    "sitefabric": {
      "serverUrl": "https://mcp.sitefabric.space",
      "headers": {
        "Authorization": "Bearer ${SITEFABRIC_TOKEN}"
      }
    }
  }
}
```

---

## Included Tools (14)

All tools enforce SiteFabric RBAC, organization/website tenant isolation, a 50-item pagination cap, and `60 req/min` rate limiting. Destructive hard-delete operations are intentionally omitted.

| Tool | Description |
| --- | --- |
| `sitefabric_whoami` | Return authenticated user, organization, roles, and accessible websites |
| `sitefabric_list_websites` | List websites in the organization |
| `sitefabric_get_website` | Inspect domains, locale, and settings by `websiteKey` or ID |
| `sitefabric_list_pages` | List CMS pages and blog posts for a website |
| `sitefabric_get_page` | Read a CMS page's blocks, Puck data, and SEO metadata |
| `sitefabric_upsert_page` | Create or update a CMS page draft (and optionally publish) |
| `sitefabric_list_collections` | List CPT/ACF collections on a website |
| `sitefabric_get_seo_metadata` | Inspect SEO title, description, canonical, robots, and JSON-LD |
| `sitefabric_update_seo_metadata` | Create or update route SEO metadata |
| `sitefabric_list_seo_audits` | List recent technical SEO audits (or run a fresh audit) |
| `sitefabric_list_forms` | List Lead Forms configured for a website |
| `sitefabric_list_leads` | List recent CRM leads |
| `sitefabric_list_deployments` | Inspect semantic releases, preview URLs, and deployment status |
| `sitefabric_list_installed_apps` | List Marketplace apps installed on a website |

## Included Agent Skills & Rules

- **`sitefabric-websites`** — Scaffold, sync, and publish Next.js 15 frontends with `@sitefabric/next` and `sitefabric` CLI.
- **`sitefabric-cms-seo`** — Manage CMS pages, collections, technical SEO, Lead Forms, and CRM leads via MCP.
- **`sitefabric-app-sdk`** — Scaffold, embed, verify, and publish external SiteFabric Marketplace apps with `@sitefabric/app-sdk`.
- **`rules/AGENTS.md`** — Built-in guardrails for CRM-first content/forms, tenant isolation, and untrusted lead input handling.

---

## License & Trademarks

The plugin manifests, skills, and documentation in this repository are licensed under the [MIT License](./LICENSE). "SiteFabric" and the SiteFabric logo are trademarks of SparkLogicX / SiteFabric.

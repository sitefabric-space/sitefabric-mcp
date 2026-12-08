# SiteFabric Plugin for Google Antigravity & Gemini

Connect Google Antigravity, Gemini CLI, and any MCP-compatible AI agent to **SiteFabric** via the hosted remote MCP server at **`https://mcp.sitefabric.space`**.

## Capabilities

- **14 Remote MCP Tools** (`https://mcp.sitefabric.space`, Streamable HTTP):
  - Websites & Account: `sitefabric_whoami`, `sitefabric_list_websites`, `sitefabric_get_website`
  - CMS Pages & Collections: `sitefabric_list_pages`, `sitefabric_get_page`, `sitefabric_upsert_page`, `sitefabric_list_collections`
  - Technical SEO: `sitefabric_get_seo_metadata`, `sitefabric_update_seo_metadata`, `sitefabric_list_seo_audits`
  - Forms & CRM Leads: `sitefabric_list_forms`, `sitefabric_list_leads`
  - Deployments & Marketplace: `sitefabric_list_deployments`, `sitefabric_list_installed_apps`
- **3 Agent Skills**:
  - `sitefabric-websites` — Next.js 15 website scaffolding, syncing, and semantic publishing
  - `sitefabric-cms-seo` — CMS, collections, technical SEO, forms, and leads workflows
  - `sitefabric-app-sdk` — Building & publishing external Marketplace apps with `@sitefabric/app-sdk`
- **Built-in Guardrails (`rules/AGENTS.md`)** — Enforces CRM-first content/forms, tenant isolation, and prompt-injection safety on lead fields.

## Setup

1. Generate a personal SiteFabric Auth Token (`sf_tok_...`) in SiteFabric Portal under **`/admin/users → CLI Auth Tokens`**.
2. Export `SITEFABRIC_TOKEN=sf_tok_...` in your environment (or configure it in your client's MCP settings).
3. Enable the **SiteFabric** plugin in Google Antigravity or install via Gemini CLI.

## Documentation

Full documentation and tool schemas: [https://docs.sitefabric.space/mcp](https://docs.sitefabric.space/mcp)

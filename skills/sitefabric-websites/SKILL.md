---
name: sitefabric-websites
description: Scaffold, configure, sync, and publish multi-website Next.js 15 frontends connected to SiteFabric CRM using the sitefabric CLI and @sitefabric/next.
---

# SiteFabric Websites Workflow (`sitefabric` CLI + `@sitefabric/next`)

Use this skill when creating a new SiteFabric website, syncing routes/forms, or publishing a semantic release.

## 1. Authenticate the CLI

```bash
npm install -g sitefabric
sitefabric config add-authtoken sf_tok_...
# Or interactive browser login:
sitefabric login
```

## 2. Scaffold a Website Project

```bash
sitefabric create project "Acme Website" --domain www.acme.com
```

This registers or links the website in SiteFabric Portal, wires `@sitefabric/next` (`defineSiteFabric`, `PuckPageRenderer`, `SiteFabricForm`, auto `sitemap.xml` & `robots.txt`), and writes `sitefabric.json`.

## 3. Sync & Publish

```bash
# Sync local routes, sitemap.local.json, and forms to SiteFabric CRM
sitefabric sync

# Publish a semantic release (auto-increments patch, or pass --minor / --major / --release)
sitefabric publish
```

## 4. Inspect Deployments via MCP

Use `sitefabric_list_websites` and `sitefabric_list_deployments` to check active production releases, preview URLs (`https://<key>.mysf.space`), and custom domains.

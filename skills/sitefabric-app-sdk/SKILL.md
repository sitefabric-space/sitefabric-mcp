---
name: sitefabric-app-sdk
description: Scaffold, build, embed, verify, and publish standalone SiteFabric Marketplace apps using @sitefabric/app-sdk and the sitefabric create app CLI command.
---

# SiteFabric Marketplace Apps (`@sitefabric/app-sdk`)

Use this skill when building or modifying external SiteFabric Marketplace apps that embed inside SiteFabric CRM (`/{websiteKey}/apps/{appSlug}`).

## 1. One-Command App Scaffold

```bash
npx sitefabric create app "Booking Calendar" \
  --slug booking-calendar \
  --category scheduling \
  --port 3701 \
  --scopes leads_manage,public_cms_settings \
  --webhooks lead.created,app.uninstalled \
  --embed-url http://localhost:3701/embed \
  --webhook-url http://localhost:3701/api/webhooks/sitefabric
```

Or add the SDK to an existing Next.js / Node.js app:

```bash
npm install @sitefabric/app-sdk
```

## 2. Core SDK Primitives

- `createAppBridge()` (`@sitefabric/app-sdk/bridge`) — CRM iframe postMessage bridge (`getContext()`, `getTheme()`, `toast()`, `navigate()`, `resize()`).
- `verifyAppBridgeToken(token, clientSecret)` — Verifies 15-minute HS256 App Bridge JWTs using `sf_app_sec_...`.
- `verifyAppWebhook(rawBody, signature, signingSecret)` — Timing-safe HMAC-SHA256 verification for `X-SiteFabric-Signature`.
- `createAppClient({ apiBaseUrl, apiKey, apiSecret })` — Scoped SiteFabric API client.

## 3. Required Security Headers

Ensure `next.config.ts` sets `Content-Security-Policy: frame-ancestors` permitting `https://portal.sitefabric.space`, `https://partner.sitefabric.space`, and `http://localhost:3601 http://localhost:3604` in dev.

## 4. Validate & Publish

```bash
sitefabric app validate
sitefabric app deploy --app-id <appId> --changelog "Initial release"
```

Submit the release in `https://partner.sitefabric.space` for review in `https://manage.sitefabric.space`.

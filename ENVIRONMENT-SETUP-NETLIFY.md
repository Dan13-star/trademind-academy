# TradeMind Academy — Netlify Environment Setup

## Architecture

The product remains unchanged. Netlify serves a generated `netlify-dist/` directory containing:

- `/` — public TradeMind Academy website;
- `/app` — authenticated application shell;
- `/owner` — Owner Control Center shell;
- static assets and manifests.

All `/api/*` routes are handled by `netlify/functions/api.mjs`, which adapts the existing API handler without changing endpoint contracts. Persistent state uses **Netlify Blobs** with three keys: `users`, `sessions` and `audit`.

Netlify Blobs was selected because the current application already persists three JSON aggregates and needs a native Netlify-compatible durable store without exposing database credentials to the browser. For very high write concurrency, a relational database should eventually replace aggregate blobs with transactional tables; this package keeps the existing behavior and contracts intact.

## Deploy

1. Create or select a Netlify site.
2. Connect the repository or upload this package to a deploy-capable repository.
3. Set the build command to `npm run netlify:build`.
4. Set the publish directory to `netlify-dist`.
5. Set the Functions directory to `netlify/functions` (already declared in `netlify.toml`).
6. Use Node 22.
7. Deploy and verify `/`, `/app`, `/owner` and `/api/auth/me`.

The build does **not** use `dist/`. It creates `netlify-dist/` explicitly.

## Environment variables

### Server-only secrets

Configure these in Netlify Site configuration → Environment variables. Do not expose them through frontend code or `netlify-dist`:

```text
SESSION_SECRET=<long random value>
ADMIN_PRIVATE_KEY=<server-only admin readiness secret>
PAYMENT_API_KEY=<provider key only when a real provider is selected>
PAYMENT_WEBHOOK_SECRET=<provider webhook signing secret>
```

### Server configuration

```text
TM_BLOBS_STORE=trademind-data
OWNER_IDS=<comma-separated persisted user IDs, optional>
PUBLIC_ORIGIN=https://your-final-domain.example
NODE_VERSION=22
```

`ADMIN_PRIVATE_KEY`, payment keys and webhook secrets are never returned by the API. No real secret is included in this package.

### Public values

The following may be used by static metadata or deployment configuration, but do not put secrets in them:

```text
PUBLIC_ORIGIN=https://your-final-domain.example
NODE_VERSION=22
```

## Persistent storage and migration

Netlify Blobs stores:

- `users` — users, hashed passwords, TradeMind IDs, roles, plans and subscription fields;
- `sessions` — HttpOnly session records;
- `audit` — Owner/security/activity events.

Before the first production deployment, run the migration utility from an environment with Netlify Blobs credentials and the target site context:

```bash
npm install
npx netlify login
npx netlify link
node scripts/migrate-to-blobs.mjs
```

The migration reads local `data/users.json`, `data/sessions.json` and `data/audit.json` and writes only those three JSON values to the configured Blobs store. Test data should be reviewed before migration. Never commit the files containing production state.

The Function hydrates the current Blobs values into ephemeral `/tmp` files for the existing synchronous business logic, then persists the updated values at the end of the invocation. The local JSON files are not used as production storage.

## OWNER setup

1. Register the account through `/app`.
2. Obtain the server-generated TradeMind ID from the authenticated account response or User Center.
3. Mark the persisted user role as `OWNER` through a controlled migration/admin procedure, or include the user ID in the server-only `OWNER_IDS` variable.
4. Redeploy/retry the Function.
5. Open `/owner` and verify Overview, Users, Activity, Sessions, Membership, Payments and Health.

Never grant Owner access using frontend JavaScript, localStorage, an email comparison or a URL parameter.

## Authentication test

```bash
curl -i https://your-final-domain.example/api/auth/me
```

Then test through `/app`:

- register;
- login;
- refresh and confirm `/api/auth/me` remains authenticated;
- logout;
- confirm `/api/auth/me` returns unauthenticated.

The existing API routes remain:

```text
/api/auth/register
/api/auth/login
/api/auth/me
/api/auth/logout
/api/account/membership
/api/account/profile
/api/account/security
/api/account/password
/api/account/plan
/api/admin/status
/api/billing/catalog
/api/billing/checkout
/api/billing/webhook
```

## Owner and billing test

- USER → `/api/owner/overview` must return `403`.
- USER → `/api/account/plan` must return `403`.
- OWNER → Owner endpoints must return `200`.
- `/api/billing/catalog` must list the approved plans and payment methods.
- `/api/billing/checkout` must return `PAYMENT_PROVIDER_NOT_CONFIGURED` while no provider is configured.
- No frontend action may simulate a paid subscription.

Payment methods remain ready for Airtel Money RDC, USDT Ethereum/ERC-20, USDT BNB Smart Chain/BEP-20 and BTC Bitcoin, but no automatic activation occurs until a real provider, server-side verification and signed webhooks are configured.

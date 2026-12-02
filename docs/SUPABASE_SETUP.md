# Supabase setup and connection guide

Prepared against the repository and official Supabase documentation on **December 2, 2026**. Dashboard labels and plan terms can change; follow the current official pages linked below if the UI differs.

**Status:** implementation handoff, not an installed backend. This repository currently uses browser local storage. There are no Supabase migrations, credentials, account settings or connected database included yet. The agent's task is to implement and verify them after the greenhouse operator supplies project access.

## 1. Create a greenhouse-owned account and project

These steps are for the greenhouse operator, with their agent guiding them:

1. Open https://supabase.com/dashboard and sign in or create an account using an identity you control. GitHub sign-in is an option if offered. Enter credentials and complete verification in the service's own UI.
2. Create or select an organization that you control, then create a project named something like `butterfield-gardens-inventory`. If you already have a suitable project, tell the agent to inspect it before creating another.
3. Choose the Free plan if available and appropriate. Review current limits and terms in the dashboard. Do not accept paid upgrades or add a payment commitment without an explicit decision from the person paying.
4. Choose a strong database password and store it in your password manager. It is not the key used by the browser app and must not be committed or pasted into public issues.
5. Choose a region near the greenhouse staff and wait until the project is ready. Decide the greenhouse's actual operating time zone with the agent; this will define the shared Monday age boundary.
6. Find the **Project URL** and **publishable key** in the project's Connect dialog or API settings. Older projects may label the browser key `anon`. The project URL and publishable key are the frontend configuration; neither is a database password or a secret/service-role key.

The operator owns the Supabase project. If another developer needs dashboard access, use Supabase's project/organization membership controls with the access they need; do not share the owner's login. A GitHub collaborator invitation does not grant that dashboard access.

## 2. Give the agent the information it needs

| Information | Where it belongs |
| --- | --- |
| Project URL and publishable key | The app's public browser configuration, once access policies are in place |
| Greenhouse time zone and staff list | Private setup conversation/dashboard; store authorization in the database |
| Database password, secret/service-role key, personal access token | Private credential storage or an explicitly authorized secure admin connection; never public source, screenshots or issues |

If the agent supports a Supabase connector, you can authorize the intended project through that connector's normal flow. Otherwise it can generate migration files and guide you through running the reviewed SQL in Supabase's SQL Editor. Do not have an agent invent a private API route or request your credentials in public code to bypass missing access.

## 3. Agent: inspect and implement on a branch

Read [AGENTS.md](../AGENTS.md) before editing. Start from the latest `Website` branch and create a feature branch. Preserve the vanilla JavaScript app and working UI. The following files and function names are implementation targets, not features already shipped:

1. Add versioned SQL files under `supabase/migrations/` for schema, constraints, grants, RLS and transaction functions. Include exact apply/verification instructions in that folder's README. Keep fake seed data separate and optional.
2. Add a small data-access module, for example `assets/data.js`, and a browser config module, for example `assets/config.js`. Import a pinned Supabase JavaScript SDK version using a supported browser distribution, or vendor/build it with documented steps. No unpinned `latest` dependency in the deployed app.
3. Add a clear signed-out/signing-in/signed-in interface. Use Supabase email/password login initially; keep registration invite-only or require an explicit active staff membership before any data access. A hidden button is not authorization.
4. Replace local-only save/load and stock mutations with authenticated database operations. Keep the database authoritative, show failures, and refresh on reconnect/focus or after another staff member changes stock. Realtime updates are optional; consistent reads and safe writes are required.
5. Use server-side transaction functions for planting, direct sales, partial/full moves, order confirmation, and any supported reversal. A confirmed order must update all related rows in one transaction, not a series of independent browser requests.
6. Add `assets/config.js` and any other new browser files to `server.mjs`'s explicit serving allowlist. Keep URLs relative to support the GitHub Pages subpath.
7. Document required configuration, migration order, recovery/import and test results in the PR. Do not merge to the published branch until the operator requests deployment.

### Suggested data model

Names can be adjusted, but cover these responsibilities with real tables and constraints:

| Entity | Required purpose |
| --- | --- |
| `staff_members` | Auth user ID, active membership and authorized role; no self-promotion |
| `locations` | Greenhouse and bench/area names |
| `products` | Plant name, variety, plant type and pot/tray size |
| `batches` | Product, lot identity, planting week, location, nonnegative whole quantity, price and alert threshold |
| `orders` / `order_lines` | Order reference, staff actor, request ID, quantities, totals and status |
| `order_picks` | Immutable snapshots of chosen batches, locations, ages, quantities and prices |
| `inventory_events` | Actor, timestamp, operation, quantities and before/after references for audit/history |
| Shared settings | Greenhouse operating time zone and any server-managed numbering |

Use stable server IDs and server timestamps. Do not reuse the browser's `counter` as a concurrency-safe sequence. Prices should use exact decimal values or integer cents. Add foreign keys and uniqueness constraints appropriate to the chosen schema. Existing split inventory rows may share a lot label at different locations; preserve their shared planting week and provenance rather than making the lot label globally unique across position rows.

Store the planting week's Monday date or a validated ISO week representation and expose a stable mapping to the UI. Derive age/category from the shared greenhouse calendar. Match the current rules: 0–3 Young, 4–8 Ready, 9+ Old; oldest Ready stock first; Old only after staff opt-in; never automatically pick Young stock. `assets/core.js` is the reference for product matching and allocation, and its tests provide boundary fixtures.

### Permissions and transactions

- Enable RLS on every exposed table, alongside explicit least-privilege grants. Both anonymous visitors and signed-in non-staff must be unable to read or change greenhouse data.
- A trusted administrator establishes initial staff membership. Ordinary app users cannot insert/update their own membership or grant themselves a role. Database permissions must protect direct API calls as well as the UI.
- Prefer security-invoker functions where possible. If a transaction needs `SECURITY DEFINER`, explicitly check the authenticated caller and active staff membership, fix the function `search_path`, schema-qualify references, and restrict execute permissions. Do not accidentally leave a privileged function executable by `PUBLIC` or `anon`.
- For order confirmation, lock/re-read stock, combine duplicate lines, validate quantities and eligibility, recalculate prices/totals, and allocate in the existing order. Do not accept the browser's preview as authoritative.
- Stock decrements, order/pick records and activity commit together or roll back together. Use a consistent lock order and a unique idempotency/request key. A retry of the same logical request returns its recorded result instead of decrementing twice; reject reuse with different order contents.
- Replace the local whole-state Undo with an audited inverse transaction that respects intervening staff changes, or disable shared-mode Undo until that exists. Never write an old state snapshot over the whole database.

## 4. Configure staff authentication

1. In Supabase Authentication settings, enable the chosen email login method and prevent open registration from granting data access. Use named staff accounts instead of one shared password.
2. Set the Site URL to `https://cameronjohnboyle2-hub.github.io/glasshouse-inventory/`.
3. Add only the callback/recovery URLs actually implemented by the frontend. For a root-page handler this can be the exact hosted URL above; add `http://localhost:8080/` for local testing if that handler supports it. Keep production redirects specific. Do not add an `auth/callback` server route that GitHub Pages cannot serve.
4. Create/invite the initial authorized users through the dashboard or a secured admin path, and bootstrap their staff memberships. Confirm a staff login works and a random registered account has no access.
5. Test email verification, invitations and password recovery with the staff's actual delivery setup. Review Supabase's email delivery restrictions and configure SMTP if required; do not assume emails were delivered because a request returned success.

## 5. Configure the static frontend

The agent should create a module with public configuration resembling this, then import it from its data-access module:

```js
// Example only: this file is not implemented in the current prototype.
export const SUPABASE_URL = 'https://YOUR_PROJECT_REF.supabase.co';
export const SUPABASE_PUBLISHABLE_KEY = 'YOUR_PUBLISHABLE_KEY';
```

The values in a static website are visible to visitors. Only use the publishable key, with staff authorization enforced in the database. Never substitute a database password or secret/service-role key. A GitHub secret or `.env` entry does not automatically become runtime configuration on this no-build GitHub Pages site.

Make a missing configuration obvious. If an explicit demo mode remains, label it clearly and keep demo data separate. On a configured shared installation, a network or permission failure must show an error; it must not silently fall back to saving a local sale that coworkers cannot see.

## 6. Preserve existing inventory

Ask whether anyone entered real stock into the old prototype and which browser contains the authoritative inventory. Keep using that same origin/browser until the data is exported.

The current `glasshouse.inventory.v1` local-storage key contains schema version 2 data. It is separate on each origin/browser/device; it is not already in Supabase. Inventory CSV exports do not include a full restorable order/activity database.

Before cutover, implement a reviewed inventory/order JSON export and import or another complete, documented transfer. Export inventory data only, never auth session storage. Keep a private backup, preview counts and locations, map old IDs to new IDs, and make import idempotent. Never commit the real export to this public repository. Do not automatically upload the twelve sample batches or overwrite an existing database. Test with separate fake data first.

## 7. Acceptance checks before calling it connected

Run `npm test` and `npm run check`, and add database integration/RLS tests in an isolated project or local Supabase environment. Then verify the complete app using two separate browser sessions:

- A signed-out visitor and a signed-in non-staff account cannot read or write inventory, including direct API/RPC requests.
- An authorized staff member can log in, add a planting, change its planting week, sell plants, and move a partial batch. Data survives refresh and a new session.
- A second authorized staff session sees the same data and resulting stock changes. A change is never acknowledged as saved only to local storage.
- Weeks 0, 3, 4, 8 and 9, ISO year boundaries and the agreed greenhouse time zone produce the same categories in client and database.
- Order suggestions preserve product matching, oldest-Ready-first priority, old-stock opt-in and Young-stock exclusion. Duplicate lines do not allocate the same stock twice.
- Two staff sessions attempt orders competing for the last stock. Only valid fulfillment commits, quantities never become negative, and a retry does not create a second deduction.
- A shortage or failed request leaves stock, orders and activity consistent; the UI shows a recoverable error and fresh suggestions.
- Sale totals and pick snapshots are recorded once. Moves preserve planting provenance. Shared Undo is either safe under concurrency or visibly unavailable.
- Any real-data import is reviewed and counts reconcile. Demo data never appears unexpectedly in the real database.
- After approved deployment, the GitHub Pages URL loads all modules, staff login/recovery works at that exact subpath, and the repository contains no secrets or private exports.

Update the README's status only after these checks pass. Report which checks actually ran, any limits, and the migration/deployment commit. A working login or a table visible in the dashboard alone is not a completed shared-inventory connection.

## Official references

- [Supabase dashboard](https://supabase.com/dashboard)
- [Getting started](https://supabase.com/docs/guides/getting-started)
- [JavaScript client setup](https://supabase.com/docs/reference/javascript/initializing)
- [API keys](https://supabase.com/docs/guides/getting-started/api-keys)
- [Securing your data](https://supabase.com/docs/guides/database/secure-data)
- [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Password-based authentication](https://supabase.com/docs/guides/auth/passwords)
- [Auth redirect URLs](https://supabase.com/docs/guides/auth/redirect-urls)
- [Database functions and function privileges](https://supabase.com/docs/guides/database/functions)
- [Email/SMTP configuration](https://supabase.com/docs/guides/auth/auth-smtp)

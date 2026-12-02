# Agent instructions: Glasshouse

## Start here

Read [README.md](README.md), [the collaborator handoff](docs/START_HERE.md), and [the Supabase setup guide](docs/SUPABASE_SETUP.md). Inspect the current files and repository status before editing; these instructions describe the baseline, not a substitute for checking newer work.

- Repository: https://github.com/cameronjohnboyle2-hub/glasshouse-inventory
- Published branch: `Website` (case-sensitive), repository root.
- Live app: https://cameronjohnboyle2-hub.github.io/glasshouse-inventory/
- Stack: plain HTML, CSS, JavaScript ES modules; Node.js 20+ for local serving and tests.
- Users: approximately 3–4 greenhouse staff sharing inventory.
- Current state: working browser-local prototype. **Supabase has not been connected.** No account, schema, credentials, or shared database are provisioned by this handoff.

The next requested feature is shared inventory through a greenhouse-owned Supabase project, with staff login and safe database-backed planting, sales, moves, and orders. Preserve the existing interface and working features. Do not replace the app with a new framework or recreate its code from scratch.

## Development and publishing

```sh
git clone --branch Website https://github.com/cameronjohnboyle2-hub/glasshouse-inventory.git
cd glasshouse-inventory
git switch -c feat/supabase-integration
npm start
```

Open http://localhost:8080. There are no dependencies to install in the baseline.

- Work on a feature branch and open a pull request targeting `Website`. A push or merge to `Website` automatically publishes the live site; use the operator's deployment instruction to decide when to merge.
- Preserve `.nojekyll` and relative asset URLs so the app works under `/glasshouse-inventory/`, not just at a domain root.
- `server.mjs` serves an explicit allowlist. If you add a browser module or public configuration file, update that allowlist or local development will return 404 even if Pages serves the file.
- GitHub Pages is static hosting. A `.env` file is not automatically read or substituted there. Do not put server credentials in frontend code to get around this.
- Keep changes focused, preserve other contributors' edits, and update the README when setup or behavior changes.

## Source map

| File | Responsibility |
| --- | --- |
| `index.html` | App shell and navigation |
| `assets/app.css` | Responsive interface |
| `assets/app.js` | UI, forms, local state, order screens, activity and exports |
| `assets/core.js` | ISO weeks, maturity, matching, allocation, local fulfillment and migration |
| `server.mjs` | Local static server only; not a deployed application backend |
| `tests/core.test.js` | Calendar, allocation, fulfillment and migration tests |
| `tests/ui.test.js` | Controller smoke tests; not a real browser renderer |

## Preserve these rules

| Plant age | Category |
| --- | --- |
| 0–3 weeks | Young |
| 4–8 weeks inclusive | Ready |
| 9+ weeks | Old |

- Ages use ISO planting weeks starting Monday. Week 4 starts Ready; week 9 starts Old. Newly planted stock is Young. Derive age and category; do not store a category that becomes stale.
- The baseline uses each browser's local calendar. For shared data, choose one greenhouse time zone with the operator and use it consistently on the server and client. Do not infer the greenhouse's time zone from a developer's machine.
- Product matching uses plant name, variety, pot size and plant type. Different varieties or pot sizes cannot silently substitute for each other.
- Suggest the oldest Ready planting week first. Old stock is eligible only after explicit staff opt-in, after Ready stock; Young, invalid-week and future-week stock are excluded.
- Combine duplicate product lines before allocating. Suggestions do not reserve or deduct inventory. A shortage blocks complete fulfillment.
- Sales and moves cannot make quantities negative. Partial moves preserve the planting week and lot identity. A lot can appear at more than one location after splitting; the lot label is not a unique location-row ID.
- Fulfilled pick history retains the age, location, quantity and price at fulfillment time.

## Supabase implementation requirements

Follow `docs/SUPABASE_SETUP.md` for account setup and the implementation sequence. Build reversible code and migrations while waiting for account access; only request missing information that actually blocks the next step.

- The greenhouse operator should own the Supabase organization/project. GitHub edit access, Supabase project administration, and an app staff login are three separate permissions.
- Keep this repository public-safe. Never commit passwords, private staff information, access tokens, database connection strings, secret keys, or service-role keys. Use only the project URL and publishable key in browser configuration, paired with database authorization policies.
- Use Supabase Auth and an explicit staff membership check. Signing up for any account must not grant greenhouse access. Users cannot grant themselves staff status.
- Commit reproducible SQL migrations, explicit grants, Row Level Security policies and database tests. Do not disable RLS or use anonymous public writes to make the integration appear to work.
- Perform every stock-changing operation in a database transaction with the necessary locking and validation. Order confirmation must re-read stock, re-check maturity/eligibility and recompute allocation on the server. Do not trust quantities, prices, membership, or pick lists sent by the browser.
- Make order confirmation idempotent using a stable request ID. Retries must not deduct stock twice. Stock deductions, order lines, pick snapshots and activity must commit or roll back together.
- Replace the prototype's whole-state snapshot Undo before shared use. It would overwrite other staff members' changes. Use a validated inverse transaction/audited reversal, or disable Undo in shared mode until it is safe.
- Keep the database authoritative after connection. Surface loading/errors and refresh stale suggestions. A network failure must not silently save a successful-looking local-only sale.
- Do not automatically upload sample inventory or overwrite existing business data. Offer an explicit reviewed import from the browser with real inventory. The current CSV export is not a complete backup.

## Validation and completion

For executable code changes, run:

```sh
npm test
npm run check
```

The baseline had 23 passing automated tests. Extend meaningful tests for new behavior; keep calendar and matching behavior covered. Test database permissions and concurrent fulfillment against an isolated project or local Supabase before using real inventory. Use the end-to-end checklist in the setup guide. Documentation-only changes need link/content validation rather than new implementation-mirroring tests.

Report what changed, tests actually run, live database/deployment status, and any account step the human still needs to complete. Do not claim shared inventory is connected based only on a configuration example or a migration file.

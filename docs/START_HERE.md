# Start here: collaborator and agent handoff

**App:** https://cameronjohnboyle2-hub.github.io/glasshouse-inventory/  
**Code:** https://github.com/cameronjohnboyle2-hub/glasshouse-inventory

## Your first steps

1. Accept the GitHub collaborator invitation sent to your email while signed into the GitHub account you want to use. If it does not appear, check GitHub notifications and spam, or ask the repository owner to resend it. Accepting enables editing this repository; it does not transfer repository ownership.
2. Open this repository in your coding agent or local editor. If the agent needs access to push changes, connect its GitHub integration as **your** GitHub account. Do not send it someone else's password or access token in a chat.
3. Have the agent read the root [AGENTS.md](../AGENTS.md) and [Supabase setup guide](SUPABASE_SETUP.md).
4. Keep the existing app. The immediate next task is connecting a shared database and staff login, not rebuilding the website.

## What already works

The prototype tracks planting batches and locations, automatically calculates Young/Ready/Old age categories, records direct sales and moves, and suggests which batches to take for incoming orders. It flags shortages, supports reviewed use of Old stock, exports inventory and pick-list CSVs, and keeps an activity/order history.

**It currently saves only in each browser.** A second device will not share that inventory. No Supabase project has been created or connected as part of this handoff. Keep using sample data until shared data, permissions and concurrent stock changes are tested.

## Copy this into your coding agent

```text
Help me continue this existing greenhouse inventory app:
https://github.com/cameronjohnboyle2-hub/glasshouse-inventory

Read AGENTS.md, README.md, and docs/SUPABASE_SETUP.md first, then inspect the
latest Website branch. Preserve the existing UI and age/picking behavior.

Help me create or select a Supabase project that I own, and implement the
connection: staff login and authorization, shared inventory, sales, moves,
orders and activity. Work on a feature branch and open a PR into Website.
Prepare code, migrations and tests while any account steps are pending.

Walk me through only the account, email verification, password entry, billing
or terms steps that require me. Never put passwords or secret/service-role
keys in this public repo. Browser config may contain only the public project
URL and publishable key, with database access policies in place.

Use database transactions for stock changes and order confirmation. Preserve
existing real inventory through a reviewed import, never by automatically
uploading demo data. Test two staff sessions and a competing order before
calling it connected. Tell me what works, what was tested, and what remains.
```

## Where the important instructions are

| File | Read it for |
| --- | --- |
| [AGENTS.md](../AGENTS.md) | Architecture, development workflow, business rules and agent requirements |
| [SUPABASE_SETUP.md](SUPABASE_SETUP.md) | Account creation, project settings, implementation tasks and acceptance checks |
| [README.md](../README.md) | Local commands, current features and existing prototype behavior |

GitHub collaboration does not automatically grant Supabase administration or app staff access. Those are set up separately in the Supabase guide.

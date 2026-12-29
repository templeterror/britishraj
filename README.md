# Heirloom

**Helps wealth advisors spot where parents' financial plans and their heirs' goals don't line up, before the inheritance happens.**

🏆 1st place, Daytona track, SF Tech Week (October 2026). Built in 12 hours by a team of three.

![Knowledge graph of a made-up family, linking people, documents, assets and decisions](docs/knowledge-graph.png)

*The advisor's knowledge graph, using the built-in demo family. All people and amounts are made up.*

## What it does

Advisors often lose the next generation as clients because the heirs were never part of the conversation. Heirloom gives each person their own view:

- **Advisor:** sees the family's assets, documents and past decisions as one graph, with flags where something conflicts.
- **Parent:** decides which decisions and explanations the family can see.
- **Heir:** sets private goals and chooses whether to share them with the advisor.

Three AI agents handle the goals: one interviews the heir, one explains how the goal fits the family's finances, and one drafts an alert for the advisor. The checks themselves are ordinary code, not the AI.

## Built with

Next.js · FastAPI · Supabase (Postgres) · Neo4j · Clerk · Plaid Sandbox · Bright Data

## Team

- [@kunjalp](https://github.com/kunjalp): sign-in, roles and separate firm accounts, the Supabase database setup, the role dashboards and the design system
- [@templeterror](https://github.com/templeterror): the AI agents and the market data pipeline
- [@SpurtiNimbali](https://github.com/SpurtiNimbali): the Relay backend and the advisor, parent and heir screens

## Setup

Next.js frontend, FastAPI backend. Clerk is the sign-in system. Supabase trusts Clerk session tokens, so database access follows the signed-in user.

### Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:3000.

Both developers share one Clerk **development** instance and one Supabase project. That keeps users and data the same on both machines. Production keys stay out of local env files.

### First time on a machine

1. Get the shared development values from the team password manager.
2. Run `./scripts/setup-env.sh`. This creates `frontend/.env.local` and `backend/.env` if they are not there yet. It will not overwrite a file you already filled in.
3. Paste the values into those two files. The placeholders say where each one comes from.
4. Run `./scripts/check-env.sh`.

`frontend/.env` is committed and only holds non-secret defaults (local API URL and Clerk route paths). Anything secret is gitignored.

### One-time project setup

Do this once for the shared project, not once per developer.

1. In the [Clerk Dashboard](https://dashboard.clerk.com), open the development instance and activate the [Supabase integration](https://clerk.com/docs/guides/development/integrations/databases/supabase). Copy the Clerk domain into `CLERK_DOMAIN`.
2. In the Supabase Dashboard, add Clerk under Authentication → Sign In / Providers → Third-party auth, and paste that same domain.
3. Copy the Clerk publishable and secret keys, the Supabase project URL, the publishable key, and the secret key into the password manager.

The Supabase secret key bypasses row level security. It belongs in `backend/.env` only.

### When a new variable is added

Add it to the example file and to `scripts/check-env.sh` in the same change. The other developer pulls, copies the new line into their local file, and re-runs the check.

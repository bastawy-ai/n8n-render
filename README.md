# n8n (community edition) on Render, free plan

Real n8n, running on Render's free web service, with the database on Neon's free Postgres.
Deployed from `render.yaml` as a Render Blueprint.

## What lives where
- **Render** runs the official `n8nio/n8n` Docker image (free plan, Frankfurt).
- **Neon** (project `my-neon-project`, branch `production`) holds all workflows, credentials and executions.
  Neon's free plan does not expire; Render's free Postgres does (30 days), which is why it is not used.
- **GitHub Actions** (`.github/workflows/keep-alive.yml`) pings the service every 10 minutes so the free instance does not sleep.

## Free-plan limits worth knowing
- The service sleeps after 15 minutes without traffic and takes about a minute to wake.
- 512 MB RAM, shared CPU. Heavy workflows will be slow.
- 750 instance hours per month per workspace: one service awake around the clock fits, a second one does not.
- Scheduled GitHub runs can be delayed, and GitHub disables scheduled workflows after 60 days with no repo activity. A commit or a manual run turns it back on.

## Changing things
- The service URL is stored in the repo variable `N8N_URL` (Settings > Secrets and variables > Actions > Variables).
- `render.yaml` is the source of truth for the service. Editing it and pushing triggers a Render Blueprint sync.
- The database password is not in this repo: it is set in the Render dashboard (`sync: false`).

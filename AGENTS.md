# yshstob agent instructions

Global rules live in `/home/nas-agent/AGENTS.md` and `/home/nas-agent/workspaces/AGENTS.md`. This file holds project facts only.

## Goal

URL shortener with playful roasts as part of the experience. See `README.md`.

## Stack

- Frontend: React 18, TypeScript, Vite (`frontend/`).
- Backend: Cloudflare Workers (`backend/redirect-worker/`, `backend/analytics-worker/`).

## Layout

- `frontend/` — web UI
- `backend/redirect-worker/`, `backend/analytics-worker/`
- `PLAN.md`, `DECISIONS.md`

## Verification

See `README.md` for dev and deploy commands per package.

## Constraints

- Branch from `develop`; PRs target `develop`.
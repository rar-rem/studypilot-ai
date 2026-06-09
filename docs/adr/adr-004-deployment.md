# ADR-004 — Deployment: Railway

**Date:** June 2026  
**Status:** Accepted  

---

## Context

StudyPilot AI needs a hosting platform that can run the FastAPI backend,
serve the React frontend, host a PostgreSQL database, and run a Redis
instance — ideally with a free or low-cost tier suitable for a portfolio
project. We evaluated Railway, Render, AWS, and Vercel + Supabase.

---

## Options Considered

### Option A — Railway
- Deploys directly from a GitHub repo with zero config
- Supports Python, Node, PostgreSQL, and Redis natively
- Free tier sufficient for a portfolio project
- Single platform for all services — simpler to manage
- Automatic deploys on push to main via GitHub integration
- Good developer experience and dashboard

### Option B — Render
- Very similar to Railway in features and pricing
- Also deploys from GitHub with zero config
- Free tier spins down after inactivity (slow cold starts)
- Solid alternative — either would work

### Option C — AWS (EC2 / RDS / ElastiCache)
- Maximum control and scalability
- Significantly more complex to configure (VPC, security groups, IAM)
- Costs money from day one without careful free-tier management
- Overkill for a portfolio project — complexity without added benefit
- Better as a v2 migration story ("migrated to AWS as usage grew")

### Option D — Vercel (frontend) + Supabase (backend + DB)
- Vercel is excellent for React frontends
- Supabase provides PostgreSQL + Auth out of the box
- Splits the stack across two platforms — more complexity
- Less control over the backend layer
- Using a BaaS like Supabase hides backend engineering, which is something
  we want to demonstrate in this portfolio project

---

## Decision

**Railway.**

Railway provides everything we need on a single platform with minimal
configuration. Deploying a real production application from a GitHub repo
with automatic deployments, environment variable management, and managed
PostgreSQL demonstrates practical DevOps skills without unnecessary
complexity. The free tier is sufficient for portfolio purposes, and
migration to AWS is a natural v2 story if the project grows.

---

## Consequences

- Each service (API, frontend, PostgreSQL, Redis) is a separate Railway service
- Environment variables are managed in the Railway dashboard
- Automatic deployments trigger on every push to main
- A `railway.toml` config file is added to the repo in Phase 5
- Custom domain can be added for free via Railway's domain settings
- Logs and metrics are available in the Railway dashboard
# ADR-002 — Backend Framework: FastAPI

**Date:** June 2026  
**Status:** Accepted  

---

## Context

The backend needs to expose a REST API, handle file uploads, manage
authentication, interact with a database, and dispatch background jobs for
AI processing. We evaluated three Python frameworks: FastAPI, Django REST
Framework, and Flask.

---

## Options Considered

### Option A — FastAPI
- Modern, async-first Python framework
- Automatic OpenAPI (Swagger) docs generated from code — great for
  portfolio demonstrations
- Pydantic integration gives strong request/response validation out of the box
- Type hints throughout make the codebase easier to read and maintain
- High performance due to async support (Starlette + Uvicorn)
- Growing rapidly in industry adoption

### Option B — Django REST Framework (DRF)
- Mature, batteries-included framework
- Higher learning curve, more boilerplate
- Synchronous by default — less suitable for async AI API calls
- Better suited for large teams and complex admin-heavy applications
- Overkill for a focused API like StudyPilot

### Option C — Flask
- Lightweight and flexible
- Lacks built-in validation, async support, and auto-documentation
- Requires many third-party packages to match FastAPI's built-in features
- Results in more boilerplate for the same output

---

## Decision

**FastAPI.**

FastAPI gives us automatic API documentation, strong type safety via Pydantic,
and async support that pairs well with making external calls to the Anthropic
API. The auto-generated Swagger UI at `/docs` is also a strong portfolio
talking point — interviewers can explore the API without any setup.

---

## Consequences

- All route handlers use Python type hints and Pydantic schemas
- API documentation is available automatically at `/docs` and `/redoc`
- Background tasks use FastAPI's `BackgroundTasks` for simple jobs and
  BullMQ via Redis for heavier AI generation jobs
- The app is served with Uvicorn in development and production
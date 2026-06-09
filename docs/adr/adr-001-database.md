# ADR-001 — Database: PostgreSQL

**Date:** June 2026  
**Status:** Accepted  

---

## Context

StudyPilot AI needs a database to store users, uploaded documents, generated
flashcard decks, quizzes, quiz attempts, summaries, and study sessions.
The data is relational in nature — users own documents, documents have
flashcard decks, quizzes have questions, and so on. We evaluated three options:
PostgreSQL, MongoDB, and SQLite.

---

## Options Considered

### Option A — PostgreSQL
- Fully relational, ACID-compliant
- Excellent support for joins, foreign keys, and transactions
- Industry standard for production web applications
- Strong support in Python via SQLAlchemy
- Managed hosting available on Railway (free tier)

### Option B — MongoDB
- Document-oriented, schema-flexible
- Good for unstructured or rapidly changing data
- Our data model is well-defined and relational — MongoDB's flexibility
  offers no real benefit here and removes the safety of schema enforcement
- Joins are awkward and must be done at the application level

### Option C — SQLite
- Zero-config, file-based
- Fine for local development but not suitable for production
- No concurrent write support — would break under any real load
- Not available as a managed cloud service

---

## Decision

**PostgreSQL.**

Our data is inherently relational. Foreign keys, joins, and transactions are
core to how the app works — users own documents, documents have decks, decks
have cards. PostgreSQL handles all of this natively and safely. It is the
industry standard for this type of application and signals strong engineering
judgement to anyone reviewing the project.

---

## Consequences

- We use SQLAlchemy as the ORM and Alembic for migrations
- Local development requires a running PostgreSQL instance (via Docker)
- Production database is hosted on Railway's managed PostgreSQL service
- Schema changes are tracked as migration files in version control
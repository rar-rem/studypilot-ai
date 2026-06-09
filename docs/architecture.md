# StudyPilot AI — System Architecture

**Version:** 1.0  
**Last updated:** June 2026  

---

## 1. High-Level Overview

```
+---------------------------------------------------------------+
|                         CLIENT                                |
|              React 18 + TypeScript + Tailwind                 |
|                     Hosted on Railway                         |
+------------------------------+--------------------------------+
                               |
                          HTTPS REST API
                               |
                               v
+---------------------------------------------------------------+
|                        API SERVER                             |
|                   FastAPI (Python 3.11)                       |
|                     Hosted on Railway                         |
|                                                               |
|   +--------------+  +----------------+  +-----------------+  |
|   |  Auth Router |  | Documents      |  | AI Features     |  |
|   |              |  | Router         |  | Router          |  |
|   +--------------+  +----------------+  +-----------------+  |
|                              |                   |            |
|                              v                   v            |
|   +-------------------------+---+   +---------------------+  |
|   |      SQLAlchemy ORM         |   |  Background Queue   |  |
|   +-------------+---------------+   |  Redis + BullMQ     |  |
|                 |                   +----------+----------+  |
+-----------------|----------------------------------|---------+
                  |                                 |
       +----------v----------+          +-----------v----------+
       |    PostgreSQL 15     |          |  Anthropic Claude    |
       |    (Railway)         |          |  API                 |
       +----------+----------+          +----------------------+
                  |
       +----------v----------+
       |   Cloudflare R2      |
       |   (File Storage)     |
       +---------------------+
```
---

## 2. Component Breakdown

### Frontend (React + TypeScript)
- Single-page application built with React 18
- TypeScript for type safety across the entire codebase
- Tailwind CSS for styling
- React Query for server state management and caching
- Zustand for client-side state (auth, UI state)
- Axios for HTTP requests with interceptors for JWT refresh
- Hosted as a static build on Railway

### API Server (FastAPI)
- Python 3.11 with FastAPI framework
- Pydantic models for request/response validation
- SQLAlchemy for database ORM
- Alembic for database migrations
- Python-jose for JWT handling
- Bcrypt for password hashing
- Boto3 for S3-compatible file uploads to Cloudflare R2
- Background tasks dispatched to Redis queue

### Database (PostgreSQL)
- Primary data store for all application data
- Stores users, documents, flashcard decks, quiz attempts, sessions
- Hosted on Railway (managed PostgreSQL)
- Migrations managed with Alembic

### File Storage (Cloudflare R2)
- S3-compatible object storage for uploaded files
- Free tier covers significant storage and bandwidth
- Files are uploaded directly from the API server
- Signed URLs used for secure file access

### Background Queue (Redis + BullMQ)
- AI generation jobs are processed asynchronously
- Prevents long HTTP timeouts during AI processing
- Redis hosted on Railway
- Workers run as a separate process alongside the API

### AI Layer (Anthropic Claude API)
- Claude used for flashcard generation, quiz generation, and summarisation
- Separate prompt templates for each task
- Streaming responses used where appropriate
- Rate limiting and retry logic built into the service layer

---

## 3. Database Schema (Overview)
users
id (uuid, PK)
email (unique)
hashed_password
created_at
documents
id (uuid, PK)
user_id (FK → users)
title
file_url
extracted_text
file_type (pdf | docx | txt)
status (processing | ready | failed)
created_at
flashcard_decks
id (uuid, PK)
document_id (FK → documents)
user_id (FK → users)
created_at
flashcards
id (uuid, PK)
deck_id (FK → flashcard_decks)
front
back
order_index
quizzes
id (uuid, PK)
document_id (FK → documents)
user_id (FK → users)
created_at
quiz_questions
id (uuid, PK)
quiz_id (FK → quizzes)
question_text
options (json array)
correct_option_index
order_index
quiz_attempts
id (uuid, PK)
quiz_id (FK → quizzes)
user_id (FK → users)
score
completed_at
summaries
id (uuid, PK)
document_id (FK → documents)
user_id (FK → users)
content
created_at
study_sessions
id (uuid, PK)
user_id (FK → users)
session_type (flashcard | quiz)
reference_id (deck or quiz id)
started_at
completed_at


---

## 4. API Routes (Overview)
Auth
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/refresh
POST   /api/auth/logout
Documents
GET    /api/documents
POST   /api/documents/upload
GET    /api/documents/:id
DELETE /api/documents/:id
Flashcards
POST   /api/flashcards/generate/:document_id
GET    /api/flashcards/decks
GET    /api/flashcards/decks/:deck_id
DELETE /api/flashcards/decks/:deck_id
Quizzes
POST   /api/quizzes/generate/:document_id
GET    /api/quizzes
GET    /api/quizzes/:quiz_id
POST   /api/quizzes/:quiz_id/attempt
GET    /api/quizzes/:quiz_id/attempts
Summaries
POST   /api/summaries/generate/:document_id
GET    /api/summaries/:document_id
Study Sessions
GET    /api/sessions
GET    /api/sessions/stats

---

## 5. Authentication Flow
1. User registers → password hashed with bcrypt → stored in DB
2. User logs in → server returns access token (15 min) + refresh token (7 days)
3. Client stores access token in memory, refresh token in httpOnly cookie
4. Every API request sends access token in Authorization header
5. When access token expires → client sends refresh token → server issues new pair
6. Refresh tokens are rotated on every use (old one invalidated)
7. Logout invalidates the refresh token in the DB

---

## 6. AI Generation Flow
1. User requests generation (e.g. POST /api/flashcards/generate/:document_id)
2. API immediately returns job_id with status "processing"
3. Job is added to Redis queue
4. Background worker picks up job
5. Worker retrieves extracted_text from DB
6. Worker calls Anthropic API with appropriate prompt
7. Worker parses response and saves generated content to DB
8. Worker updates job status to "ready"
9. Client polls GET /api/flashcards/decks/:deck_id until status = "ready"
10. Client displays generated content

---

## 7. Project Structure

studypilot-ai/
├── backend/
│   ├── app/
│   │   ├── main.py           # FastAPI app entry point
│   │   ├── config.py         # Environment config
│   │   ├── database.py       # DB connection
│   │   ├── models/           # SQLAlchemy models
│   │   ├── schemas/          # Pydantic schemas
│   │   ├── routers/          # Route handlers
│   │   ├── services/         # Business logic
│   │   ├── workers/          # Background job workers
│   │   └── utils/            # Helpers (auth, storage, etc.)
│   ├── tests/
│   ├── alembic/              # DB migrations
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── store/
│   │   ├── api/
│   │   └── types/
│   ├── package.json
│   └── .env.example
├── docs/
└── .github/
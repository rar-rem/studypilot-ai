# StudyPilot AI 🧠

> An AI-powered learning platform that transforms study materials into interactive
> flashcards, quizzes, and summaries — helping students learn faster and retain more.

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-green?logo=fastapi)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-blue?logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?logo=typescript)](https://typescriptlang.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue?logo=postgresql)](https://postgresql.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🚀 Live Demo
> Coming soon — link will be added on deployment

## ✨ Features

- 📄 **Document Upload** — Upload PDFs, DOCX files, or paste plain text
- 🃏 **AI Flashcard Generation** — Auto-generate flashcard decks from your materials
- 📝 **AI Quiz Engine** — Multiple-choice and short-answer quizzes with instant feedback
- 📊 **Smart Summaries** — Concise, structured summaries of lengthy content
- 📈 **Study Session Tracker** — Track progress across sessions
- 🔐 **Auth** — Secure JWT-based authentication with refresh tokens

## 🏗️ Architecture
See [docs/architecture.md](docs/architecture.md) for the full system design.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Tailwind CSS, React Query |
| Backend | Python 3.11, FastAPI, Pydantic |
| Database | PostgreSQL 15, SQLAlchemy, Alembic |
| Auth | JWT + refresh tokens |
| AI | Anthropic Claude API |
| File Storage | Cloudflare R2 (S3-compatible) |
| Queue | Redis + BullMQ |
| Testing | Pytest, Vitest |
| CI/CD | GitHub Actions |
| Deploy | Railway |

## 📁 Project Structure
studypilot-ai/
├── backend/          # FastAPI application
├── frontend/         # React + TypeScript app
├── docs/             # Architecture, requirements, ADRs
└── .github/          # CI/CD workflows, issue templates
## 🚀 Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL 15
- Redis

### Installation

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/studypilot-ai.git
cd studypilot-ai

# Backend setup
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

# Frontend setup
cd ../frontend
npm install
cp .env.example .env
```

### Running locally

```bash
# Backend (from /backend)
uvicorn app.main:app --reload

# Frontend (from /frontend)
npm run dev
```

## 📖 Documentation

- [Requirements](docs/requirements.md)
- [Architecture](docs/architecture.md)
- [Architecture Decision Records](docs/adr/)

## 🗺️ Roadmap

- [x] Project scaffolding & documentation
- [ ] Auth system (register, login, JWT)
- [ ] File upload pipeline
- [ ] AI flashcard generation
- [ ] AI quiz engine
- [ ] Study session tracker
- [ ] Frontend dashboard
- [ ] CI/CD pipeline
- [ ] Production deployment

## 📄 License

MIT © [Remya A Reji](https://github.com/rar-rem)
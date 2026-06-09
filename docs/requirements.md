# StudyPilot AI — Product Requirements Document (PRD)

**Version:** 1.0  
**Last updated:** June 2026  
**Status:** Approved  

---

## 1. Overview

StudyPilot AI is a web-based learning platform that helps students study more
effectively by transforming their uploaded study materials into interactive
learning tools powered by AI. Users upload documents and the platform
automatically generates flashcards, quizzes, and summaries from the content.

---

## 2. Problem Statement

Students spend a disproportionate amount of time re-reading notes and
passively consuming material rather than actively testing themselves.
Research consistently shows active recall is one of the most effective
learning strategies, yet creating flashcards and quizzes manually is
time-consuming. StudyPilot AI eliminates that friction.

---

## 3. User Personas

### Persona 1 — The College Student
- **Name:** Maya, 20, undergraduate
- **Goal:** Turn lecture slides and textbook chapters into study tools quickly
- **Pain point:** Spends hours making flashcards manually before exams
- **Tech comfort:** High — uses web apps daily

### Persona 2 — The Self-Learner
- **Name:** James, 28, software engineer upskilling
- **Goal:** Learn new technical topics from documentation and articles
- **Pain point:** Hard to know what to focus on in dense material
- **Tech comfort:** High

### Persona 3 — The Professional
- **Name:** Sarah, 35, preparing for a certification exam
- **Goal:** Study efficiently alongside a full-time job
- **Pain point:** Limited time — needs focused, high-signal study tools
- **Tech comfort:** Medium

---

## 4. User Stories

### Authentication
- As a new user, I want to register with my email and password so that I can
  create an account
- As a returning user, I want to log in securely so that I can access my
  materials
- As a user, I want my session to persist so that I don't have to log in
  every time I open the app

### Document Management
- As a student, I want to upload a PDF so that the platform can process my
  study material
- As a student, I want to upload a DOCX file so that I can use my Word
  documents
- As a student, I want to paste plain text so that I can quickly add content
  without a file
- As a student, I want to see all my uploaded documents in a dashboard so
  that I can manage my materials
- As a student, I want to delete a document so that I can keep my dashboard
  organised

### Flashcard Generation
- As a student, I want to generate a flashcard deck from my document so that
  I can study key concepts
- As a student, I want to flip through flashcards one at a time so that I can
  test my recall
- As a student, I want to mark a flashcard as known or unknown so that I can
  track what I still need to review
- As a student, I want to regenerate flashcards so that I can get a different
  set if the first set isn't useful

### Quiz Generation
- As a student, I want to generate a multiple-choice quiz from my document
  so that I can test my understanding
- As a student, I want to see my score at the end of a quiz so that I know
  how well I understood the material
- As a student, I want to review which questions I got wrong so that I can
  focus my revision

### Summaries
- As a student, I want to generate a structured summary of my document so
  that I can quickly review the key points
- As a student, I want the summary broken into sections so that it is easy
  to navigate

### Study Session Tracker
- As a student, I want to see how many flashcards and quizzes I have
  completed so that I can track my progress
- As a student, I want to see my quiz scores over time so that I can measure
  improvement

---

## 5. Functional Requirements

### FR-01 — User Authentication
- Users can register with email and password
- Passwords are hashed with bcrypt before storage
- Authentication uses JWT access tokens (15 min expiry) and refresh tokens
  (7 day expiry)
- Refresh tokens are rotated on each use

### FR-02 — File Upload
- Accepted formats: PDF, DOCX, TXT
- Maximum file size: 20MB
- Files are stored in Cloudflare R2 (S3-compatible object storage)
- File text is extracted on upload and stored in the database for AI processing
- Upload progress is shown to the user

### FR-03 — AI Flashcard Generation
- Minimum 10, maximum 30 flashcards generated per document
- Each flashcard has a front (question/term) and back (answer/definition)
- Generation is handled asynchronously via a background job queue
- Users are notified when generation is complete

### FR-04 — AI Quiz Generation
- Quizzes contain 5–20 multiple-choice questions
- Each question has 4 options with one correct answer
- Difficulty level: standard (v1), with difficulty selection planned for v2
- Score is calculated and stored at the end of each quiz attempt

### FR-05 — AI Summary Generation
- Summaries are structured with headings and bullet points
- Length is proportional to source document length
- Summaries are stored and can be re-read without regenerating

### FR-06 — Study Session Tracker
- Each flashcard review session is recorded
- Each quiz attempt is recorded with score and timestamp
- Dashboard shows total sessions, average quiz score, documents uploaded

---

## 6. Non-Functional Requirements

| Requirement | Target |
|---|---|
| API response time | < 300ms for non-AI endpoints |
| AI generation time | < 30 seconds for a typical document |
| Uptime | 99.5% |
| File upload speed | Streamed directly to R2, not buffered in memory |
| Security | HTTPS only, JWT auth, input validation on all endpoints |
| Scalability | Stateless API — horizontally scalable |

---

## 7. v1 Scope (what we are building)

- ✅ Email/password authentication
- ✅ PDF, DOCX, TXT file upload
- ✅ AI flashcard generation
- ✅ AI quiz generation (multiple choice)
- ✅ AI summary generation
- ✅ Basic study session tracker
- ✅ Document management dashboard

---

## 8. Out of Scope for v1

These features are intentionally excluded from the first version to keep
scope manageable. They are candidates for v2.

- ❌ Social login (Google, GitHub OAuth)
- ❌ Spaced repetition algorithm (e.g. SM-2)
- ❌ Collaborative study groups
- ❌ Mobile app (iOS / Android)
- ❌ Browser extension
- ❌ Audio/video file support
- ❌ Offline mode
- ❌ Paid subscription / billing

---

## 9. Success Metrics

| Metric | Goal |
|---|---|
| User can upload a doc and get flashcards | Under 60 seconds end to end |
| Quiz completion rate | Users finish quizzes they start |
| Return usage | Users come back to review existing decks |
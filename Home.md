***

# 📚 **GEEKSHUB WIKI STRUCTURE**

## **1. HOME PAGE (Welcome)**


# Welcome to the GeeksHub Wiki! 🎓

GeeksHub is an AI-powered course material sharing platform designed for academic institutions. 
Students can browse, contribute, and study course materials with integrated AI assistance.

## 🎯 Project Overview

**Purpose:** Enable students to collaboratively share and study course materials with AI-powered document analysis.

**Core Features:**
- 📂 Hierarchical content browsing (Major → Semester → Course → File)
- 🤖 RAG-based AI chat for document Q&A with accurate citations
- 👥 Community-driven content moderation workflow
- 🏆 Gamification system with points and badges
- 📄 In-browser PDF viewing with Adobe PDF Embed

**Team:** 2 developers (Backend + Frontend)  
**Timeline:** Spring 2026 Graduation Project  
**Tech Stack:** React 18 + TypeScript | Python FastAPI | PostgreSQL | Pinecone/ChromaDB

---

## 📖 Quick Links

- [Project Roadmap](Roadmap.md)
- [Architecture Overview](Architecture.md)
- [Getting Started - Development Setup](Getting-Started.md)
- [API Documentation](API-Documentation.md)
- [Sprint Planning](Sprint-Planning.md)
- [Deployment Guide](Deployment.md)



## **2. PROJECT ROADMAP**

# 🗺️ GeeksHub Roadmap

## Project Milestones

### Phase 1: Foundation (Weeks 1-3) ✅
**Goal:** Development infrastructure and authentication

- [x] Repository setup with monorepo structure
- [x] CI/CD pipeline (GitHub Actions)
- [x] Database schema and migrations
- [ ] User authentication (JWT) and RBAC
- [ ] Observability stack (Sentry, Prometheus, Grafana)

**Sprint 1 (Jan 17-24):** Infrastructure + Auth MVP

---

### Phase 2: Content Platform (Weeks 4-6)
**Goal:** Core content management system

- [ ] Hierarchical catalog API (Major/Semester/Course)
- [ ] Course browsing and filtering UI
- [ ] File upload and storage (S3/MinIO)
- [ ] PDF viewer integration (Adobe Embed SDK)
- [ ] Dashboard with recent files

**Sprint 2-3:** Content CRUD and browsing experience

---

### Phase 3: AI Assistant (Weeks 7-9)
**Goal:** RAG-powered document chat

- [ ] PDF ingestion pipeline (text extraction + chunking)
- [ ] Vector database setup (Pinecone/ChromaDB)
- [ ] RAG query engine with LangChain
- [ ] Citation generation (filename + page number)
- [ ] AI Assistant Panel UI component

**Sprint 4-5:** RAG system end-to-end

---

### Phase 4: Moderation & Gamification (Weeks 10-11)
**Goal:** Community features and quality control

- [ ] Admin moderation queue
- [ ] File request approval/rejection workflow
- [ ] Points and badge system
- [ ] Leaderboard with top contributors
- [ ] Email notifications

**Sprint 6-7:** Community and gamification features

---

### Phase 5: Production Ready (Weeks 12-14)
**Goal:** Deploy and stabilize

- [ ] Docker containerization
- [ ] Production deployment (AWS/Azure)
- [ ] Performance optimization
- [ ] Security audit
- [ ] User acceptance testing
- [ ] Documentation finalization

**Sprint 8-9:** Production deployment and polish

---

## Current Status: **Phase 1 - Sprint 1** 🚧

**Last Updated:** January 17, 2026  
**Next Milestone:** Authentication MVP (Jan 24, 2026)




## **3. ARCHITECTURE OVERVIEW**


# 🏗️ System Architecture

## High-Level Architecture

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  React Frontend │─────▶│  Python Backend  │─────▶│   PostgreSQL    │
│  (Vite + TS)    │      │   (FastAPI)      │      │    Database     │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                  │
                                  ├─────▶ S3/MinIO (File Storage)
                                  │
                                  ├─────▶ Pinecone/ChromaDB (Vectors)
                                  │
                                  └─────▶ OpenAI API (LLM)
```

## Frontend Architecture (React + TypeScript)

**Layer Structure:**
1. **Presentation Layer:** Pages and UI components
2. **State Management:** TanStack Query for server state
3. **Service Layer:** API client functions returning Promises
4. **Data Layer:** Currently mock data, designed for API migration

**Key Components:**
- `AppShell.tsx` - Global layout and navigation
- `Dashboard.tsx` - Personalized landing page
- `FileViewer.tsx` - PDF rendering with Adobe SDK
- `Assistant.tsx` - AI chat panel
- `RequestFileModal.tsx` - File submission form

**Routing:** React Router v7 with nested layouts

---

## Backend Architecture (Python FastAPI)

**API Endpoints:**

**Authentication:**
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - JWT token generation
- `POST /api/auth/refresh` - Token refresh

**Content Catalog:**
- `GET /api/majors` - List all academic majors
- `GET /api/semesters` - List semesters
- `GET /api/courses` - List courses (filterable by major/semester)
- `GET /api/courses/:id` - Course details with files
- `GET /api/files/:id` - File metadata

**File Management:**
- `POST /api/file-requests` - Submit new file
- `GET /api/file-requests` - List user's submissions
- `POST /api/files/:id/track-view` - Record viewing history

**Admin:**
- `GET /api/admin/requests` - Moderation queue
- `PUT /api/admin/requests/:id/approve` - Approve file
- `PUT /api/admin/requests/:id/reject` - Reject file

**AI Assistant:**
- `POST /api/chat` - RAG-powered Q&A

---

## Database Schema (PostgreSQL)

**Core Tables:**
- `users` - User accounts with role (student/admin)
- `majors` - Academic departments
- `semesters` - Academic terms
- `courses` - Individual classes
- `lecturers` - Instructors/TAs
- `files` - Approved course materials
- `file_requests` - Pending submissions
- `contributors` - User reputation profiles
- `points_transactions` - Immutable points ledger
- `audit_log` - Admin action history

**Relationships:** See ER diagram in [Database Schema](Database-Schema.md)

---

## RAG System Architecture

**Ingestion Pipeline:**
1. Admin approves FileRequest
2. PDF text extraction (PyPDF2/pdfplumber)
3. Chunking with LangChain (500 tokens, 50 overlap)
4. Embedding generation (OpenAI text-embedding-ada-002)
5. Store in vector DB with metadata (filename, page, courseId)

**Query Pipeline:**
1. User asks question in courseId context
2. Embed query with same model
3. Retrieve top-K relevant chunks (course-scoped)
4. LLM generates answer with inline citations [filename, page X]
5. Return to frontend with source references



## **4. GETTING STARTED (Development Setup)**


# 🚀 Getting Started - Development Setup

## Prerequisites

- **Node.js:** 18+ (for frontend)
- **Python:** 3.11+ (for backend)
- **Docker:** 20+ (for local databases)
- **Git:** Latest version

---

## Local Development Setup

### 1. Clone Repository
```bash
git clone https://github.com/LaithMimi/GeeksHub.git
cd GeeksHub
```

### 2. Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Create .env file
cp .env.example .env
# Edit .env with your database credentials

# Run migrations
alembic upgrade head

# Seed database
python scripts/seed_data.py

# Start server
uvicorn main:app --reload
```

Backend runs at: http://localhost:8000/

### 3. Frontend Setup
```bash
cd frontend
npm install

# Create .env file
cp .env.example .env
# Set VITE_API_URL=http://localhost:8000

# Start dev server
npm run dev
```

Frontend runs at: http://localhost:5173/

### 4. Docker Compose (All Services)
```bash
docker-compose up -d
```

This starts:
- PostgreSQL (port 5432)
- Redis (port 6379)
- Backend (port 8000)
- Frontend (port 5173)

---

## Environment Variables

**Backend (.env):**
```
DATABASE_URL=postgresql://user:pass@localhost:5432/geekshub
JWT_SECRET=your-secret-key-here
OPENAI_API_KEY=sk-...
PINECONE_API_KEY=...
SENDGRID_API_KEY=...
```

**Frontend (.env):**
```
VITE_API_URL=http://localhost:8000
VITE_ADOBE_PDF_KEY=your-adobe-key
```

---

## Testing

**Backend:**
```bash
pytest tests/ -v --cov
```

**Frontend:**
```bash
npm run test
npm run test:e2e  # Playwright E2E tests
```

---

## Useful Commands

**Database:**
- `alembic revision --autogenerate -m "description"` - Create migration
- `alembic upgrade head` - Apply migrations
- `alembic downgrade -1` - Rollback one migration

**Code Quality:**
- `npm run lint` - ESLint check
- `black .` - Python formatting
- `mypy .` - Python type checking


## **5. SPRINT PLANNING (Current Status)**


# 📅 Sprint Planning

## Sprint 1: Foundation (Jan 17-24, 2026) 🏃

**Sprint Goal:** Establish working development environment with authentication foundation

**Team Capacity:** 2 devs × 5 days = 10 dev-days

### Committed Stories:
- [x] **SCRUM-4:** Repository Setup & Project Structure (5 pts)
- [ ] **SCRUM-5:** Database Schema & Migrations (8 pts)
- [ ] **SCRUM-6:** User Registration & Login (8 pts)
- [ ] **SCRUM-7:** CI/CD Pipeline Setup (8 pts) - Stretch

**Total:** 21-29 points

### Daily Standup Notes:
**Jan 17:**
- ✅ Monorepo structure created
- ✅ Docker Compose configured
- 🚧 Database schema design in progress

**Jan 18:**
- (To be updated)

---

## Sprint 2: Content Platform Core (Jan 24-31) 📋

**Sprint Goal:** Build hierarchical content browsing and file upload

**Planned Stories:**
- Hierarchical Catalog API (8 pts)
- Course Detail & Files Listing (8 pts)
- File Upload Infrastructure (8 pts)
- Dashboard with Recent Files (8 pts)

---

## Retrospective Template

**What went well?**
- 

**What could be improved?**
- 

**Action items for next sprint:**
- 

---

**Last Updated:** January 17, 2026, 4:00 PM EET


## **6. API DOCUMENTATION**


# 📡 API Documentation

Base URL: `http://localhost:8000/api`

## Authentication Endpoints

### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "student@university.edu",
  "password": "SecurePassword123!",
  "full_name": "Ahmad Mohammad"
}

Response 201:
{
  "user_id": "uuid",
  "email": "student@university.edu",
  "role": "student",
  "access_token": "eyJ..."
}
```

### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "student@university.edu",
  "password": "SecurePassword123!"
}

Response 200:
{
  "access_token": "eyJ...",
  "token_type": "bearer",
  "expires_in": 3600
}
```

---

## Content Endpoints

### Get All Majors
```http
GET /api/majors

Response 200:
[
  {
    "id": "uuid",
    "name": "Computer Science",
    "slug": "computer-science"
  }
]
```

### Get Courses (with filters)
```http
GET /api/courses?majorId={uuid}&semesterId={uuid}

Response 200:
[
  {
    "id": "uuid",
    "code": "CS101",
    "name": "Introduction to Programming",
    "semester": "Fall 2025",
    "major": "Computer Science",
    "file_count": 12
  }
]
```

---

## RAG Chat Endpoint

```http
POST /api/chat
Authorization: Bearer {token}
Content-Type: application/json

{
  "course_id": "uuid",
  "question": "What is the derivative of sin(x)?",
  "conversation_id": "uuid" // optional for multi-turn
}

Response 200:
{
  "answer": "The derivative of sin(x) is cos(x).",
  "sources": [
    {
      "filename": "Calculus_Lecture_3.pdf",
      "page": 12,
      "chunk_text": "The derivative of sin(x)..."
    }
  ],
  "conversation_id": "uuid"
}
```

---

For complete API reference, see: [[Swagger UI](http://localhost:8000/docs)](http://localhost:8000/docs)


## **7. DEPLOYMENT GUIDE**


# 🚀 Deployment Guide

## Production Deployment (AWS)

### Architecture
- **Frontend:** AWS S3 + CloudFront CDN
- **Backend:** AWS ECS (Fargate) or EC2
- **Database:** AWS RDS (PostgreSQL)
- **File Storage:** AWS S3
- **Vector DB:** Pinecone (managed) or self-hosted ChromaDB

---

### Step 1: Build Docker Images
```bash
# Backend
docker build -t geekshub-backend:latest ./backend

# Frontend
docker build -t geekshub-frontend:latest ./frontend
```

### Step 2: Push to ECR
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin {account-id}.dkr.ecr.us-east-1.amazonaws.com

docker tag geekshub-backend:latest {account-id}.dkr.ecr.us-east-1.amazonaws.com/
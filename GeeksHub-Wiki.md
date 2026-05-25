Welcome to the GeeksHub developer wiki. This is the authoritative reference for understanding, running, and extending the platform.

---

## What is GeeksHub?

GeeksHub is a university course-materials platform for Azrieli College of Engineering. Students upload verified academic content (past exams, slides, notes), earn reputation points when their uploads are approved, and study using an AI assistant grounded in the actual course files.

It is one of two products under the **Quest** brand:
- **GeeksHub** — the Resource Engine (community knowledge base + AI search)
- **VibeLearn** — the Mastery Engine (project-based assessment)

---

## Pages

| Page | What's covered |
|---|---|
|[Getting Started](https://github.com/LaithMimi/GeeksHub/wiki/Getting-Started) | Prerequisites, local setup, environment variables, seed data |
|[Architecture](https://github.com/LaithMimi/GeeksHub/wiki/Architecture) | System design, frontend structure, backend structure, auth flow, AI pipeline |
|[Product Flows](https://github.com/LaithMimi/GeeksHub/wiki/Product-Flows) | End-to-end user journeys mapped to screens, API calls, and DB writes |
|[API Reference](https://github.com/LaithMimi/GeeksHub/wiki/API-Reference)| All endpoints, request/response shapes, auth rules, error codes |
|[Database](https://github.com/LaithMimi/GeeksHub/wiki/Database) | Schema, entity relationships, naming conventions, known gaps |
|[Infrastructure](https://github.com/LaithMimi/GeeksHub/wiki/Infrastructure) | GCS, Neon, Auth0, Gemini, deployment, CI/CD |
|[Troubleshooting](https://github.com/LaithMimi/GeeksHub/wiki/Troubleshooting)| Common local and production issues with fixes |
|[Contributing](https://github.com/LaithMimi/GeeksHub/wiki/Contributing)| Branch strategy, PR rules, coding standards, testing expectations |



## Glossary

| Term | Definition |
|---|---|
| **Material** | An approved, published file in the library |
| **FileRequest** | A pending student submission awaiting admin moderation |
| **MaterialChunk** | A text segment of a material stored with its vector embedding |
| **FileViewingSession** | Server-tracked record of one student reading one file; drives XP |
| **completion_score** | `(pages_visited / total_pages) × min(active_seconds / required_seconds, 1.0)`; XP at ≥ 0.85 |
| **source_id** | Unique string on `points_transactions` enforcing idempotent XP awards |
| **academic_year** | Program level: 1 (Freshman) → 4 (Senior) |
| **material_year** | Calendar year the material is from (e.g. 2023) |
| **RAG** | Retrieval-Augmented Generation — AI answers grounded in retrieved document chunks |
| **Liquid Glass** | GeeksHub's CSS design system (glassmorphism + Tailwind custom tokens) |
| **EMBED_DIM** | 1536 — truncated embedding dimension (fits pgvector HNSW 2000-dim cap) |

---

## Glossary

| Term | Definition |
|---|---|
| **Material** | An approved, published file in the library |
| **FileRequest** | A pending student submission awaiting admin moderation |
| **MaterialChunk** | A text segment of a material stored with its vector embedding |
| **FileViewingSession** | Server-tracked record of one student reading one file; drives XP |
| **completion_score** | `(pages_visited / total_pages) × min(active_seconds / required_seconds, 1.0)`; XP at ≥ 0.85 |
| **source_id** | Unique string on `points_transactions` enforcing idempotent XP awards |
| **academic_year** | Program level: 1 (Freshman) → 4 (Senior) |
| **material_year** | Calendar year the material is from (e.g. 2023) |
| **RAG** | Retrieval-Augmented Generation — AI answers grounded in retrieved document chunks |
| **Liquid Glass** | GeeksHub's CSS design system (glassmorphism + Tailwind custom tokens) |
| **EMBED_DIM** | 1536 — truncated embedding dimension (fits pgvector HNSW 2000-dim cap) |

---

## Key decisions

- **Auth0** over custom auth — faster, handles email verification, password reset, and MFA without backend overhead.
- **Neon PostgreSQL** over Supabase — keeps pgvector available while staying serverless; no vendor lock-in on the ORM layer.
- **Gemini over OpenAI** — context window large enough to inject an entire lecture PDF without chunking at query time; `gemini-embedding-001` fits the HNSW dimension cap with truncation.
- **Feature-first folder structure** — `src/features/<domain>/` over type-first (`services/`, `hooks/`, `pages/`) because related code changes together.
- **HTTP-only cookie auth** — prevents XSS token theft; `credentials: "include"` on all API calls.
- **Files never directly downloadable** — all PDFs served via time-limited GCS signed URLs to protect content.
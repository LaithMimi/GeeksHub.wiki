<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<hr>
<h2>System overview</h2>
<pre><code>Browser (React SPA)
    │  HTTP + HttpOnly cookie
    ▼
FastAPI (Uvicorn)
    ├── Auth0 JWKS verification
    ├── SQLModel ORM
    │       ▼
    │   Neon PostgreSQL
    │       └── pgvector (1536-dim embeddings)
    ├── Google Cloud Storage (PDF files)
    └── Google Gemini API
            ├── gemini-2.5-flash (chat)
            └── gemini-embedding-001 (RAG)
</code></pre>
<hr>
<h2>Frontend structure</h2>
<p>The frontend follows a <strong>feature-first</strong> architecture. Code that changes together lives together.</p>
<pre><code>src/
├── app/
│   ├── layouts/          AppShell, AdminShell, CourseShell, FileShell
│   └── router/index.tsx  All route definitions
│
├── features/             One folder per product domain
│   ├── auth/             api/ context/ components/ hooks/ pages/
│   ├── dashboard/        api/ components/ hooks/ pages/
│   ├── courses/          api/ hooks/ pages/
│   ├── files/            api/ components/ hooks/ pages/
│   ├── admin/            api/ components/ hooks/ pages/
│   ├── gamification/     api/ components/ hooks/
│   ├── assistant/        api/ components/
│   ├── profile/          pages/
│   └── settings/         pages/
│
├── shared/
│   ├── components/       ErrorBoundary, NotFound, MouseGlow, ProtectedRoute
│   └── hooks/            useTheme, use-mobile, useReducedMotion
│
├── components/ui/        Shadcn/ui primitives (generated — do not edit)
├── lib/                  apiClient, utils, constants, logger, formatDate
├── types/domain.ts       All shared TypeScript interfaces
└── main.tsx              Entry point
</code></pre>
<h3>Data flow</h3>
<pre><code>Component → Query Hook (features/&lt;domain&gt;/hooks/) → Service (features/&lt;domain&gt;/api/) → apiClient.ts → /api/v1/*
</code></pre>
<ul>
<li><strong>Services</strong> return typed <code>Promise&lt;T&gt;</code>. They are the only files that call <code>apiClient</code>.</li>
<li><strong>Query hooks</strong> wrap services with TanStack Query (<code>useQuery</code> / <code>useMutation</code>). They manage loading states, caching, and cache invalidation.</li>
<li><strong>Components</strong> never call <code>apiClient</code> directly.</li>
<li><strong><code>apiClient</code></strong> auto-converts snake_case responses to camelCase. Services never manually convert keys.</li>
</ul>
<hr>
<h2>Backend structure</h2>
<pre><code>server/
├── main.py         Entry point: CORS, lifespan init, router mounting
├── database.py     Neon engine + get_session dependency
├── models.py       All SQLModel table definitions
├── schemas.py      All Pydantic request/response schemas
├── routers/        One file per feature domain
│   ├── auth.py     signup, signin, signout, forgot-password, /me
│   ├── catalog.py  majors, courses, lecturers, types, years, semesters
│   ├── files.py    file list/get/stream, upload, my-requests, withdraw
│   ├── admin.py    moderation queue, approve, reject, bulk, undo, audit
│   ├── gamification.py  reputation, leaderboard
│   ├── activity.py recent-files, activity-summary
│   ├── viewer.py   session-start, heartbeat, session-end, notes
│   ├── ai.py       /assistant/chat (Gemini + RAG)
│   └── tasks.py    /me/tasks CRUD
└── utils/
    ├── auth_utils.py    get_verified_user, get_admin_user dependencies
    ├── ai_utils.py      PDF chunking, embedding, RAG search
    ├── upload_utils.py  validate_uploaded_file (extension + magic bytes)
    └── shared.py        GCS client, BUCKET_NAME, get_badge_tier
</code></pre>
<hr>
<h2>Authentication flow</h2>
<pre><code>1. User POSTs /signin (email + password)
2. Backend calls Auth0 Resource Owner Password grant → gets access_token
3. Backend decodes id_token to check email_verified
4. Backend sets HttpOnly cookie: auth_token=&lt;access_token&gt;
5. Browser includes cookie automatically on all subsequent requests

On every protected request:
1. get_verified_user extracts auth_token from cookie (fallback: Authorization header)
2. Fetches Auth0 JWKS → verifies JWT signature
3. Looks up users table by auth0_id
4. Returns User object or raises 401

Frontend boot:
1. AuthContext reads cached user from localStorage (optimistic render)
2. Calls GET /me → server returns authoritative user with correct role
3. Overwrites cached session (prevents localStorage role tamper)
4. Any 401/403 → clears session → redirects to /auth
</code></pre>
<hr>
<h2>AI pipeline</h2>
<h3>Document embedding (runs on approval)</h3>
<pre><code>Admin approves FileRequest
    → background_tasks.add_task(embed_single, material_id, gcs_path)
    → Download PDF bytes from GCS
    → pypdf extracts text page by page
    → Split into 1000-char chunks with 200-char overlap
    → Batch embed via gemini-embedding-001 (100 chunks/request)
    → output_dimensionality=1536 (truncated from 3072; fits HNSW cap)
    → Store MaterialChunk rows in PostgreSQL
</code></pre>
<h3>Chat request</h3>
<pre><code>POST /assistant/chat { fileId, message, history[-10] }
    → Fetch all MaterialChunks for fileId (ordered by page)
    → Build system prompt with full document text
    → If document &gt; 135k chars: use Gemini Context Caching API (1h TTL)
    → Create Gemini chat session with search_course_knowledge tool
    → Send message → Gemini responds (may call RAG tool autonomously)

RAG tool call (search_course_knowledge):
    → Embed the student's query
    → cosine_distance search on material_chunks WHERE course_id = &lt;current&gt;
    → Return top-5 chunks as plain text
    → Gemini synthesises answer from retrieved context
</code></pre>
<hr>
<h2>Role system</h2>

Role | Set by | Enforced by
-- | -- | --
STUDENT | Default on signup | All data endpoints filter by current_user.id
ADMIN | Manual DB update | get_admin_user dependency (checks role == "ADMIN")
MODERATOR | Planned | Not yet implemented


<p>Role is stored in <code>users.role</code>. It is never trusted from the frontend — always derived from the JWT cookie on each request.</p>
<hr>
<h2>Key design decisions</h2>
<p><strong>Why feature-first folders?</strong> <code>useCatalog</code> and <code>catalogService</code> always change together. Putting them in separate <code>hooks/</code> and <code>services/</code> directories means every change requires navigating two trees. Feature folders eliminate that.</p>
<p><strong>Why not download files directly?</strong> PDFs are served via 15-minute GCS signed URLs to protect content. Students never get a permanent URL they can share outside the platform.</p>
<p><strong>Why Gemini Context Caching?</strong> For documents &gt; ~32k tokens, re-sending the full text on every chat turn is expensive and slow. The cache stores the system prompt + document on Google's servers for 1 hour; subsequent turns reuse it.</p>
<p><strong>Why <code>source_id</code> on points_transactions?</strong> Rather than checking "has this user already earned XP for this file?", we let the database enforce it via a UNIQUE constraint on <code>source_id</code>. Catches race conditions that code-level checks miss.</p></body></html><!--EndFragment-->
</body>
</html>
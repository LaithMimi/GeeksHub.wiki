<html>
<body>
<h2>Services</h2>

Service | Provider | Purpose | Tier
-- | -- | -- | --
Database | Neon | PostgreSQL + pgvector | Free → paid
File Storage | Google Cloud Storage | PDFs, pending uploads, trash | Pay per use
Auth | Auth0 | Identity, JWT, email verification | Free → paid
AI | Google Gemini API | Chat (gemini-2.5-flash) + embeddings (gemini-embedding-001) | Free (15 RPM) → paid
Backend hosting | Any Docker host (Render, Railway, GCP Cloud Run) | FastAPI + Uvicorn | —
Frontend hosting | Vercel / Netlify / GCS static | React SPA | Free tier


<hr>
<h2>CI/CD</h2>
<p>No pipeline exists yet. Recommended GitHub Actions setup:</p>
<pre><code class="language-yaml"># .github/workflows/ci.yml
on: [push, pull_request]
jobs:
  frontend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 18 }
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
      - run: npm run test:run
      - run: npm run build

  backend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r server/requirements.txt
      - run: cd server &amp;&amp; python -c "import main"   # smoke test
      # Add pytest here when tests exist
</code></pre>
<hr>
<h2>Secrets management</h2>
<p>All secrets live in <code>server/.env</code> (not committed). For production:</p>
<ul>
<li>Use your hosting platform's secrets manager (Render env vars, Railway variables, GCP Secret Manager).</li>
<li>The GCS service account JSON should be stored as a secret, not as a file in the container.</li>
<li>Rotate <code>AUTH0_M2M_SECRET</code> and <code>GEMINI_API_KEY</code> if they are ever exposed.</li>
</ul>
<hr>
<h2>Monitoring</h2>
<p>No monitoring is set up. Recommendations:</p>
<ul>
<li><strong>Error tracking</strong>: Wire <code>src/lib/logger.ts</code> to Sentry (placeholder is already in the file).</li>
<li><strong>Backend logs</strong>: Replace <code>print()</code> calls with Python's <code>logging</code> module; use structured JSON output for cloud log aggregation.</li>
<li><strong>Uptime</strong>: Add a health check monitor (UptimeRobot, BetterUptime) pointing at <code>GET /api/v1/health</code>.</li>
<li><strong>DB</strong>: Neon dashboard provides query metrics and connection counts.</li>
</ul>
<hr>
<h2>Gemini API rate limits</h2>
<p>The free tier allows 15 requests per minute. This directly affects:</p>
<ul>
<li><strong>Bulk approve</strong>: capped at 10 files per batch (each file triggers 1 embedding request). The backend enforces this cap and returns a <code>Retry-After: 60</code> header.</li>
<li><strong>Chat</strong>: each message is 1 request. Tenacity retries 3× on transient errors.</li>
<li><strong>Embedding</strong>: batched in groups of 100 chunks per API call (5 retries, exponential backoff).</li>
</ul>
<p>To remove the cap, upgrade to a paid Gemini API tier and raise <code>BULK_APPROVE_LIMIT</code> in <code>server/routers/admin.py</code>.</p></body></html><!--EndFragment-->
</body>
</html># Infrastructure & Deployment

---

## Services

| Service | Provider | Purpose | Tier |
|---|---|---|---|
| Database | [[Neon](https://neon.tech/)](https://neon.tech) | PostgreSQL + pgvector | Free → paid |
| File Storage | Google Cloud Storage | PDFs, pending uploads, trash | Pay per use |
| Auth | [[Auth0](https://auth0.com/)](https://auth0.com) | Identity, JWT, email verification | Free → paid |
| AI | Google Gemini API | Chat (gemini-2.5-flash) + embeddings (gemini-embedding-001) | Free (15 RPM) → paid |
| Backend hosting | Any Docker host (Render, Railway, GCP Cloud Run) | FastAPI + Uvicorn | — |
| Frontend hosting | Vercel / Netlify / GCS static | React SPA | Free tier |

---

## GCS bucket layout

```
your-bucket/
├── pending_uploads/    Student uploads awaiting admin review
├── <CourseName>/       Approved materials (e.g. Database_Systems/)
└── trash_bin/          Rejected files — auto-deleted after 3 days
```

**Required lifecycle rule** (must be configured manually in GCS console):

```
Condition: prefix = "trash_bin/", age ≥ 3 days
Action: Delete
```

This is not enforced by code — if the rule is not set up, rejected files accumulate.

---

## Deployment

### Backend (Docker)

```bash
docker build -t geekshub-api ./server
docker run -p 8000:8000 --env-file server/.env geekshub-api
```

The `Dockerfile` uses Python 3.11-slim and runs `uvicorn main:app --host 0.0.0.0 --port 8000`.

For production, mount `gcp_key.json` into the container or use Workload Identity Federation instead of a key file.

### Frontend

```bash
npm run build      # outputs to dist/
```

Deploy `dist/` to Vercel, Netlify, or GCS static hosting. Set `VITE_API_URL` to your production backend URL if it's on a different origin than the frontend.

### Environment differences

| Variable | Development | Production |
|---|---|---|
| `ENVIRONMENT` | `development` | `production` |
| Cookie `Secure` | `false` | `true` |
| Cookie `SameSite` | `lax` | `none` ⚠️ (CSRF risk — change to `lax` if same-origin) |
| `FRONTEND_URL` | `http://localhost:5173` | your production frontend URL |

---

## CI/CD

No pipeline exists yet. Recommended GitHub Actions setup:

```yaml
# .github/workflows/ci.yml
on: [push, pull_request]
jobs:
  frontend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 18 }
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
      - run: npm run test:run
      - run: npm run build

  backend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -r server/requirements.txt
      - run: cd server && python -c "import main"   # smoke test
      # Add pytest here when tests exist
```

---

## Secrets management

All secrets live in `server/.env` (not committed). For production:
- Use your hosting platform's secrets manager (Render env vars, Railway variables, GCP Secret Manager).
- The GCS service account JSON should be stored as a secret, not as a file in the container.
- Rotate `AUTH0_M2M_SECRET` and `GEMINI_API_KEY` if they are ever exposed.

---

## Monitoring

No monitoring is set up. Recommendations:
- **Error tracking**: Wire `src/lib/logger.ts` to Sentry (placeholder is already in the file).
- **Backend logs**: Replace `print()` calls with Python's `logging` module; use structured JSON output for cloud log aggregation.
- **Uptime**: Add a health check monitor (UptimeRobot, BetterUptime) pointing at `GET /api/v1/health`.
- **DB**: Neon dashboard provides query metrics and connection counts.

---

## Gemini API rate limits

The free tier allows 15 requests per minute. This directly affects:
- **Bulk approve**: capped at 10 files per batch (each file triggers 1 embedding request). The backend enforces this cap and returns a `Retry-After: 60` header.
- **Chat**: each message is 1 request. Tenacity retries 3× on transient errors.
- **Embedding**: batched in groups of 100 chunks per API call (5 retries, exponential backoff).

To remove the cap, upgrade to a paid Gemini API tier and raise `BULK_APPROVE_LIMIT` in `server/routers/admin.py`.
<html>
<body>
<h2>Branch strategy</h2>

Branch | Purpose
-- | --
main | Production-ready code; deploys to production
dev | Integration branch; deploys to staging
feat/<name> | New features
fix/<name> | Bug fixes
chore/<name> | Tooling, deps, refactors with no behaviour change


<p>Always branch from <code>dev</code>. Merge to <code>dev</code> via PR. <code>dev → main</code> merges are release events.</p>
<hr>
<h2>Pull request rules</h2>
<ol>
<li>PR title format: <code>feat: add moderator shell</code> / <code>fix: heartbeat active_seconds clamp</code></li>
<li>Every PR must pass: <code>tsc --noEmit</code>, <code>lint</code>, <code>test:run</code>, <code>build</code>.</li>
<li>Link to the relevant GitHub Issue.</li>
<li>If you change an API endpoint signature, update <a href="https://claude.ai/chat/API-Reference">API Reference</a> in the same PR.</li>
<li>If you add a new DB table or column, update <a href="https://claude.ai/chat/Database">Database</a>.</li>
<li>No PR merges its own code — always get a review.</li>
</ol>
<hr>
<h2>Coding standards</h2>
<h3>Frontend</h3>
<ul>
<li><strong>Feature-first</strong>: new code goes in <code>src/features/&lt;domain&gt;/</code>. If it's shared across features, it goes in <code>src/shared/</code>.</li>
<li><strong>No direct <code>fetch</code> calls</strong>: always use <code>apiClient.ts</code> → <code>api()</code> or <code>apiFetch()</code>.</li>
<li><strong>No localStorage for new features</strong>: use backend APIs. localStorage is legacy.</li>
<li><strong>No <code>any</code></strong>: TypeScript <code>any</code> must be justified with a comment.</li>
<li><strong>Hooks must declare all deps</strong>: <code>react-hooks/exhaustive-deps</code> is set to <code>error</code>. Every <code>useEffect</code> dep must be explicit.</li>
<li><strong>Shadcn/ui</strong>: never edit files in <code>src/components/ui/</code>. Run <code>npx shadcn-ui add &lt;component&gt;</code> to add primitives.</li>
</ul>
<h3>Backend</h3>
<ul>
<li>All endpoints protected by <code>Depends(get_verified_user)</code> unless explicitly public.</li>
<li>Admin endpoints protected by <code>Depends(get_admin_user)</code>.</li>
<li>All error responses: <code>raise HTTPException(status_code=..., detail="...")</code></li>
<li>Never trust user-supplied identity: extract <code>user_id</code> from the JWT via the dependency, never from the request body.</li>
<li>All point transactions use a <code>source_id</code> for idempotency — never skip this.</li>
<li>Run <code>python -m py_compile routers/&lt;file&gt;.py</code> before committing to catch syntax errors.</li>
</ul>
<hr>
<h2>Testing expectations</h2>
<h3>Before every commit</h3>
<pre><code class="language-bash">npm run test:run      # must be 0 failures
npx tsc --noEmit      # must be 0 errors
npm run lint          # must be 0 new errors
</code></pre>
<h3>When adding a new feature</h3>
<ul>
<li>Add at least one happy-path test for new utility functions (<code>src/lib/__tests__/</code>).</li>
<li>Add at least one hook test with MSW mocking for new TanStack Query hooks (<code>src/features/&lt;domain&gt;/hooks/__tests__/</code>).</li>
<li>Document any new test data requirements.</li>
</ul>
<h3>Backend tests (target state)</h3>
<p>A <code>server/tests/</code> pytest suite does not exist yet. When you build it:</p>
<ul>
<li>Use <code>pytest</code> + <code>httpx</code> + <code>pytest-asyncio</code>.</li>
<li>Each router file should have a corresponding test file.</li>
<li>Use a separate Neon branch or in-memory SQLite for test isolation.</li>
<li>All endpoints that write to DB must be tested for ownership validation (another user's resource → 404).</li>
</ul>
<hr>
<h2>Adding a new feature</h2>
<ol>
<li>Create <code>src/features/&lt;domain&gt;/</code> with subfolders: <code>api/</code>, <code>components/</code>, <code>hooks/</code>, <code>pages/</code> as needed.</li>
<li>Add the service in <code>api/&lt;domain&gt;Service.ts</code> — calls <code>apiClient.ts</code>.</li>
<li>Add TanStack Query hooks in <code>hooks/use&lt;Domain&gt;.ts</code>.</li>
<li>Add route in <code>src/app/router/index.tsx</code>.</li>
<li>Add backend router in <code>server/routers/&lt;domain&gt;.py</code>.</li>
<li>Mount the router in <code>server/main.py</code>.</li>
<li>Add any new DB tables to <code>server/models.py</code> (they'll be auto-created on next server start).</li>
<li>Update <a href="https://claude.ai/chat/API-Reference">API Reference</a> and <a href="https://claude.ai/chat/Database">Database</a> wiki pages.</li>
<li>Add to <code>BACKEND_TASKS.md</code> if the endpoint is planned but not yet implemented.</li>
</ol>
<hr>
<h2>Commit message format</h2>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;short description&gt;

[optional body]
[optional footer: Closes #&lt;issue&gt;]
</code></pre>
<p>Types: <code>feat</code>, <code>fix</code>, <code>refactor</code>, <code>test</code>, <code>docs</code>, <code>chore</code>, <code>style</code>, <code>perf</code></p>
<p>Examples:</p>
<pre><code>feat(gamification): add course completion celebration modal
fix(auth): handle SameSite=lax in production cookie
chore(deps): upgrade pdfjs-dist to 4.x
docs(wiki): update API reference for /me/tasks
</code></pre></body></html><!--EndFragment-->
</body>
</html># Contributing

---

## Branch strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code; deploys to production |
| `dev` | Integration branch; deploys to staging |
| `feat/<name>` | New features |
| `fix/<name>` | Bug fixes |
| `chore/<name>` | Tooling, deps, refactors with no behaviour change |

Always branch from `dev`. Merge to `dev` via PR. `dev → main` merges are release events.

---

## Pull request rules

1. PR title format: `feat: add moderator shell` / `fix: heartbeat active_seconds clamp`
2. Every PR must pass: `tsc --noEmit`, `lint`, `test:run`, `build`.
3. Link to the relevant GitHub Issue.
4. If you change an API endpoint signature, update [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) in the same PR.
5. If you add a new DB table or column, update [[Database](https://claude.ai/chat/Database)](Database).
6. No PR merges its own code — always get a review.

---

## Coding standards

### Frontend
- **Feature-first**: new code goes in `src/features/<domain>/`. If it's shared across features, it goes in `src/shared/`.
- **No direct `fetch` calls**: always use `apiClient.ts` → `api()` or `apiFetch()`.
- **No localStorage for new features**: use backend APIs. localStorage is legacy.
- **No `any`**: TypeScript `any` must be justified with a comment.
- **Hooks must declare all deps**: `react-hooks/exhaustive-deps` is set to `error`. Every `useEffect` dep must be explicit.
- **Shadcn/ui**: never edit files in `src/components/ui/`. Run `npx shadcn-ui add <component>` to add primitives.

### Backend
- All endpoints protected by `Depends(get_verified_user)` unless explicitly public.
- Admin endpoints protected by `Depends(get_admin_user)`.
- All error responses: `raise HTTPException(status_code=..., detail="...")`
- Never trust user-supplied identity: extract `user_id` from the JWT via the dependency, never from the request body.
- All point transactions use a `source_id` for idempotency — never skip this.
- Run `python -m py_compile routers/<file>.py` before committing to catch syntax errors.

---

## Testing expectations

### Before every commit
```bash
npm run test:run      # must be 0 failures
npx tsc --noEmit      # must be 0 errors
npm run lint          # must be 0 new errors
```

### When adding a new feature
- Add at least one happy-path test for new utility functions (`src/lib/__tests__/`).
- Add at least one hook test with MSW mocking for new TanStack Query hooks (`src/features/<domain>/hooks/__tests__/`).
- Document any new test data requirements.

### Backend tests (target state)
A `server/tests/` pytest suite does not exist yet. When you build it:
- Use `pytest` + `httpx` + `pytest-asyncio`.
- Each router file should have a corresponding test file.
- Use a separate Neon branch or in-memory SQLite for test isolation.
- All endpoints that write to DB must be tested for ownership validation (another user's resource → 404).

---

## Adding a new feature

1. Create `src/features/<domain>/` with subfolders: `api/`, `components/`, `hooks/`, `pages/` as needed.
2. Add the service in `api/<domain>Service.ts` — calls `apiClient.ts`.
3. Add TanStack Query hooks in `hooks/use<Domain>.ts`.
4. Add route in `src/app/router/index.tsx`.
5. Add backend router in `server/routers/<domain>.py`.
6. Mount the router in `server/main.py`.
7. Add any new DB tables to `server/models.py` (they'll be auto-created on next server start).
8. Update [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) and [[Database](https://claude.ai/chat/Database)](Database) wiki pages.
9. Add to `BACKEND_TASKS.md` if the endpoint is planned but not yet implemented.

---

## Commit message format

```
<type>(<scope>): <short description>

[optional body]
[optional footer: Closes #<issue>]
```

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, `perf`

Examples:
```
feat(gamification): add course completion celebration modal
fix(auth): handle SameSite=lax in production cookie
chore(deps): upgrade pdfjs-dist to 4.x
docs(wiki): update API reference for /me/tasks
```
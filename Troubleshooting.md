---

## Local setup

### "Majors dropdown is empty"
The database hasn't been seeded.
```bash
cd server && python seed.py
```
If it still shows empty, check that the backend is running and the Vite proxy is forwarding requests correctly (`vite.config.ts` should proxy `/api` to `localhost:8000`).

---

### "401 on every API call after sign-in"
**Check 1:** Auth0 M2M credentials. The M2M app must be authorised for the Auth0 Management API with scopes `create:users`, `read:users`, `delete:users`. Re-check in the Auth0 dashboard.

**Check 2:** `AUTH0_AUDIENCE` must exactly match the API identifier you created in Auth0.

**Check 3:** The `auth_token` cookie may not be set because `Secure=true` only works over HTTPS. In development, `ENVIRONMENT` should be `development` so the cookie is set without Secure.

---

### "403 — Email not verified"
Auth0 sends a verification email on sign-up. Check spam folder. To manually verify for local testing:
```bash
# Using Auth0 Management API
curl -X PATCH https://<domain>/api/v2/users/<user_id> \
  -H "Authorization: Bearer <management_token>" \
  -H "Content-Type: application/json" \
  -d '{"email_verified": true}'
```

---

### "500 on file upload"
**Check 1:** `GOOGLE_APPLICATION_CREDENTIALS` path. It defaults to `gcp_key.json` relative to `server/`. Verify the file exists at `server/gcp_key.json`.

**Check 2:** The GCS service account must have the **Storage Admin** role (or at minimum **Storage Object Creator**) on the bucket.

**Check 3:** Check the backend console for `FATAL GCS ERROR:` output.

---

### "PDF viewer shows blank / loading spinner forever"
The backend streams PDFs via `GET /files/{id}/stream`. If the signed URL or stream endpoint fails, the viewer stays on the loading state.

**Check 1:** Open DevTools → Network tab → look for the `/files/{id}/stream` request. If it's 404, the material's `file_url` path in the database may be wrong.

**Check 2:** If it's 500, check backend console for `GCS Stream Error:`.

**Check 3:** `pdfjs-dist` worker version must match the installed package. If you see a `Failed to fetch dynamically imported module` error, run `npm install` again to ensure consistent versions.

---

### "Courses not filtering by year"
The `year_id` field is an integer in the DB but the frontend may pass it as a string from URL params. Check that `useCourses` passes `yearId` as a number to the catalog service.

---

### "Tasks disappear on page reload"
Tasks are now fully backed by the API (`/me/tasks`). If they disappear, the API call is failing silently.
- Check DevTools → Network for `GET /me/tasks` response.
- Ensure the auth cookie is present (sign out and sign in again if needed).

---

### "AI assistant returns 'The AI Tutor is currently unavailable'"
This is the 503 fallback when Gemini fails after 3 retries.

**Check 1:** `GEMINI_API_KEY` is valid and not expired.

**Check 2:** Free-tier rate limit (15 RPM). If multiple users are chatting simultaneously, requests may be throttled. Consider upgrading the API tier.

**Check 3:** The material must have been embedded. Check the backend console for `[EMBED] ✅ Done!` after the file was approved. If there are no chunks in `material_chunks` for that file, the AI has no context to work with — it will attempt to answer from an empty system prompt.

---

### "Completion XP awarded but score shows wrong number"
The `activeSeconds` field in the heartbeat is cumulative (total seconds since session start). If the frontend is sending per-interval seconds instead of the running total, the score formula will produce the wrong result. Check `useViewerSession.ts` — `activeSecondsRef.current` should be incrementing by 5 each heartbeat, not resetting.

---

### "Admin bulk approve: 'Bulk approval is limited to 10 files'"
This is by design — the Gemini free tier allows 15 RPM, and each approval triggers a background embedding job. Select ≤10 requests, approve, wait 60 seconds, then approve the next batch.

---

### "Settings reset after page reload"
`GET/PATCH /api/me/settings` is not yet implemented. Settings (except theme and language) are session-only and will reset on reload. This is a known gap — avoid setting critical preferences until the backend endpoint is built.

---

### "Course completion modal doesn't show a quote"
The `motivational_quotes` table may not exist in the database (it is specified in the gamification spec but is not in `models.py`). Create it manually:

```sql
CREATE TABLE motivational_quotes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    text TEXT NOT NULL,
    author TEXT,
    is_active BOOLEAN NOT NULL DEFAULT true
);

INSERT INTO motivational_quotes (text, author) VALUES
    ('The expert in anything was once a beginner.', NULL),
    ('Every file you opened was a door you unlocked.', NULL),
    ('You just finished what most people never start.', NULL),
    ('Progress is progress, no matter how small — keep going.', NULL),
    ('Rest now. You''ve earned it.', NULL),
    ('One course down. The future version of you thanks you.', NULL);
```

---

## Production

### "Users can't sign up — Auth0 returns 500"
Check if the Auth0 M2M token has expired. The cached token in `get_auth0_admin()` refreshes every 50 minutes. If the server has been running for days without a restart, the token may be stale in edge cases. Restart the server.

### "GCS trash_bin/ is filling up"
The lifecycle rule that auto-deletes files older than 3 days must be configured manually in the GCS console. It is not set up by code. Go to GCS → your bucket → Lifecycle → Add rule: `Delete objects`, condition: `Age 3 days`, filter prefix: `trash_bin/`.

### "Leaderboard shows wrong points"
`users.total_points` is a denormalised counter. To recalculate it from the ledger:
```sql
UPDATE users u
SET total_points = COALESCE((
    SELECT SUM(amount) FROM points_transactions WHERE user_id = u.id
), 0);
```
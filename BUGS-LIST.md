Searched for files: *.md
Viewed memory.md:1-240
Viewed BACKEND_UPDATES.md:1-216

Here is a complete, organized list of all bugs that have been fixed on the GeeksHub project, compiled from the [.md](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/README.md:0:0-0:0) files and conversation history:

---

## ✅ Bugs Fixed — GeeksHub Frontend

### 🔴 Critical Fixes

| # | Bug | Where Fixed |
|---|-----|------------|
| 1 | **Hardcoded `userId: "u1"`** — All file upload requests and user-related operations used a hardcoded string instead of the real logged-in user's ID | [UserUploads.tsx](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/components/pages/UserUploads.tsx:0:0-0:0), `RequestFileModal.tsx`, [Dashboard.tsx](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/components/pages/Dashboard.tsx:0:0-0:0) — now use `useAuth().user.id` |
| 2 | **Hardcoded `DEMO_ADMIN`** — All admin actions (approve, reject, bulk, undo) used `{ id: "admin1", name: "Admin User" }` instead of the real admin | `useRequests.ts`, `AdminShell.tsx`, [requestService.ts](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/services/requestService.ts:0:0-0:0) — now use `useAuth()` |
| 3 | **Dashboard greeting hardcoded to "Deena"** — The welcome greeting was a static name instead of the logged-in user's name | [Dashboard.tsx](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/components/pages/Dashboard.tsx:0:0-0:0) — now uses `user?.displayName` |
| 4 | **Token not cleared on Sign Out** — `signOut()` only cleared one key from `localStorage`, leaving stale tokens | `AuthContext.tsx` — now clears both `mock_user_session` and `token` |

### 🟡 Architectural Fixes

| # | Bug | Where Fixed |
|---|-----|------------|
| 5 | **Duplicate Recent Files system** — There were two parallel implementations of recent files tracking that could diverge | `hooks/useRecentFiles.ts` **deleted**. Only [queries/useFiles.ts](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/queries/useFiles.ts:0:0-0:0) (TanStack Query hook) remains |
| 6 | **`useYears` enabled logic bug** — The `enabled` flag was using `!!majorId \|\| true` which is always `true` and bypassed the intended conditional fetching | `useCatalog.ts` — fixed to `enabled: true` with `staleTime: Infinity` |
| 7 | **React crash on Pydantic validation errors** — When FastAPI returned an array of validation errors (e.g., `[{ "msg": "..." }]`), the frontend tried to render the array object directly as a React child, causing a crash | [authService.ts](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/services/authService.ts:0:0-0:0) — now safely maps and extracts the error message string |
| 8 | **[requestService.ts](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/services/requestService.ts:0:0-0:0) had hardcoded default `adminName` params** — Functions like [approveRequest](cci:1://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/services/requestService.ts:172:0-218:2) had `adminName = DEMO_ADMIN.name` as a default parameter | All 6 service functions updated to require explicit `adminName` argument |

### 🟢 UX / Form Fixes

| # | Bug | Where Fixed |
|---|-----|------------|
| 9 | **Sign In form missing password visibility toggle** | `SignInForm.tsx` — added "eye" icon toggle |
| 10 | **Sign Up form missing major selection** — Students couldn't select their major during registration | `SignUpForm.tsx` — added major dropdown fed by `useMajors()` hook |
| 11 | **No "Remember Me" functionality** | `SignInForm.tsx` — added "Remember Me" checkbox |
| 12 | **Major dropdown in Course Library showed raw IDs** — After auto-fetching the user's major, the dropdown showed the UUID instead of the major's display name | [Courses.tsx](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/components/pages/Courses.tsx:0:0-0:0) — now maps `majorId` to `major.name` using the `useMajors()` hook |
| 13 | **Course Library didn't auto-lock to user's major** — The user had to manually re-select their major every time | [Courses.tsx](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/components/pages/Courses.tsx:0:0-0:0) — now reads `useAuth().user.majorId` on mount and pre-selects the correct dropdown value |

---

### 🔵 Still Open (Not Yet Fixed)

| # | Issue |
|---|-------|
| 1 | Admin approval flow **deletes** file metadata instead of moving it to a `files` table |
| 2 | No `GET /api/v1/files` endpoint — the course materials view still uses mock data |
| 3 | `Adobe PDF Embed clientId` is hardcoded in [FileViewer.tsx](cci:7://file:///c:/Users/Lenovo/Documents/Programming%20projects/GeeksHub/GeeksHub/src/components/viewer/FileViewer.tsx:0:0-0:0) |
| 4 | `MyPath.tsx` is still a placeholder page with no real functionality |
| 5 | `requestPasswordReset` function is still a mock with `delay()` — backend not implemented |
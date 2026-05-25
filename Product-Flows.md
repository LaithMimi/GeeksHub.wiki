# Product Flows

End-to-end journeys mapped to screens → API calls → database writes. Use this page when you need to understand what actually happens when a user does something.

---

## Flow 1: Student uploads a file

**Screen**: Course Library or `/uploads` → `RequestFileModal` (4 steps)

```
1. Student selects major → year → semester → course → lecturer → type → title
2. Uploads PDF (validated: extension + MIME type + magic bytes; max 15 MB)
3. Frontend: POST /courses/{course_id}/upload (multipart/form-data)

Backend:
    → validate_uploaded_file() — rejects executables, wrong MIME, oversized
    → Rate check: ≤ 10 uploads/student/hour
    → Upload file to GCS: pending_uploads/<name>_<4chars>.<ext>
    → INSERT file_requests (status='pending', file_url=gcs_path)

4. File appears in student's "My Uploads" with status "Pending"
```

**DB writes**: `file_requests` (INSERT)

---

## Flow 2: Admin reviews and approves

**Screen**: `/admin/requests` → `ModerationQueue` → `RequestDetailSheet`

```
1. Admin opens pending request, previews PDF via signed URL (1h expiry)
2. Clicks "Approve"
3. Frontend: POST /admin/requests/{id}/approve

Backend (in one DB transaction):
    → Move file in GCS: pending_uploads/ → <CourseName>/<filename>
    → INSERT materials (same id as file_request)
    → INSERT points_transactions (amount=+25, source_id="approved:<request_id>")
    → UPDATE users SET total_points += 25 WHERE id = uploader_id
    → UPDATE file_requests SET status = 'approved'
    → INSERT audit_logs (action='approve', actor_id=admin_id, target_ids=[request_id])
    → background_tasks: embed_single(material_id, gcs_path)
        → Download PDF → chunk → embed via Gemini → store material_chunks

4. File is now live in the course library
5. Uploader sees +25 XP and file status becomes "Approved"
```

**DB writes**: `materials`, `points_transactions`, `users.total_points`, `file_requests.status`, `audit_logs`, `material_chunks`

---

## Flow 3: Student studies a file (gamification)

**Screen**: `/courses/:id/files/:id` → `FilePage` → `FileViewer`

```
1. FilePage loads → FileShell fetches GET /files/{fileId}
2. FileViewer fetches GET /files/{fileId}/stream → GCS PDF bytes → blob URL
3. React renders PDF via react-pdf

Viewer session lifecycle:
    → On mount: POST /me/viewer/session-start { file_id }
        → INSERT file_viewing_sessions (active_seconds=0, is_complete=false)
        → required_active_seconds = total_pages × 45 × 0.60

    → Every 5 seconds (heartbeat): POST /me/viewer/heartbeat
        { session_id, visited_pages: [...], active_seconds: <cumulative> }
        → Plausibility check: active_seconds ≤ elapsed wall-clock time
        → Merge visited_pages (union with stored set)
        → completion_score = (visited/total) × min(active/required, 1.0)
        → If score ≥ 0.85 and not yet complete:
            → SET is_complete = true
            → INSERT points_transactions (amount=+10, source_id="view_<session_id>")
            → UPDATE users.total_points += 10
            → UPSERT user_course_activities (files_completed++)

    → On unmount: POST /me/viewer/session-end

4. Toast: "File Completed! +10 Points"
5. If all files in course complete:
    → INSERT points_transactions (amount=+90, source_id="course_complete:<user>:<course>")
    → Course completion celebration modal with motivational quote
```

**DB writes**: `file_viewing_sessions`, `points_transactions`, `users.total_points`, `user_course_activities`, `user_recent_files`

---

## Flow 4: Student uses the AI assistant

**Screen**: `FilePage` → `AssistantPanel` (right panel alongside PDF)

```
1. Student types a question (or selects PDF text → clicks "Ask AI")
2. Frontend: POST /assistant/chat { fileId, message, history[-10] }

Backend:
    → Fetch all material_chunks for fileId (ordered by page_number)
    → Build system prompt with full document text
    → If document > 135k chars: use/create Gemini Context Cache (1h TTL)
    → Create Gemini chat session with search_course_knowledge tool enabled

    Direct answer (document contains the answer):
        → Gemini responds from injected context

    RAG search (cross-material question):
        → Gemini calls search_course_knowledge(query, course_id)
        → Embed query via gemini-embedding-001
        → SELECT material_chunks WHERE course_id = X ORDER BY cosine_distance LIMIT 5
        → Gemini synthesises answer from retrieved chunks
        → agentAction: "tool_used"

3. Response streams back to AssistantPanel
4. Student can Copy or Pin to sticky-notes board
5. PIN: POST /me/notes?fileId=<id> — saves to user_notes table
```

**DB writes**: `user_notes` (on pin)

---

## Flow 5: Admin rejects and student withdraws

**Rejection:**
```
Admin clicks Reject → selects reason → confirms
    → POST /admin/requests/{id}/reject { note: "..." }
    → Move file: pending_uploads/ → trash_bin/
    → UPDATE file_requests SET status='rejected', admin_note=...
    → INSERT audit_logs
    → GCS lifecycle rule deletes trash_bin/ files after 3 days
```

**Student withdrawal (pending only):**
```
Student clicks Delete on a pending request
    → DELETE /me/requests/{id}
    → Backend validates ownership (user_id must match JWT)
    → DELETE file from GCS pending_uploads/
    → DELETE file_requests row
```

---

## Flow 6: Task scheduling

**Screen**: `Dashboard` → `LearningPlan`

```
Drag on empty schedule row:
    → Mouse events capture dateStr, startHour, duration
    → AddTaskModal opens with pre-filled date/time
    → Student fills title + priority → submit
    → POST /me/tasks { title, date, priority, startHour, duration }
    → INSERT user_tasks
    → TanStack Query invalidates ["my-tasks"] → list refreshes

Drag existing task block:
    → handleTaskMouseDown captures task + grab offset
    → handleMouseMove updates ghost preview position
    → handleMouseUp → PATCH /me/tasks/{id} { date, startHour }
    → UPDATE user_tasks
```

**DB writes**: `user_tasks`

---

## State transitions

### FileRequest status
```
pending → approved  (POST /admin/requests/{id}/approve)
pending → rejected  (POST /admin/requests/{id}/reject)
approved → pending  (POST /admin/requests/{id}/undo-approve)
rejected → pending  (POST /admin/requests/{id}/undo-reject)
```

### UserCourseActivity status
```
not_started → exploring  (1+ files complete)
exploring → engaged      (≥50% of course files complete)
engaged → completed      (100% of course files complete)
```

### FileViewingSession
```
is_complete: false → true  (completion_score ≥ 0.85, via heartbeat)
true → true                (idempotent; no further writes)
```
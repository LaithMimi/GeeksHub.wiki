<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Reference</h1>
<p>Base URL: <code>/api/v1</code><br>
Auth: HTTP-only cookie <code>auth_token</code> (set by <code>/signin</code>). Send <code>credentials: "include"</code> on all requests.<br>
Responses: JSON. Keys are <code>snake_case</code> from the server; <code>apiClient.ts</code> converts to <code>camelCase</code> automatically for the frontend.<br>
Errors: <code>{ "detail": "message" }</code> with standard HTTP status codes.</p>
<hr>
<h2>Authentication</h2>
<h3>POST <code>/signup</code></h3>
<p>Create a new account. Restricted to <code>@post.jce.ac.il</code> email domain.</p>
<p><strong>Body:</strong></p>
<pre><code class="language-json">{
  "username": "Laith Mimi",
  "email": "laith@post.jce.ac.il",
  "password": "SecurePass1!",
  "password_confirm": "SecurePass1!",
  "major_id": "uuid"
}
</code></pre>
<p>Password policy: ≥8 chars, 1 uppercase, 1 number, 1 special character.</p>
<p><strong>Response:</strong> <code>200</code> — <code>User</code> object. Email verification email sent by Auth0.</p>
<hr>
<h3>POST <code>/signin</code></h3>
<p>Sign in. Sets the <code>auth_token</code> HttpOnly cookie.</p>
<p><strong>Body:</strong></p>
<pre><code class="language-json">{ "email": "...", "password": "...", "remember_me": false }
</code></pre>
<p><code>remember_me: true</code> extends cookie lifetime to 30 days (default: 24h).</p>
<p><strong>Response:</strong> <code>200</code> — <code>{ "user": User }</code><br>
<strong>Errors:</strong> <code>401</code> wrong password / <code>403</code> email not verified / <code>404</code> account not found</p>
<hr>
<h3>POST <code>/signout</code></h3>
<p>Clears the <code>auth_token</code> cookie.</p>
<p><strong>Response:</strong> <code>200</code> — <code>{ "message": "Logged out successfully" }</code></p>
<hr>
<h3>POST <code>/forgot-password</code></h3>
<p>Triggers Auth0 password reset email. Always returns success (prevents email enumeration).</p>
<p><strong>Body:</strong> <code>{ "email": "..." }</code></p>
<p><strong>Response:</strong> <code>200</code> — generic success message</p>
<hr>
<h3>GET <code>/me</code></h3>
<p>Returns the current user's profile derived from the JWT cookie. Used by the frontend boot reconciliation to verify role server-side.</p>
<p><strong>Response:</strong> <code>200</code> — <code>User</code><br>
<strong>Errors:</strong> <code>401</code> no cookie / <code>403</code> user not in local DB</p>
<hr>
<h2>Catalog (all require auth)</h2>
<h3>GET <code>/majors</code></h3>
<p>Returns all majors. Cached indefinitely in frontend.</p>
<h3>GET <code>/types</code></h3>
<p>Returns all material types (Slides, Exam, Lecture Notes, etc.).</p>
<h3>GET <code>/years</code></h3>
<p>Returns static year labels: <code>[{ id: "1", label: "Freshman (Year 1)" }, ...]</code></p>
<h3>GET <code>/semesters</code></h3>
<p>Returns static semester labels.</p>
<h3>GET <code>/courses</code></h3>
<p><strong>Query params:</strong> <code>major_id</code> (UUID), <code>year_id</code> (int), <code>query</code> (string)</p>
<p>Returns matching courses. Requires auth.</p>
<h3>GET <code>/courses/{course_id}</code></h3>
<p>Single course. Returns <code>404</code> if not found.</p>
<h3>GET <code>/lecturers</code></h3>
<p><strong>Query param:</strong> <code>course_id</code> (optional; currently returns all regardless)</p>
<hr>
<h2>Files (all require auth)</h2>
<h3>GET <code>/files</code></h3>
<p><strong>Query params:</strong> <code>course_id</code>, <code>type_id</code>, <code>lecturer_id</code>, <code>search</code></p>
<p>Returns approved materials. Empty array if <code>course_id</code> not provided.</p>
<h3>GET <code>/files/{file_id}</code></h3>
<p>Returns file metadata + a 15-minute GCS signed <code>download_url</code>.</p>
<h3>GET <code>/files/{file_id}/stream</code></h3>
<p>Streams raw PDF bytes via GCS proxy. Used by the PDF viewer.</p>
<hr>
<h2>File Upload (requires auth)</h2>
<h3>POST <code>/courses/{course_id}/upload</code></h3>
<p><strong>Content-Type:</strong> <code>multipart/form-data</code></p>

Field | Type | Required
-- | -- | --
title | string | Yes
academic_year | int (1–4) | Yes
material_year | int (e.g. 2023) | Yes
type_id | UUID | Yes
lecturer_id | UUID | Yes
notes | string | No
file | binary | Yes

</body></html><!--EndFragment-->
</body>
</html>
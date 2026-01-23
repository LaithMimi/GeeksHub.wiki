# תכנון הפרויקט - GeeksHub

**תאריכי הפרויקט:** 24/12/2025 - 01/07/2026  
**משך הפרויקט:** ~27 שבועות (13 ספרינטים דו-שבועיים)  
**מתודולוגיה:** Agile/Scrum עם ספרינטים של שבועיים  

---

## לוח זמנים - ספרינטים דו-שבועיים

### 📅 Sprint 1: 24/12/2025 - 06/01/2026
**שלב:** תכנון ופיתוח UI בסיסי  

**מטרות:**
- הקמת תשתית Frontend (React + TypeScript + Vite)
- יצירת מבנה רכיבים בסיסי (Layout, Router)
- פיתוח רכיבי Auth (SignIn, Reset Password)
- תכנון ארכיטקטורת Backend (PRD, מודלים)

**תוצרים:**
- תשתית פרויקט פעילה
- מסכי Authentication בסיסיים
- מסמכי תכנון

### 📅 Sprint 2: 07/01/2026 - 20/01/2026
**שלב:** פיתוח Dashboard ומערכת Courses  

**מטרות:**
- פיתוח Dashboard אישי לסטודנטים
- מערכת Pinned Courses (Local Storage)
- עמוד רשימת קורסים (Courses)
- CourseShell + ניווט פנימי (Materials/Notes/Exams)

**תוצרים:**
- דשבורד פונקציונלי
- מערכת ניהול קורסים
- רכיב FileViewer לתצוגת PDF

### 📅 Sprint 3: 21/01/2026 - 03/02/2026
**שלב:** פורטל Admin ותשתית Backend  

**מטרות:**
- פיתוח AdminShell + Moderation Queue
- הקמת תשתית Backend (Node.js/Python + Database)
- יישום API בסיסי (Auth, Users)
- הגדרת Supabase/PostgreSQL Schema

**תוצרים:**
- פורטל Admin פונקציונלי (Mock Data)
- Backend Server ראשוני
- חיבור DB

### 📅 Sprint 4: 04/02/2026 - 17/02/2026
**שלב:** אינטגרציה Frontend-Backend  

**מטרות:**
- חיבור Auth למערכת אמת (JWT/Session)
- API Endpoints לקורסים וקבצים
- החלפת Mock Data ב-Real API Calls
- ניהול State עם TanStack Query

**תוצרים:**
- מערכת משולבת Frontend-Backend
- Authentication פעיל
- API תפעולי

### 📅 Sprint 5: 18/02/2026 - 03/03/2026
**שלב:** מערכת העלאות וניהול קבצים  

**מטרות:**
- יישום Upload API (S3/Cloudinary/Local Storage)
- תהליך Moderation: Upload → Pending → Approve/Reject
- Audit Log למעקב פעולות Admin
- RequestService Integration

**תוצרים:**
- מערכת העלאות פעילה
- תהליך אישור תוכן
- לוג ביקורת

### 📅 Sprint 6: 04/03/2026 - 17/03/2026
**שלב:** AI Assistant ו-Search  

**מטרות:**
- חיבור AssistantPanel ל-AI API (OpenAI/Anthropic)
- יישום חיפוש בתוך קבצים (Vector Search/Elasticsearch)
- שמירת הקשר שיחה (Chat History)
- הצגת מקורות (Source Citations)

**תוצרים:**
- עוזר AI פעיל
- מנוע חיפוש
- מעקב היסטוריית שיחה

### 📅 Sprint 7: 18/03/2026 - 31/03/2026
**שלב:** Responsive Design ו-UX Improvements  

**מטרות:**
- Responsive Design לכל המסכים (320px-4K)
- תמיכת RTL מלאה בעברית
- שיפורי נגישות (WCAG 2.1 Level A)
- אופטימיזציה לביצועים (Bundle Size)

**תוצרים:**
- UI מלא responsive
- תמיכה במכשירים ניידים
- ציונים משופרים ב-Lighthouse

### 📅 Sprint 8: 01/04/2026 - 14/04/2026
**שלב:** בדיקות ו-QA  

**מטרות:**
- כתיבת Unit Tests למרכיבים קריטיים
- Integration Tests ל-API
- בדיקות Cross-Browser (Chrome/Firefox/Safari/Edge)
- בדיקות שליליות (Negative Testing)

**תוצרים:**
- Test Coverage > 60%
- דוח בדיקות QA
- תיקון באגים

### 📅 Sprint 9: 15/04/2026 - 28/04/2026
**שלב:** ביצועים ואבטחה  

**מטרות:**
- Load Testing (500 משתמשים מקבילים)
- Performance Optimization (API < 500ms)
- בדיקות אבטחה (Penetration Testing)
- הרצת OWASP ZAP

**תוצרים:**
- דוח Performance
- תיקוני אבטחה
- אופטימיזציות DB

### 📅 Sprint 10: 29/04/2026 - 12/05/2026
**שלב:** פיצ'רים נוספים (Stretch Goals)  

**מטרות:**
- מערכת Notes (אישיים/שיתופיים)
- מאגר מבחנים (Past Exams)
- מערכת Reputation/Badges
- התראות Push (Notifications)

**תוצרים:**
- תכונות מתקדמות
- שיפור מעורבות משתמשים

### 📅 Sprint 11: 13/05/2026 - 26/05/2026
**שלב:** הכנה ל-Production  

**מטרות:**
- הגדרת CI/CD Pipeline (GitHub Actions)
- Docker Containers ל-Deployment
- הגדרת Production Environment (AWS/Vercel)
- Monitoring ו-Logging (Sentry, CloudWatch)

**תוצרים:**
- סביבת Production מוכנה
- תהליך Deploy אוטומטי

### 📅 Sprint 12: 27/05/2026 - 09/06/2026
**שלב:** Beta Testing ו-Feedback  

**מטרות:**
- הרצת Beta עם 50-100 משתמשים
- איסוף Feedback וניתוח שימוש
- תיקון באגים קריטיים
- שיפורים לפי פידבק

**תוצרים:**
- דוח Beta Testing
- Bug Fixes
- תיעוד משתמש

### 📅 Sprint 13: 10/06/2026 - 01/07/2026
**שלב:** השקה (Launch) ותחזוקה  

**מטרות:**
- השקה רשמית (Production Launch)
- מעקב פעילות ומשתמשים
- תמיכה טכנית
- תכנון Sprint 14+ (Post-Launch)

**תוצרים:**
- GeeksHub LIVE 🚀
- דוח סיום פרויקט
- תכנית תחזוקה

---

## 📊 סיכום Milestones עיקריים

| תאריך | Milestone |
|------:|-----------|
| 06/01/2026 | ✅ תשתית Frontend + Auth |
| 20/01/2026 | ✅ Dashboard + Courses (נקודה נוכחית) |
| 03/02/2026 | Backend + Admin Panel |
| 17/02/2026 | Frontend-Backend Integration |
| 03/03/2026 | מערכת העלאות |
| 17/03/2026 | AI Assistant |
| 31/03/2026 | Responsive + UX Ready |
| 14/04/2026 | QA Complete |
| 28/04/2026 | Performance + Security |
| 26/05/2026 | Production Ready |
| 09/06/2026 | Beta Complete |
| 01/07/2026 | 🚀 LAUNCH |

---

## 🎯 KPIs להצלחת הפרויקט

- Code Coverage: > 60% Unit + Integration Tests
- Performance: Page Load < 2s, API Response < 500ms
- Uptime: 99.5% זמינות
- User Satisfaction: Beta NPS Score > 40
- Load Capacity: תמיכה ב-500 משתמשים מקבילים

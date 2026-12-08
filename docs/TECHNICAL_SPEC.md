# 🔧 Đặc Tả Kỹ Thuật — LMS EdTech Platform

> **Mục đích**: Tài liệu đặc tả kỹ thuật chi tiết bao gồm database schema, API specification, server actions, environment variables, hooks, migration rules, và các rủi ro kiến trúc đã biết.
>
> **Last updated**: 2026-09-09

---

## 1. Database Schema (Supabase PostgreSQL)

### 1.1 Sơ đồ quan hệ lõi (ER Diagram)

```mermaid
erDiagram
    users ||--o| profiles : has
    users ||--o{ parent_students : "parent_id"
    users ||--o{ parent_students : "student_id"
    courses ||--o{ classes : contains
    users ||--o{ classes : "teacher_id"
    classes ||--o{ enrollments : has
    users ||--o{ enrollments : "student_id"
    classes ||--o{ class_schedules : schedules
    classes ||--o{ class_sessions : sessions
    classes ||--o{ course_items : content_tree
    course_items ||--o| item_contents : content
    classes ||--o{ exams : has
    exams ||--o{ exam_submissions : receives
    classes ||--o{ homework : has
    homework ||--o{ homework_submissions : receives
    class_sessions ||--o{ attendance_records : records
    users ||--o{ payments : "student_id"
    invoices ||--o{ payments : paid_by
    classes ||--o{ announcements : "class_id"
    users ||--o{ notifications : "user_id"
    classes ||--o{ fee_plans : "class_id"
    fee_plans ||--o{ invoices : generates
```

### 1.2 Nhóm bảng chính (11 nhóm)

#### 📌 Nhóm 1: Identity & RBAC
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `users` | Tài khoản người dùng | `id`, `email`, `role` (admin/teacher/student/parent), `invite_code` |
| `profiles` | Hồ sơ chi tiết | `user_id`, `full_name`, `avatar_url`, `phone` |
| `parent_students` | Quan hệ phụ huynh-học sinh | `parent_id`, `student_id`, `status` |

#### 📌 Nhóm 2: Academic (Học vụ)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `courses` | Khóa học | `id`, `name`, `description`, `status` |
| `classes` | Lớp học | `id`, `course_id`, `teacher_id`, `name`, `status` |
| `enrollments` | Ghi danh | `id`, `class_id`, `student_id`, `status` |

#### 📌 Nhóm 3: Scheduling (Lịch)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `rooms` | Phòng học | `id`, `name`, `capacity` |
| `class_schedules` | Lịch học cố định | `class_id`, `room_id`, `day_of_week`, `start_time`, `end_time` |
| `class_sessions` | Buổi học cụ thể | `class_id`, `session_date`, `status`, `substitute_teacher_id` |
| `teacher_leave_requests` | Xin nghỉ giáo viên | `teacher_id`, `session_id`, `status`, `reason` |

#### 📌 Nhóm 4: Content (Học liệu)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `class_sections` | Section trong cây nội dung | `class_id`, `title`, `order` |
| `lessons` | Bài học | `section_id`, `title`, `order` |
| `course_items` | Item trong cây nội dung | `class_id`, `parent_id`, `type`, `order` |
| `item_contents` | Nội dung chi tiết | `item_id`, `content_type` (video/document/link/quiz), `content_data` |
| `teacher_resources` | Ngân hàng tài nguyên | `teacher_id`, `file_url`, `type` |
| `student_progress` | Tiến độ học | `student_id`, `item_id`, `completed`, `last_accessed` |

#### 📌 Nhóm 5: Assessment (Kiểm tra)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `assignments` | Bài tập gốc | `class_id`, `title`, `type` |
| `questions` | Câu hỏi | `assignment_id`, `content`, `options`, `correct_answer` |
| `submissions` | Bài nộp gốc | `assignment_id`, `student_id`, `score` |
| `homework` | Bài tập về nhà | `class_id`, `title`, `due_date`, `type` |
| `homework_submissions` | Bài nộp homework | `homework_id`, `student_id`, `score`, `file_url` |
| `exams` | Bài kiểm tra | `class_id`, `title`, `duration`, `questions` (JSON) |
| `exam_submissions` | Bài nộp exam | `exam_id`, `student_id`, `answers`, `score` |
| `quiz_attempts` | Lịch sử làm quiz | `student_id`, `quiz_id`, `score`, `answers` |

#### 📌 Nhóm 6: Progress & Grades
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `student_class_stats` | Thống kê theo lớp | `student_id`, `class_id`, `avg_score`, `attendance_rate` |
| `grade_reports` | Báo cáo điểm | `student_id`, `class_id`, `period`, `grades` |
| `grade_notifications` | Thông báo điểm | `student_id`, `grade_report_id`, `sent_at` |
| `student_reviews` | Nhận xét giáo viên | `student_id`, `class_id`, `teacher_id`, `content` |

#### 📌 Nhóm 7: Attendance (Điểm danh)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `attendance_sessions` | Phiên điểm danh | `class_id`, `session_date`, `teacher_id`, `status` |
| `attendance_records` | Bản ghi điểm danh | `session_id`, `student_id`, `status` (present/absent/late/excused) |
| `absence_requests` | Đơn xin nghỉ | `student_id`, `parent_id`, `session_id`, `reason`, `status` |

#### 📌 Nhóm 8: Gamification (Điểm thưởng)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `student_points` | Điểm tích lũy | `student_id`, `class_id`, `points`, `type` |
| `attendance_points` | Điểm chuyên cần | `student_id`, `class_id`, `points` |
| `student_achievements` | Thành tích | `student_id`, `achievement_type`, `earned_at` |

#### 📌 Nhóm 9: Communication (Giao tiếp)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `announcements` | Thông báo | `class_id`, `author_id`, `title`, `content`, `type` |
| `announcement_reads` | Đã đọc tracking | `announcement_id`, `user_id`, `read_at` |
| `notifications` | Notification cá nhân | `user_id`, `title`, `content`, `is_read`, `type` |
| `discussion_messages` | Tin nhắn thảo luận | `class_id`, `user_id`, `content` |
| `feedback` | Phản hồi cũ | — |
| `user_feedback` | Phản hồi mới | `user_id`, `type`, `content`, `status` |
| `surveys` | Khảo sát | `title`, `target_role`, `status` |
| `survey_questions` | Câu hỏi khảo sát | `survey_id`, `question`, `type` |
| `survey_responses` | Trả lời khảo sát | `survey_id`, `user_id`, `answers` |

#### 📌 Nhóm 10: Finance (Tài chính)
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `fee_plans` | Kế hoạch học phí | `class_id`, `amount`, `billing_cycle` |
| `fee_schedules` | Lịch thu | `fee_plan_id`, `due_date` |
| `invoices` | Hóa đơn | `student_id`, `fee_plan_id`, `amount`, `status` (pending/paid/overdue) |
| `payments` | Thanh toán | `invoice_id`, `amount`, `method` (stripe/vnpay/transfer), `status`, `transaction_id` |

#### 📌 Nhóm 11: AI & Behavior Analytics
| Bảng | Ý nghĩa | Cột quan trọng |
|---|---|---|
| `ai_analyses` | Kết quả AI tổng quát | `type`, `input_data`, `output_data` |
| `quiz_class_analysis` | Phân tích quiz cả lớp | `exam_id`, `class_id`, `analysis` (JSON) |
| `quiz_individual_analysis` | Phân tích quiz cá nhân | `exam_id`, `student_id`, `knowledge_gaps`, `recommendations` |
| `supplementary_quizzes` | Quiz bổ trợ AI sinh | `analysis_id`, `questions`, `status` |
| `improvement_progress` | Tiến bộ cải thiện | `student_id`, `quiz_id`, `before_score`, `after_score` |
| `improvement_quiz_results` | Kết quả quiz cải thiện | `quiz_id`, `student_id`, `score`, `answers` |
| `class_ai_reports` | Báo cáo AI theo lớp | `class_id`, `report_data` |
| `student_activity_logs` | Log hành vi học tập | `student_id`, `class_id`, `event_type`, `metadata` |
| `user_page_sessions` | Phiên truy cập | `user_id`, `page`, `duration`, `device` |
| `student_behavior_scores` | Điểm hành vi | `student_id`, `score`, `factors` |
| `behavior_alerts` | Cảnh báo sớm | `student_id`, `alert_type`, `severity`, `message` |

---

## 2. Quyền Dữ Liệu Theo Role

### 2.1 Ma trận quyền

| Bảng / Nhóm | Admin | Teacher | Student | Parent |
|---|---|---|---|---|
| `users`, `profiles` | CRUD all | Read own + students in class | Read own | Read own + linked children |
| `courses`, `classes` | CRUD all | Read assigned classes | Read enrolled classes | Read children's classes |
| `enrollments` | CRUD all | Read own classes | Read own | Read children's |
| `class_schedules`, `class_sessions` | CRUD all | CRUD own classes | Read enrolled | Read children's |
| `course_items`, `item_contents` | CRUD all | CRUD own classes | Read enrolled | — |
| `homework`, `exams` | CRUD all | CRUD own classes | Read enrolled | Read children's |
| `*_submissions` | Read all | Read/Grade own classes | CRUD own | Read children's |
| `attendance_*` | CRUD all | CRUD own classes | Read own | Read children's |
| `absence_requests` | Approve/Reject | Read own classes | Read own | CRUD for children |
| `invoices`, `payments` | CRUD all | — | Read own | Read/Pay children's |
| `announcements` | CRUD all | CRUD own classes | Read | Read children's |
| `notifications` | CRUD all | Read own | Read/Mark own | Read own |
| `surveys` | CRUD all | — | Respond | Respond |
| `user_feedback` | Read all | Read relevant | Create own | Create own |
| `student_points`, `achievements` | Read all | CRUD own classes | Read own | Read children's |
| AI analysis tables | Read all | Read own classes | Read own | Read children's |
| Behavior tables | Read all | Read own classes | Read own | Read children's |

### 2.2 RLS Policy Pattern

```sql
-- Ví dụ: Student chỉ đọc submission của mình
CREATE POLICY "Students can read own submissions"
ON exam_submissions FOR SELECT
USING (student_id = auth.uid());

-- Ví dụ: Teacher chỉ đọc submission lớp mình dạy
CREATE POLICY "Teachers can read class submissions"
ON exam_submissions FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM classes
    WHERE classes.id = exam_submissions.class_id
      AND classes.teacher_id = auth.uid()
  )
);

-- Ví dụ: Parent chỉ đọc submission con mình
CREATE POLICY "Parents can read children submissions"
ON exam_submissions FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM parent_students
    WHERE parent_students.parent_id = auth.uid()
      AND parent_students.student_id = exam_submissions.student_id
  )
);
```

> [!WARNING]
> **Audit cần làm**: Tìm và xử lý `DISABLE ROW LEVEL SECURITY`, policy `USING(true)` trên bảng nhạy cảm. Một số migration cũ có policy rộng cần siết lại.

---

## 3. API Specification

### 3.1 Route Handlers (`app/api/`)

#### 3.1.1 Activity APIs
| Method | Route | Mục đích | Auth | Data |
|---|---|---|---|---|
| POST | `/api/activity/log` | Ghi event học tập/hành vi | Student own | `student_activity_logs` |
| POST | `/api/activity/page-session` | Ghi phiên truy cập | User own | `user_page_sessions` |

#### 3.1.2 AI APIs
| Method | Route | Mục đích | Auth | Data |
|---|---|---|---|---|
| POST | `/api/ai` | AI endpoint tổng quát | Kiểm role | — |
| POST | `/api/ai/generate-questions` | Sinh câu hỏi | Teacher/Admin | Exam questions |
| POST | `/api/ai/generate-quiz` | Sinh quiz | Teacher/Admin | Quiz data |
| POST | `/api/ai/generate-supplementary-quiz` | Quiz bổ trợ | Teacher/Admin | `supplementary_quizzes` |
| POST | `/api/ai/analyze-quiz-class` | Phân tích lớp | Teacher/Admin | `quiz_class_analysis` |
| POST | `/api/ai/analyze-quiz-individual` | Phân tích cá nhân | Teacher/Admin | `quiz_individual_analysis` |
| POST | `/api/ai/send-feedback` | Gửi feedback | Teacher/Admin | Notifications |
| POST | `/api/ai/behavior-analysis` | Phân tích hành vi | Teacher/Admin | `student_behavior_scores`, `behavior_alerts` |
| POST | `/api/ai/admin-insights` | Admin insights | Admin | Dashboard data |

#### 3.1.3 Payment APIs
| Method | Route | Mục đích | Auth | Data |
|---|---|---|---|---|
| POST | `/api/payment` | Payment endpoint chung | Kiểm role | — |
| POST | `/api/payment/create` | Tạo payment flow | Parent | `payments` |
| GET | `/api/payment/parent/invoices` | Lấy hóa đơn | Parent | `invoices` |
| POST | `/api/payment/parent/confirm-transfer` | Xác nhận chuyển khoản | Parent | `payments` |
| GET | `/api/payment/admin/data` | Dữ liệu tài chính | Admin | `payments`, `invoices` |
| POST | `/api/payment/admin/actions` | Duyệt payment | Admin | `payments` |
| POST | `/api/payment/stripe/webhook` | Stripe webhook | Verify signature | `payments` |
| GET | `/api/payment/vnpay/ipn` | VNPay IPN | Verify hash | `payments` |

#### 3.1.4 Notification API
| Method | Route | Mục đích | Auth | Data |
|---|---|---|---|---|
| POST | `/api/notifications` | Tạo/gửi notification | Kiểm role | `notifications` |

#### 3.1.5 Improvement Quiz API
| Method | Route | Mục đích | Auth | Data |
|---|---|---|---|---|
| POST | `/api/improvement-quiz/submit` | Nộp quiz cải thiện | Student | `improvement_quiz_results`, `improvement_progress` |

### 3.2 Server Actions (`lib/actions/` — 36 files)

| # | File | Size | Module | Chức năng chính |
|---|---|---|---|---|
| 1 | `academic.ts` | 8KB | Academic | Quản lý courses, classes |
| 2 | `admin.ts` | 5KB | Admin | User management, system config |
| 3 | `admin-announcements.ts` | 16KB | Admin | CRUD announcements (admin-level) |
| 4 | `admin-grades.ts` | 16KB | Admin | Grade overview, reports |
| 5 | `announcement.ts` | 7KB | Communication | CRUD announcements (teacher/class-level) |
| 6 | `attendance.ts` | **77KB** | Attendance | Sessions, records, absence, reports |
| 7 | `attendance-points.ts` | 11KB | Attendance | Points calculation |
| 8 | `behavior-analysis.ts` | **68KB** | AI/Behavior | Metrics, AI analysis, score, alerts |
| 9 | `class-sessions.ts` | 5KB | Schedule | CRUD class sessions |
| 10 | `class-students.ts` | 22KB | Academic | Student enrollment, class stats |
| 11 | `contact.ts` | 2KB | Communication | Contact form |
| 12 | `courseBuilder.ts` | 7KB | Content | Course tree, items, content |
| 13 | `daily-activity.ts` | 2KB | Tracking | Daily activity logs |
| 14 | `discussion.ts` | 4KB | Communication | Discussion messages |
| 15 | `exam.ts` | 19KB | Assessment | CRUD exams, submissions, grading |
| 16 | `feedback.ts` | 9KB | Communication | User feedback CRUD |
| 17 | `gemini-analysis.ts` | 2KB | AI | AI insight helpers |
| 18 | `goals-habits.ts` | 17KB | Student | Goals & habits tracking |
| 19 | `grade-notifications.ts` | 7KB | Communication | Grade notification sending |
| 20 | `homework.ts` | 15KB | Assessment | CRUD homework, submissions |
| 21 | `notifications.ts` | 3KB | Communication | Notification CRUD |
| 22 | `parent-progress.ts` | 20KB | Parent | Child progress data |
| 23 | `parent-views.ts` | 4KB | Parent | Parent view helpers |
| 24 | `parentAnnouncements.ts` | 5KB | Parent | Child announcements |
| 25 | `parentStudent.ts` | **48KB** | Parent | Link student, invite code, all parent-child ops |
| 26 | `point.ts` | 11KB | Gamification | Student points CRUD |
| 27 | `profile.ts` | 7KB | Profile | User profile CRUD |
| 28 | `quiz-analysis.ts` | 19KB | AI/Assessment | Read/save analysis, approve/edit quiz |
| 29 | `resourceBank.ts` | 7KB | Content | Teacher resource bank |
| 30 | `schedule.ts` | **35KB** | Schedule | Rooms, schedules, session generation |
| 31 | `student.ts` | **34KB** | Student | Student dashboard, stats, data |
| 32 | `student-reviews.ts` | 17KB | Assessment | Teacher reviews of students |
| 33 | `surveys.ts` | 23KB | Communication | CRUD surveys, questions, responses |
| 34 | `teacher.ts` | 11KB | Teacher | Teacher dashboard, class management |
| 35 | `teacher-leave.ts` | 20KB | Schedule | Leave requests, substitute management |
| 36 | `teacherStudents.ts` | 5KB | Academic | Teacher-specific student operations |

---

## 4. Environment Variables

### 4.1 Danh sách đầy đủ

```env
# ═══════════════════════════════════════════════════════
# SUPABASE (Database + Auth + Storage + Realtime)
# ═══════════════════════════════════════════════════════
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co          # Public — URL project
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...                      # Public — RLS-protected key
SUPABASE_SERVICE_ROLE_KEY=eyJ...                          # ⛔ SERVER-ONLY — bypass RLS

# ═══════════════════════════════════════════════════════
# AI — Google Gemini (5-key rotation)
# ═══════════════════════════════════════════════════════
GEMINI_API_KEY=AIza...                                    # ⛔ SERVER-ONLY — primary key
GEMINI_API_KEY_1=AIza...                                  # ⛔ SERVER-ONLY — rotation key 1
GEMINI_API_KEY_2=AIza...                                  # ⛔ SERVER-ONLY — rotation key 2
GEMINI_API_KEY_3=AIza...                                  # ⛔ SERVER-ONLY — rotation key 3
GEMINI_API_KEY_4=AIza...                                  # ⛔ SERVER-ONLY — rotation key 4
GEMINI_API_KEY_5=AIza...                                  # ⛔ SERVER-ONLY — rotation key 5

# ═══════════════════════════════════════════════════════
# PAYMENT — Stripe
# ═══════════════════════════════════════════════════════
STRIPE_SECRET_KEY=sk_...                                  # ⛔ SERVER-ONLY
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_...                 # Public — Stripe Elements
STRIPE_WEBHOOK_SECRET=whsec_...                           # ⛔ SERVER-ONLY — webhook verify

# ═══════════════════════════════════════════════════════
# PAYMENT — VNPay
# ═══════════════════════════════════════════════════════
VNPAY_TMN_CODE=...                                        # ⛔ SERVER-ONLY — merchant code
VNPAY_HASH_SECRET=...                                     # ⛔ SERVER-ONLY — HMAC signing

# ═══════════════════════════════════════════════════════
# EMAIL — Resend
# ═══════════════════════════════════════════════════════
RESEND_API_KEY=re_...                                     # ⛔ SERVER-ONLY

# ═══════════════════════════════════════════════════════
# APP
# ═══════════════════════════════════════════════════════
NEXT_PUBLIC_APP_URL=http://localhost:3000                  # Public — callback URLs
```

---

## 5. Custom Hooks

### 5.1 Chi tiết từng hook

| Hook | File | Size | Chức năng |
|---|---|---|---|
| **`useAuth`** | `hooks/useAuth.ts` | 3KB | Quản lý auth state — lấy user, role, session, logout |
| **`useActivityTracker`** | `hooks/useActivityTracker.ts` | 10KB | Theo dõi hành vi học tập (click, scroll, time-on-page, focus events) — gửi về `/api/activity/log` |
| **`useNotifications`** | `hooks/useNotifications.ts` | 3KB | Subscribe Supabase Realtime cho `notifications` table — đếm unread, mark read |
| **`usePageTracker`** | `hooks/usePageTracker.ts` | 2KB | Ghi phiên truy cập trang — gửi về `/api/activity/page-session` khi mount/unmount |
| **`useRealtimeSync`** | `hooks/useRealtimeSync.ts` | 7KB | Subscribe Supabase Realtime channels → invalidate TanStack Query keys khi data thay đổi |
| **`useRealtime`** | `hooks/useRealtime.ts` | <1KB | Base hook cho realtime subscriptions |
| **`useRole`** | `hooks/useRole.ts` | <1KB | Lấy role hiện tại của user |

### 5.2 Cách sử dụng

```typescript
// Trong Client Component:
const { user, role, signOut } = useAuth();
const { unreadCount, notifications } = useNotifications(user?.id);

// Trong page cần tracking:
usePageTracker('student-dashboard');
useActivityTracker(studentId, classId);
```

---

## 6. Providers

### 6.1 QueryProvider (`lib/providers/QueryProvider.tsx`)

- Wrap toàn app (`app/layout.tsx`)
- Cung cấp TanStack React Query client cho mọi component
- Cấu hình: default stale time, retry logic

### 6.2 RealtimeSyncProvider (`lib/providers/RealtimeSyncProvider.tsx`)

- Wrap dashboard layout (`app/(dashboard)/layout.tsx`)
- Subscribe Supabase Realtime channels phù hợp với user role
- Auto-invalidate TanStack Query khi nhận INSERT/UPDATE/DELETE events

---

## 7. Migration Rules

### 7.1 Quy trình thêm/sửa bảng

```
1. Tạo file migration:
   supabase/migrations/YYYYMMDDHHMMSS_description.sql

2. Cú pháp an toàn:
   CREATE TABLE IF NOT EXISTS ...
   ALTER TABLE ... ADD COLUMN IF NOT EXISTS ...

3. Thêm index:
   CREATE INDEX IF NOT EXISTS idx_table_column ON table(column);
   -- Đặc biệt cho: foreign keys + filter columns

4. Bật RLS:
   ALTER TABLE table_name ENABLE ROW LEVEL SECURITY;
   -- Trừ khi có lý do kỹ thuật GHI RÕ trong migration

5. Thêm policies:
   -- Policy cho admin (full access)
   -- Policy cho teacher (own classes)
   -- Policy cho student (own data)
   -- Policy cho parent (linked children)

6. Cập nhật types:
   types/database.ts

7. Cập nhật docs:
   docs/DB_SCHEMA.md
   docs/API_SPEC.md (nếu có endpoint liên quan)
```

### 7.2 Index đề xuất (cần kiểm tra)

```sql
-- Identity
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_invite_code ON users(invite_code);
CREATE UNIQUE INDEX idx_parent_students ON parent_students(parent_id, student_id);

-- Academic
CREATE INDEX idx_classes_course_id ON classes(course_id);
CREATE INDEX idx_classes_teacher_id ON classes(teacher_id);
CREATE UNIQUE INDEX idx_enrollments ON enrollments(class_id, student_id);

-- Schedule
CREATE INDEX idx_class_sessions ON class_sessions(class_id, session_date);

-- Assessment
CREATE INDEX idx_attendance_records ON attendance_records(session_id, student_id);
CREATE INDEX idx_exam_submissions ON exam_submissions(exam_id, student_id);
CREATE INDEX idx_homework_submissions ON homework_submissions(homework_id, student_id);

-- Communication
CREATE INDEX idx_notifications ON notifications(user_id, is_read, created_at);

-- Finance
CREATE INDEX idx_payments ON payments(invoice_id, status);
CREATE INDEX idx_invoices ON invoices(student_id, status);

-- Tracking
CREATE INDEX idx_activity_logs ON student_activity_logs(student_id, class_id, created_at);
```

---

## 8. Data Integrity Checklist

| # | Quy tắc |
|---|---|
| 1 | Không xóa user/class nếu còn dữ liệu quan trọng mà chưa có cascade/soft delete rõ |
| 2 | Payment/invoice KHÔNG được cập nhật từ client không xác thực |
| 3 | Submission nên có constraint chống nộp trùng (nếu nghiệp vụ chỉ cho 1 lần nộp) |
| 4 | AI analysis nên lưu version/model/prompt hash nếu dùng ra quyết định quan trọng |
| 5 | Invite code phải có expiry và không lộ cho user không có quyền |
| 6 | Enrollment unique constraint: `(class_id, student_id)` |
| 7 | Parent-student unique constraint: `(parent_id, student_id)` |

---

## 9. Rủi Ro Kiến Trúc Đã Biết

> [!WARNING]
> Các rủi ro cần xử lý trước khi mở rộng mạnh hoặc go production:

| # | Rủi ro | Mức độ | Chi tiết |
|---|---|---|---|
| R1 | **Migration rời rạc** | 🔴 Cao | Nhiều SQL file theo phase (`setup_*.sql`, `phase_*.sql`, `migrations/*.sql`) → trạng thái DB khó tái lập nếu chạy không đúng thứ tự |
| R2 | **RLS chưa đồng nhất** | 🔴 Cao | Một số migration cũ `DISABLE ROW LEVEL SECURITY` hoặc policy `USING(true)` trên bảng nhạy cảm |
| R3 | **API không có proxy guard** | 🟡 Trung bình | `proxy.ts` bỏ qua `/api` → route handlers PHẢI tự kiểm quyền. Nếu quên = lỗ hổng bảo mật |
| R4 | **AI JSON parsing** | 🟡 Trung bình | Output AI phụ thuộc regex parsing text → cần schema validation chặt hơn (Zod?) |
| R5 | **Payment idempotency** | 🟡 Trung bình | Webhook/IPN cần idempotency key và audit log tốt hơn trước khi dùng tiền thật |
| R6 | **Chưa có test suite** | 🟡 Trung bình | `package.json` chưa có test framework → không có automated tests |
| R7 | **File lớn quá** | 🟢 Thấp | Một số file >30KB (attendance 77KB, behavior-analysis 68KB) → khó maintain, nên tách module |
| R8 | **Logging & monitoring** | 🟢 Thấp | Chưa có error tracking (Sentry), metrics, audit logs cho production |

---

## 10. Tài Liệu Tham Khảo Trong `docs/`

| File | Nội dung |
|---|---|
| `ARCHITECTURE.md` | Kiến trúc tổng quan, các lớp, auth, modules |
| `DB_SCHEMA.md` | Schema database chi tiết, migration rules |
| `API_SPEC.md` | API routes + Server Actions specification |
| `PRD.md` | Product Requirements Document |
| `SECURITY_CHECKLIST.md` | Security checklist toàn diện |
| `SIMPLE_DATA_MODEL.md` | Mô hình dữ liệu đơn giản cho báo cáo |
| `SYSTEM_RULES.md` | ⬅️ **File này** — Quy tắc hệ thống |
| `SYSTEM_CONTEXT.md` | ⬅️ Bối cảnh công nghệ & nghiệp vụ |
| `FEATURE_*.md` (7 files) | Tài liệu feature chi tiết |
| `FIX_*.md` (2 files) | Tài liệu fix bugs |
| `GUIDE_*.md` (2 files) | Hướng dẫn sử dụng |
| `SYSTEM_UML_USECASE.md` | Use Case Diagram |
| `USE_CASE_DIAGRAM.md` | Use Case chi tiết |
| `ACTIVITY_DIAGRAM.md` | Activity Diagram |
| `UX_FLOWS.md` | UX Flows |
| `LMS_SYSTEM_ANALYSIS.md` | Phân tích hệ thống |
| `TEST_PLAN.md` | Test plan |
| `DEPLOYMENT.md` | Hướng dẫn triển khai |

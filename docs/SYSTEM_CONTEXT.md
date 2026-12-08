# 🎓 Bối Cảnh Hệ Thống — LMS EdTech Platform

> **Mục đích**: Mô tả toàn bộ bối cảnh công nghệ, code và nghiệp vụ để AI hoặc developer mới hiểu hệ thống trước khi code hoặc lên plan.
>
> **Last updated**: 2026-09-09

---

## 1. Mục Tiêu Sản Phẩm

**LMS EdTech Platform** là hệ thống quản lý học tập (LMS) và vận hành trung tâm giáo dục đồng bộ.

### Bài toán giải quyết

Các trung tâm ngoại ngữ / bồi dưỡng văn hóa truyền thống đang vận hành rời rạc:
- Điểm danh bằng giấy, excel
- Học liệu gửi qua Zalo/email
- Học phí quản lý thủ công
- Phụ huynh không biết con học thế nào
- Không có dữ liệu để phân tích / can thiệp sớm

### Giải pháp

Tích hợp **toàn bộ nghiệp vụ** vào một nền tảng thống nhất:

```mermaid
flowchart TB
    Center["🏫 Trung tâm Giáo dục"]
    
    Center --> Academic["📚 Quản lý Học vụ\nKhóa học → Lớp → Ghi danh\nPhòng học → Lịch → Buổi học"]
    Center --> Teaching["📖 Giảng dạy\nCourse Builder (Video, PDF, Link)\nBài tập, Kiểm tra, Quiz AI"]
    Center --> Operations["⚙️ Vận hành\nĐiểm danh tự động\nXin nghỉ trực tuyến\nGiáo viên thay thế"]
    Center --> Finance["💰 Tài chính\nKế hoạch học phí\nHóa đơn tự động\nStripe / VNPay / Chuyển khoản"]
    Center --> Communication["📢 Giao tiếp\nThông báo → Đã đọc tracking\nKhảo sát → Phản hồi\nRealtime sync"]
    Center --> AI["🤖 AI Phân tích\nPhát hiện lỗ hổng kiến thức\nSinh quiz cải thiện\nCảnh báo hành vi sớm\nBáo cáo cho phụ huynh"]
    
    Admin["👑 Admin"] --> Center
    Teacher["👩‍🏫 Giáo viên"] --> Teaching
    Teacher --> Operations
    Student["🧑‍🎓 Học sinh"] --> Teaching
    Parent["👨‍👩‍👦 Phụ huynh"] --> Finance
    Parent --> Communication
```

### Đối tượng sử dụng

| Vai trò | Nhu cầu chính | Khu vực trong app |
|---|---|---|
| **Admin** | Điều hành trung tâm, quản lý user, course, class, schedule, attendance, finance, survey, analytics | `/admin/*` |
| **Teacher** | Vận hành lớp, tạo học liệu, giao bài, điểm danh, chấm điểm, phân tích tiến bộ, gửi nhận xét | `/teacher/*` |
| **Student** | Học theo lớp, làm homework/exam/quiz, xem điểm, lịch, thông báo, tiến bộ cá nhân | `/student/*` |
| **Parent** | Theo dõi con, xem lịch/điểm/chuyên cần/tiến bộ, xin nghỉ, thanh toán, gửi phản hồi | `/parent/*` |
| **AI/System** | Sinh nội dung, phân tích bài làm, tạo feedback, gợi ý can thiệp, cảnh báo hành vi | `/api/ai/*` |

---

## 2. Tech Stack Tổng Quan

### 2.1 Frontend & State Management

| Công nghệ | Phiên bản | Vai trò |
|---|---|---|
| **Next.js** (App Router, Server Components) | 16.1.6 | Framework chính |
| **React** | 19.2.3 | UI library |
| **Tailwind CSS** | v4 | Styling (utility-first) |
| **Shadcn/UI** + **Radix UI** | v4.0.0 | Component library (28 primitives) |
| **Zustand** | 5.0.11 | Client-side state (notifications, auth) |
| **TanStack React Query** | 5.90.21 | Server-side caching & sync |
| **Recharts** | 3.8.0 | Biểu đồ (Radar, Line, Bar) |
| **@dnd-kit** | 6.3.1 | Drag & Drop (Course Builder) |
| **Lucide React** | 0.577.0 | Icons |
| **Sonner** | 2.0.7 | Toast notifications |
| **React Hook Form** + **Zod** | 7.71.2 / 4.3.6 | Form management + validation |
| **react-markdown** + **KaTeX** | 10.1.0 / 0.16.38 | Markdown + công thức toán |
| **@react-pdf/renderer** + **react-pdf** | 4.3.2 / 10.4.1 | Tạo + xem PDF |
| **@lottiefiles/dotlottie-react** | 0.18.10 | Lottie animations |
| **Inter** (Google Fonts) | — | Typography |

### 2.2 Backend & Database

| Công nghệ | Phiên bản | Vai trò |
|---|---|---|
| **Supabase PostgreSQL** | 2.98.0 | Database chính + RLS |
| **Supabase Auth** | — | Authentication (email/password) |
| **Supabase Storage** | — | File storage (tài liệu, bài nộp) |
| **Supabase Realtime** | — | Push notifications, data sync |
| **Next.js Server Actions** | — | Business logic server-side |
| **Next.js Route Handlers** | — | API endpoints |

### 2.3 AI Engine

| Công nghệ | Phiên bản | Vai trò |
|---|---|---|
| **Google Gemini AI** (`gemini-2.5-flash`) | 0.24.1 | AI chính — sinh câu hỏi, phân tích, feedback |
| **5-key rotation** | — | Round-robin 5 API keys → ~75 RPM |
| **callGeminiWithRetry()** | — | Retry thông minh (429/503, JSON parse, fallback) |

### 2.4 Tích hợp bên ngoài

| Công nghệ | Phiên bản | Vai trò |
|---|---|---|
| **Stripe** | 20.4.1 | Thanh toán thẻ quốc tế (Visa/MC) |
| **VNPay** | — | Thanh toán nội địa (QR, ATM) |
| **Resend** + **React Email** | 6.9.3 | Email tự động (hóa đơn, lịch thi, cảnh báo) |
| **next-pwa** | 5.6.0 | Progressive Web App |

---

## 3. Kiến Trúc Hệ Thống

### 3.1 Sơ đồ kiến trúc tổng quan

```mermaid
flowchart LR
    Browser["🌐 Browser / PWA"]
    UI["Next.js App Router\napp/(dashboard)\ncomponents/"]
    Actions["Server Actions\nlib/actions/ — 36 files"]
    API["Route Handlers\napp/api/ — 5 nhóm"]
    Auth["Supabase Auth\n+ proxy.ts middleware"]
    DB["Supabase Postgres\n+ Row Level Security"]
    Storage["Supabase Storage\nTài liệu, bài nộp, hóa đơn"]
    Realtime["Supabase Realtime\nPush & sync"]
    AI["Google Gemini AI\n5-key rotation"]
    Payment["Stripe / VNPay\nWebhook / IPN"]
    Email["Resend\nReact Email"]

    Browser --> UI
    UI --> Actions
    UI --> API
    UI --> Auth
    Actions --> DB
    Actions --> Storage
    API --> DB
    API --> AI
    API --> Payment
    API --> Email
    DB --> Realtime
    Realtime --> UI
```

### 3.2 Các lớp hệ thống

| Lớp | File/thư mục | Trách nhiệm |
|---|---|---|
| **Routing/UI** | `app/`, `components/` | Trang dashboard theo role, form, bảng, biểu đồ, layout |
| **UI primitives** | `components/ui/` | 28 Shadcn/Radix components tái sử dụng |
| **Client hooks** | `hooks/` | Auth, realtime, notifications, activity/page tracking |
| **Server business logic** | `lib/actions/` | 36 file nghiệp vụ Supabase server-side |
| **API integration** | `app/api/` | AI, payment, notification, activity tracking, webhook |
| **Data clients** | `lib/supabase/` | Browser/server/middleware/admin Supabase clients |
| **Shared libs** | `lib/gemini.ts`, `lib/stripe.ts`, `lib/vnpay.ts` | Tích hợp AI và payment |
| **State/cache** | `lib/providers/` | Zustand stores, TanStack Query provider |
| **Database** | `supabase/`, `types/database.ts` | SQL setup/migrations, TypeScript types |
| **Public/PWA** | `public/`, `next.config.ts`, `manifest.ts` | Icons, service worker, caching |

---

## 4. Auth & RBAC (Phân quyền)

### 4.1 Luồng xác thực

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as proxy.ts
    participant SA as Supabase Auth
    participant DB as Database

    Note over B,DB: Request bất kỳ trang nào

    B->>P: GET /teacher/classes
    P->>P: Kiểm tra IGNORED_PREFIXES (/api, /_next, static)
    P->>SA: updateSession() — refresh token cookie
    SA-->>P: user object (hoặc null)

    alt Chưa đăng nhập
        alt Trang công khai (/login, /)
            P-->>B: Cho phép truy cập
        else Trang cần auth
            P-->>B: 302 Redirect → /login?redirectTo=/teacher/classes
        end
    else Đã đăng nhập
        P->>P: Đọc role từ user.user_metadata.role
        alt Truy cập đúng role prefix
            P-->>B: NextResponse.next() — cho phép
        else Truy cập sai role
            P-->>B: 302 Redirect → /[đúng-role]
        end
    end
```

### 4.2 Role routing

| Role | Dashboard mặc định | Được phép truy cập |
|---|---|---|
| `admin` | `/admin` | `/admin/*` |
| `teacher` | `/teacher` | `/teacher/*` |
| `student` | `/student` | `/student/*` |
| `parent` | `/parent` | `/parent/*` |

### 4.3 Bốn loại Supabase Client

| Client | File | Dùng ở đâu | RLS? |
|---|---|---|---|
| `createClient()` browser | `lib/supabase/client.ts` | Client Components | ✅ Tuân theo RLS |
| `createClient()` server | `lib/supabase/server.ts` | Server Components, Actions, Route Handlers | ✅ Session-based RLS |
| `createAdminClient()` | `lib/supabase/admin.ts` | Webhooks, admin jobs, system tasks | ❌ Bypass RLS |
| `updateSession()` | `lib/supabase/middleware.ts` | `proxy.ts` middleware | — Chỉ refresh session |

---

## 5. Nghiệp Vụ Chi Tiết Theo Vai Trò

### 5.1 👑 Admin Portal (`/admin/*`)

| Module | Trang | Server Action | Bảng DB chính |
|---|---|---|---|
| **Dashboard** | `page.tsx` | `analytics-actions.ts`, `ai-actions.ts` | Stats tổng hợp |
| **Quản lý Users** | `users/` | `admin.ts`, `profile.ts` | `users`, `profiles` |
| **Khóa học** | `courses/` | `academic.ts` | `courses` |
| **Lớp học** | `classes/` | `academic.ts`, `class-students.ts` | `classes`, `enrollments` |
| **Phòng học** | `rooms/` | `schedule.ts` | `rooms` |
| **Điểm danh** | `attendance/` | `attendance.ts` | `attendance_sessions`, `attendance_records` |
| **Bảng điểm** | `grades/` | `admin-grades.ts` | `grade_reports`, `grade_notifications` |
| **Tài chính** | `finance/` | Payment APIs | `fee_plans`, `invoices`, `payments` |
| **Khảo sát** | `surveys/` | `surveys.ts` | `surveys`, `survey_questions`, `survey_responses` |
| **Phản hồi** | `feedback/` | `feedback.ts` | `user_feedback` |
| **Thông báo** | `announcements/` | `admin-announcements.ts` | `announcements` |
| **Hành vi** | `behavior/` | `behavior-analysis.ts` | `student_behavior_scores`, `behavior_alerts` |
| **Activity Tracking** | `tracking/` | `daily-activity.ts` | `student_activity_logs` |
| **Học sinh** | `students/` | `class-students.ts` | `enrollments` |

### 5.2 👩‍🏫 Teacher Portal (`/teacher/*`)

| Module | Trang | Server Action | Bảng DB chính |
|---|---|---|---|
| **Dashboard** | `page.tsx` | `teacher.ts` | Stats lớp đang dạy |
| **Lớp học** | `classes/` | `class-students.ts`, `teacherStudents.ts` | `classes`, `enrollments` |
| **Course Builder** | `lessons/` | `courseBuilder.ts`, `resourceBank.ts` | `course_items`, `item_contents`, `teacher_resources` |
| **Bài tập & Kiểm tra** | `assignments/` | `homework.ts`, `exam.ts`, `quiz-analysis.ts` | `homework`, `exams`, submissions |
| **Lịch dạy** | `schedule/` | `schedule.ts`, `class-sessions.ts` | `class_schedules`, `class_sessions` |
| **Xin nghỉ/thay thế** | `absence-requests/` | `teacher-leave.ts`, `attendance.ts` | `absence_requests`, `teacher_leave_requests` |
| **Thông báo** | `announcements/` | `announcement.ts` | `announcements` |
| **Học sinh** | `students/` | `student-reviews.ts`, `point.ts` | `student_reviews`, `student_points` |
| **Báo cáo** | `reports/` | `attendance.ts` | Báo cáo chuyên cần |
| **Hành vi HS** | `behavior/` | `behavior-analysis.ts` | `student_behavior_scores` |
| **Hồ sơ** | `profile/` | `profile.ts` | `profiles` |

### 5.3 🧑‍🎓 Student Portal (`/student/*`)

| Module | Trang | Server Action | Bảng DB chính |
|---|---|---|---|
| **Dashboard** | `page.tsx` | `student.ts` | Stats cá nhân |
| **Lớp học** | `classes/` | `class-students.ts` | `enrollments` |
| **Bài học** | `lessons/` | `courseBuilder.ts` | `course_items`, `student_progress` |
| **Bài tập & Thi** | `assignments/` | `homework.ts`, `exam.ts` | Submissions |
| **Bảng điểm** | `grades/` | `student.ts` | `grade_reports` |
| **Lịch học** | `schedule/` | `schedule.ts` | `class_schedules` |
| **Điểm danh** | `attendance/` | `attendance.ts` | `attendance_records` |
| **Thông báo** | `announcements/` | `announcement.ts` | `announcements` |
| **Mục tiêu** | `goals/` | `goals-habits.ts` | Goals & habits tables |
| **Notifications** | `notifications/` | `notifications.ts` | `notifications` |
| **Hồ sơ** | `profile/` | `profile.ts` | `profiles` |

### 5.4 👨‍👩‍👦 Parent Portal (`/parent/*`)

| Module | Trang | Server Action | Bảng DB chính |
|---|---|---|---|
| **Dashboard** | `page.tsx` → `ParentDashboardClient.tsx` | `parentStudent.ts`, `parent-progress.ts` | Tổng hợp dữ liệu con |
| **Thông tin con** | `children/` | `parentStudent.ts` | `parent_students` |
| **Liên kết con** | `link-student/` | `parentStudent.ts` | `parent_students` (invite code) |
| **Tiến độ** | `progress/` | `parent-progress.ts`, `parent-views.ts` | Tiến độ, điểm, chuyên cần |
| **Thanh toán** | `payments/` | Payment APIs | `invoices`, `payments` |
| **Lịch học** | `schedule/` | `schedule.ts` | `class_schedules` |
| **Xin nghỉ** | `absence-request/` | `attendance.ts` | `absence_requests` |
| **Thông báo** | `announcements/` | `parentAnnouncements.ts` | `announcements` |
| **Phản hồi** | `feedback/` | `feedback.ts` | `user_feedback` |
| **Khảo sát** | `surveys/` | `surveys.ts` | `survey_responses` |
| **Mục tiêu** | `goals/` | `goals-habits.ts` | Goals |
| **Notifications** | `notifications/` | `notifications.ts` | `notifications` |
| **Hồ sơ** | `profile/` | `profile.ts` | `profiles` |

---

## 6. AI Engine — Google Gemini

### 6.1 Cấu hình

| Thuộc tính | Giá trị |
|---|---|
| **Model** | `gemini-2.5-flash` (cố định — không tự chuyển model) |
| **Temperature** | 0.3 (deterministic) |
| **Response format** | `application/json` |
| **Key rotation** | 5 keys round-robin: `GEMINI_API_KEY`, `GEMINI_API_KEY_1..5` |
| **Throughput** | ~75 RPM (15 RPM/key × 5 keys) |
| **Retry** | Max 4 lần, exponential backoff (1.5s cho 429/503, 0.5s cho 404, 1s cho JSON parse error) |
| **JSON parsing** | Regex extract `{...}` hoặc `[...]` → strip markdown → `JSON.parse()` |

### 6.2 Các chức năng AI

| Chức năng | API Route | Mô tả |
|---|---|---|
| **Sinh câu hỏi** | `POST /api/ai/generate-questions` | Giáo viên yêu cầu → AI tạo câu hỏi trắc nghiệm/tự luận |
| **Sinh quiz** | `POST /api/ai/generate-quiz` | Tạo bài quiz hoàn chỉnh |
| **Quiz bổ trợ** | `POST /api/ai/generate-supplementary-quiz` | Tạo quiz cải thiện dựa trên lỗ hổng kiến thức |
| **Phân tích lớp** | `POST /api/ai/analyze-quiz-class` | Phân tích kết quả toàn lớp → lưu `quiz_class_analysis` |
| **Phân tích cá nhân** | `POST /api/ai/analyze-quiz-individual` | Phân tích từng học sinh → lưu `quiz_individual_analysis` |
| **Gửi feedback** | `POST /api/ai/send-feedback` | AI/teacher tạo feedback cá nhân hóa |
| **Phân tích hành vi** | `POST /api/ai/behavior-analysis` | Tính behavior score + cảnh báo sớm |
| **Admin insights** | `POST /api/ai/admin-insights` | Sinh insight tổng quan cho admin dashboard |

### 6.3 Luồng AI tiêu biểu

```mermaid
sequenceDiagram
    participant T as Teacher
    participant UI as Teacher Portal
    participant API as /api/ai/analyze-quiz-class
    participant G as Gemini AI
    participant DB as Database

    T->>UI: Bấm "Phân tích kết quả"
    UI->>API: POST exam_id, class_id
    API->>DB: Đọc exam_submissions, student data
    API->>G: Gửi prompt (dữ liệu điểm, câu trả lời)
    G-->>API: JSON analysis (strengths, weaknesses, recommendations)
    API->>API: Parse + validate JSON
    API->>DB: Lưu quiz_class_analysis
    API-->>UI: Trả kết quả phân tích
    UI-->>T: Hiển thị báo cáo + gợi ý
```

---

## 7. Payment Module

### 7.1 Ba phương thức thanh toán

| Provider | Loại | Flow | Verify |
|---|---|---|---|
| **Stripe** | Thẻ quốc tế (Visa/MC) | PaymentIntent → Stripe Elements → Webhook | `STRIPE_WEBHOOK_SECRET` |
| **VNPay** | Nội địa (QR, ATM) | Redirect → VNPay → Return/IPN | `vnp_SecureHash` HMAC-SHA512 |
| **Manual Transfer** | Chuyển khoản | Parent gửi xác nhận → Admin duyệt | Admin approval |

### 7.2 Luồng thanh toán VNPay

```mermaid
sequenceDiagram
    participant P as Parent
    participant App as LMS App
    participant VNPay as VNPay Gateway
    participant IPN as /api/payment/vnpay/ipn

    P->>App: Chọn hóa đơn → Bấm "Thanh toán VNPay"
    App->>App: createVNPayUrl() — tạo URL + HMAC sign
    App-->>P: Redirect → VNPay
    P->>VNPay: Quét QR / nhập thẻ
    VNPay-->>P: Redirect → /payment/vnpay/return
    VNPay->>IPN: GET IPN callback
    IPN->>IPN: verifyVNPayReturn() — kiểm hash
    IPN->>App: Cập nhật payment status (idempotent)
```

---

## 8. Realtime & Caching

### 8.1 Supabase Realtime

- **Channel**: Subscribe theo entity (class, student, notifications)
- **Events**: INSERT, UPDATE, DELETE trên các bảng quan trọng
- **Hook**: `useRealtimeSync.ts` — listen changes → invalidate TanStack Query

### 8.2 TanStack React Query

- **Query keys**: Theo entity — `['classes', classId]`, `['students', studentId]`, `['exams', examId]`
- **Invalidation**: Chỉ invalidate đúng scope, tránh refetch toàn dashboard
- **Stale time**: Cấu hình phù hợp theo loại dữ liệu

### 8.3 PWA Caching

| Pattern | URL | Strategy |
|---|---|---|
| Supabase API | `https://*.supabase.co/*` | NetworkFirst (cache 24h, max 100 entries) |
| Static assets | `/_next/static/*` | CacheFirst (cache 30 ngày, max 200 entries) |

> [!NOTE]
> PWA disabled trong development mode (`process.env.NODE_ENV === "development"`).

---

## 9. File Lớn Cần Chú Ý

Những file có kích thước lớn, chứa nhiều logic phức tạp:

| File | Size | Nội dung |
|---|---|---|
| `lib/actions/attendance.ts` | 77KB | Toàn bộ logic điểm danh |
| `lib/actions/behavior-analysis.ts` | 68KB | Phân tích hành vi + AI |
| `components/shared/LandingPageClient.tsx` | 67KB | Landing page |
| `lib/actions/parentStudent.ts` | 48KB | Liên kết phụ huynh-học sinh |
| `lib/actions/schedule.ts` | 35KB | Lịch học, phòng, buổi học |
| `lib/actions/student.ts` | 34KB | Logic học sinh |
| `app/(dashboard)/parent/ParentDashboardClient.tsx` | 34KB | Dashboard phụ huynh |
| `docs/FEATURE_PAYMENT_MODULE.md` | 38KB | Tài liệu payment |
| `docs/LMS_SYSTEM_ANALYSIS.md` | 36KB | Phân tích hệ thống |

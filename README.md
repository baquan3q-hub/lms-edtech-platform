# EduSchool LMS K12

**Hệ thống học tập cho trường phổ thông Việt Nam: giao bài, làm bài, chấm điểm, điểm danh, phối hợp với phụ huynh và phát hiện sớm học sinh cần hỗ trợ.**

Dự án cá nhân của **Bùi Anh Quân**. Tôi làm một mình mọi vai trò: chủ sản phẩm, phân tích nghiệp vụ, kiến trúc, lập trình full-stack, QA và vận hành. Có dùng AI hỗ trợ viết code.

`Next.js 16` · `React 19` · `TypeScript` · `Supabase (Postgres + RLS + Auth + Storage)` · `Python worker` · `Gemini` · `Stripe / VNPay` · `Vitest · PGlite · Playwright` · `Docker` · `GitHub Actions`

> **Trạng thái:** đang tái thiết nền tảng cho pilot THPT (khối 12, Toán–Văn–Anh, 100–300 học sinh). Database mẫu đã dựng với 1 trường, 200 học sinh và 15 giáo viên. **Chưa nghiệm thu pilot với người dùng thật.** Phần [Những gì chưa xong](#những-gì-chưa-xong) liệt kê cụ thể.

---

## Tóm tắt nhanh

| | |
|---|---|
| **Bài toán** | Trường phổ thông đang dùng nhiều công cụ rời nhau (Zalo, Google Form, file Excel, sổ giấy). Giáo viên không biết sớm học sinh nào đang tụt lại. Phụ huynh nhận thông tin muộn và thiếu. |
| **Giải pháp** | Một hệ thống có 5 cổng theo vai trò (super admin, quản trị trường, giáo viên, học sinh, phụ huynh), dùng chung một chu trình: *giao việc → thu bài → phản hồi → hỗ trợ → theo dõi tiến bộ*. |
| **Quy mô code** | 93 trang, 32 route API (8 route `/api/v1` cho app di động sau này), 6 module nghiệp vụ mới, 22 migration SQL theo thứ tự áp dụng, 1 worker Python |
| **Kiểm thử** | 227 test case trong 37 file Vitest (có test chạy trên PostgreSQL thật qua PGlite), unittest Python cho worker, Playwright E2E. CI build **không cần** secret. |
| **Tài liệu** | 5 ADR, hơn 50 tài liệu thiết kế, rà soát, runbook và quy trình ứng cứu sự cố trong [`docs/`](docs/) |

---

## 1. Hành trình sản phẩm

Dự án không đi theo một đường thẳng. Phần lớn công sức nằm ở việc nhận ra hướng ban đầu chưa đúng, rồi làm lại nền móng thay vì chỉ thay nhãn giao diện.

```mermaid
timeline
    title Từ LMS trung tâm tiếng Anh đến LMS nhà trường K12
    03/2026 : MVP cho trung tâm tiếng Anh
            : 4 cổng Admin/Teacher/Student/Parent, PWA
    05–06/2026 : Đồ án capstone
               : Tiểu luận theo Design Science Research, UML, FDD
    24/09/2026 : Rà soát bối cảnh sản phẩm
               : Kết luận mô hình courses→classes không hợp với trường phổ thông
    26/09/2026 : Chốt định hướng K12, viết 5 ADR
               : Gỡ tài liệu cũ để tránh hiểu nhầm phạm vi
    03/11/2026 : Tái thiết nền tảng
               : Multi-school, outbox, worker Python, API v1, offline draft
    04/11/2026 : Dựng lại DB một trường
               : 200 HS, 15 GV, 12 lớp môn, 600 ghi danh
    25/11/2026 : Rà soát bảo mật và hiệu năng
               : Gắn guard cho 105 Server Action, thêm test chặn hồi quy
```

### Phiên bản 1: LMS cho trung tâm tiếng Anh (03–06/2026)

Bản đầu giải quyết bài toán của trung tâm ngoại ngữ: lớp, học liệu, bài tập, điểm danh, học phí và phụ huynh nằm ở nhiều nơi. Tôi dựng 4 cổng vai trò, trình soạn bài kéo thả, bài kiểm tra có phân tích lỗ hổng kiến thức bằng Gemini, thanh toán Stripe/VNPay và PWA cài được trên điện thoại. Bản này là đồ án capstone, có tiểu luận theo phương pháp Design Science Research cùng sơ đồ UML và FDD.

Tiểu luận cũng ghi rõ giới hạn: chưa có thực nghiệm người dùng quy mô lớn, nên không đủ cơ sở để kết luận về hiệu quả học tập.

### Bước ngoặt: rà soát lại toàn bộ (09/2026)

Khi hướng sang trường phổ thông, tôi tự rà soát lại sản phẩm ([tài liệu rà soát](docs/RA_SOAT_BOI_CANH_VA_DINH_HUONG_LMS_PHO_THONG.md)) và rút ra kết luận khó chịu: **đổi chữ "trung tâm" thành "nhà trường" không giải quyết được gì.** Mô hình `courses → classes → enrollments` của trung tâm không biểu diễn được những thứ cơ bản của trường phổ thông:

- năm học, học kỳ, khối
- lớp chủ nhiệm khác với lớp bộ môn
- phân công giáo viên có thời hạn
- học sinh lớp 6 thường chưa có email
- một phụ huynh có nhiều con, một học sinh có nhiều người giám hộ

Tôi chọn làm lại nền móng thay vì vá tiếp. Mỗi quyết định lớn được ghi thành một ADR.

### Tái thiết K12 (11/2026)

Tôi viết lại tầng dữ liệu, phân quyền, luồng làm và nộp bài, phân tích học tập và hợp đồng API. Sau đó dựng lại database với dữ liệu giả cho một trường THPT: 4 lớp chủ nhiệm 12A1–12A4, 12 lớp môn Toán–Văn–Anh, 600 lượt ghi danh. Cuối tháng, tôi rà soát bảo mật và hiệu năng tầng ứng dụng rồi sửa các lỗi tìm được (xem [mục 4](#4-tự-rà-soát-và-sửa-lỗi-của-chính-mình)).

---

## 2. Tư duy sản phẩm

### Định vị

> *Giúp nhà trường tổ chức dạy học, theo dõi tiến bộ theo môn và phối hợp hỗ trợ từng học sinh trên cùng một hệ thống.*

Tôi đo thành công bằng việc giáo viên dùng nó trong công việc thật, thời gian họ tiết kiệm được và việc hỗ trợ học sinh có thực sự diễn ra. Số menu, số dashboard hay "có AI" chỉ là phương tiện.

### Những thứ tôi chủ động không làm

| Quyết định | Lý do |
|---|---|
| **Không làm sổ điểm hay học bạ pháp lý** ([ADR-004](docs/adr/ADR-004-internal-assessment-evaluation.md)) | Học bạ theo Thông tư 22/2021 cần ký số, lưu trữ pháp lý và xếp loại. Đó là việc của hệ thống SIS. LMS chỉ làm đánh giá quá trình, tránh rủi ro pháp lý vượt phạm vi pilot. |
| **AI không tự quyết điểm hay kỷ luật** ([ADR-005](docs/adr/ADR-005-ai-teacher-assistant-boundaries.md)) | Mọi nội dung AI tạo ra đều ở trạng thái nháp. Giáo viên phải xem, sửa và duyệt thì học sinh hoặc phụ huynh mới thấy. |
| **Tắt AI thì hệ thống vẫn chạy đủ** | Gemini hết quota (429) không được làm tê liệt việc nộp bài hay chấm bài. Mỗi trường có cờ tắt AI. Khi thiếu cấu hình, hệ thống báo lỗi rõ chứ không trả về phản hồi giả. |
| **"Cần hỗ trợ" là quy tắc minh bạch, không phải dự đoán ML** | Tín hiệu: vắng không phép từ 3 lần, hoặc điểm trung bình dưới 4 với ít nhất 2 bài đã công bố. Giáo viên thấy được bằng chứng và phiên bản quy tắc. Đây là gợi ý để xem xét, không phải nhãn gán cho học sinh. |
| **Thiếu dữ liệu thì nói là thiếu** | `score = null` (chưa chấm) khác `score = 0` (được 0 điểm). Lớp chưa có bài thì hiện "chưa đủ dữ liệu", không hiện 0. Số liệu chậm quá 5 phút thì có cảnh báo. |
| **Web trước, app sau** | Một người làm thì nên ổn định web và staging trước. API v1 đã thiết kế sẵn để app React Native/Expo dùng sau. |
| **Thanh toán học phí không thuộc MVP K12** | Phần thanh toán được giữ và siết lại bảo mật, nhưng không được ưu tiên trước luồng dạy và học. |

### Thiết kế theo người dùng thật

- **Học sinh** có trang *Hôm nay*: việc cần làm, hạn nộp, phản hồi đã công bố. Đáp án và điểm nháp không bao giờ xuất hiện ở đây.
- **Học sinh nhỏ tuổi không có email** đăng nhập bằng `MÃ-TRƯỜNG:MÃ-HỌC-SINH`. Tài khoản tạo hàng loạt từ Excel, kèm mã kích hoạt dùng một lần được lưu dạng hash ([ADR-003](docs/adr/ADR-003-k12-student-guardian-identity.md)).
- **Giáo viên** có trang *Hỗ trợ học sinh*: danh sách ưu tiên những em cần xem xét, mỗi tín hiệu đi kèm bằng chứng.
- **Phụ huynh** chỉ thấy điểm đã công bố và chỉ thấy con mình qua quan hệ giám hộ đã xác minh.
- **Mạng ở trường chập chờn**: bài làm dở được lưu nháp trong IndexedDB (giữ 7 ngày). Khi có xung đột phiên bản, người dùng được chọn giữ bản nào. Nháp không bao giờ được tính là "nộp đúng hạn".
- **Khả năng tiếp cận**: bỏ giới hạn phóng to trên mobile, mọi màn có trạng thái tải, rỗng và lỗi.

---

## 3. Tư duy hệ thống

### Kiến trúc tổng thể

```mermaid
flowchart LR
    subgraph Client
        Web["Web / PWA<br/>5 cổng vai trò"]
        Native["App di động<br/>(giai đoạn sau)"]
    end

    subgraph Next["Next.js 16 (App Router)"]
        SA["Server Actions"]
        API["/api/v1<br/>api() + zod + same-origin"]
        Mod["lib/modules/*<br/>academic · assessment · learning<br/>analytics · payments · school-api-keys"]
        Auth["lib/auth/authorize<br/>requireActor · requireClassAccess<br/>requireStudentAccess"]
    end

    subgraph Supabase
        PG[("Postgres<br/>RLS theo trường/lớp/giám hộ")]
        Outbox[["outbox events<br/>(cùng transaction)"]]
        Proj[("projections<br/>chỉ số học tập")]
        Store["Storage"]
    end

    Worker["Python worker<br/>lease · retry · fencing<br/>dead letter · đối soát"]
    AI["Gemini<br/>(nháp, giáo viên duyệt)"]
    Pay["Stripe / VNPay<br/>webhook có chữ ký"]

    Web --> SA
    Web --> API
    Native -. Bearer token .-> API
    SA --> Mod
    API --> Mod
    Mod --> Auth
    Mod --> PG
    PG --> Outbox
    Outbox --> Worker
    Worker --> Proj
    Mod --> AI
    Pay --> API
```

**Một nghiệp vụ, hai cửa vào.** Server Action (cho web) và route `/api/v1` (cho app sau này) gọi cùng một service trong `lib/modules/<domain>/`. Code cũ trong `lib/actions/` được chuyển dần, không mở rộng thêm.

### Các quyết định kiến trúc chính

| # | Quyết định | Vấn đề nó giải quyết |
|---|---|---|
| [ADR-001](docs/adr/ADR-001-multi-school-tenant-model.md) | **Sẵn sàng nhiều trường từ ngày đầu.** Có bảng `schools` và `school_memberships`, mọi dữ liệu học vụ đều dẫn về `school_id`. | Pilot chỉ một trường, nhưng không phải đập đi xây lại khi mở rộng. `school_id` luôn lấy từ phiên đăng nhập, không lấy từ client. |
| [ADR-002](docs/adr/ADR-002-homeroom-vs-class-separation.md) | **Tách lớp chủ nhiệm khỏi lớp bộ môn.** Phân công và ghi danh có `valid_from` và `valid_to`. | Phản ánh đúng trường Việt Nam. Chuyển lớp hay sang năm mới không xóa lịch sử điểm và điểm danh. |
| [ADR-003](docs/adr/ADR-003-k12-student-guardian-identity.md) | **Định danh học sinh bằng mã trường và mã học sinh**, phụ huynh liên kết qua trạng thái `pending → verified → revoked`. | Onboarding cả trường từ Excel trong vài phút mà học sinh không cần email. |
| [ADR-004](docs/adr/ADR-004-internal-assessment-evaluation.md) | **Vòng đời điểm `ungraded → draft → published → locked`**, chụp snapshot đề khi bắt đầu làm, mọi lần sửa điểm đều có audit. | Giáo viên sửa đề không ảnh hưởng bài đang làm. Phụ huynh không thấy điểm nháp. Sửa điểm sau khi công bố phải ghi lý do. |
| [ADR-005](docs/adr/ADR-005-ai-teacher-assistant-boundaries.md) | **AI chạy bất đồng bộ qua hàng đợi job**, lưu phiên bản model, hash prompt, hash dữ liệu đầu vào và người duyệt. Bỏ PII khỏi prompt. | Kiểm toán được AI. Lỗi của AI không chặn luồng chính. |

### Những chỗ dễ sai mà tôi xử lý kỹ

**Làm và nộp bài**
- Mở hoặc khôi phục lượt làm là thao tác nguyên tử. Giờ lấy từ server, không tin đồng hồ máy học sinh.
- Bấm nộp nhiều lần cũng không tạo bài nộp thứ hai. Bài tập về nhà có idempotency key.
- Autosave dùng `draft_version` tăng dần. Bản cũ ghi đè bản mới thì trả `409 Conflict`.
- Học sinh chỉ nhận DTO riêng, không bao giờ nhận snapshot đáp án hay điểm nháp.

**Chấm điểm**
- Thực hiện bằng một RPC Postgres. Cập nhật điểm, ghi audit và ghi sự kiện outbox nằm **trong cùng một transaction**. Outbox lỗi thì điểm cũng rollback, không bao giờ lệch nhau.

**Phân tích học tập: pipeline outbox và worker Python**
- Sự kiện sinh từ trigger trong DB (`exam.submitted`, `grade_published`, `attendance.changed`…).
- Worker nhận job theo lease 60 giây. Mỗi lần nhận có token riêng (fencing) để hai worker không ghi đè nhau. Retry tối đa 5 lần với backoff 5–300 giây, quá thì chuyển vào dead letter.
- Projection được **tính lại từ dữ liệu gốc** chứ không cộng dồn bộ đếm, nên chạy lại bao nhiêu lần cũng ra cùng kết quả. Mỗi 120 giây worker đối soát một lần để bù sự kiện bị lỡ.
- Worker dùng một DB role riêng chỉ đọc được view đã lọc. **Nếu phát hiện mình có quyền đọc bảng bài làm thô, worker từ chối khởi động.**

**Cây học liệu**
- Đổi thứ tự trong transaction và từ chối cây có vòng lặp.

**API v1**
- Một hợp đồng thống nhất: `{ ok, data, requestId }` hoặc `{ ok: false, error: { code, message }, requestId }`.
- Luôn trả `Cache-Control: private, no-store` và giới hạn kích thước body.
- Header chọn trường hay vai trò (`X-School-Id`, `X-Lms-Role`) luôn được đối chiếu lại với membership trong DB.

**API key cho hệ thống ngoài**
- Key dạng `sch_live_…` sinh ngẫu nhiên. DB chỉ lưu SHA-256 và so sánh bằng `timingSafeEqual`.
- Key sai và trường không tồn tại trả về cùng một lỗi 401, để không lộ trường nào có thật.

### Bảo mật nhiều lớp

```
Client ──► proxy.ts (chỉ điều hướng, KHÔNG cấp quyền, bỏ qua /api)
       ──► Server Action / API: requireActor → requireSchoolActor → requireClassAccess / requireStudentAccess
       ──► Service: lọc theo actor.schoolId, không nhận userId/role từ client
       ──► Postgres RLS: policy theo trường, lớp, quan hệ giám hộ đã xác minh
```

- Quyền luôn đọc từ membership và phân công trong DB, không lấy từ `role` client gửi lên hay từ `user_metadata`.
- `createAdminClient()` (bỏ qua RLS) chỉ được dùng sau khi đã kiểm actor, và luôn lọc theo `schoolId`.
- Webhook thanh toán phải xác thực chữ ký (Stripe, hoặc HMAC-SHA512 của VNPay) và chống xử lý trùng theo event hoặc order ID. Số tiền lấy từ provider, không lấy từ client.
- Lỗi trả về client không chứa stack trace, SQL hay secret.

Toàn bộ quy tắc nằm ở [`docs/SYSTEM_RULES.md`](docs/SYSTEM_RULES.md) và [`docs/SECURITY_CHECKLIST.md`](docs/SECURITY_CHECKLIST.md).

---

## 4. Tự rà soát và sửa lỗi của chính mình

Phần tôi thấy có giá trị nhất của dự án là thói quen tự kiểm tra lại, không coi "chạy được" là xong.

### Bảo mật: tìm ra lỗ hổng do chính mình để lại ([báo cáo 25/11](docs/RA_SOAT_BAO_MAT_VA_NANG_CAP_2026-11-25.md))

**Phát hiện.** Database đã được siết đúng, nhưng nhiều Server Action cũ dùng admin client (bỏ qua RLS) mà không kiểm người gọi. Server Action thực chất là endpoint HTTP công khai, và action ID nằm sẵn trong bundle JS. Nghĩa là người chưa đăng nhập cũng có thể tạo tài khoản admin, tự liên kết làm phụ huynh của bất kỳ học sinh nào, hoặc xóa lớp học.

**Cách sửa:**
- Viết script quét mọi hàm export trong các file `"use server"`.
- Dùng codemod gắn guard cho 101 action, sửa tay thêm những chỗ cần logic riêng, tổng cộng **105 action**.
- Bỏ các tham số `userId` và `reviewerId` do client gửi lên, lấy từ actor thay thế.

**Chặn tái phạm.** Test [`server_action_guards.test.ts`](tests/unit/server_action_guards.test.ts) sẽ fail nếu sau này có action nào gọi `createAdminClient()` hoặc Gemini mà thiếu guard. Ngoại lệ chỉ có hai hàm công khai có chủ đích, và đều được ghi rõ lý do.

### Hiệu năng: trang phụ huynh mất 4–6 giây

Rà soát phát hiện trang phụ huynh có khoảng 19 lượt gọi Supabase nối tiếp nhau, mỗi lượt 200–700 ms. Trang lớp của giáo viên dựng cả 7 tab dù người dùng chỉ mở một. Mỗi widget lại tự kiểm quyền lớp lần nữa. Các thay đổi đã làm:
- Bọc kiểm quyền lớp bằng React `cache()` để mỗi request chỉ query một lần.
- Tải phạm vi giáo viên và học sinh song song với bước tra membership.
- Proxy dùng `getClaims()` để xác thực JWT tại chỗ.
- Gộp heartbeat theo dõi hoạt động về một interval 30 giây.

Mỗi thay đổi đều có test giữ nguyên ngữ nghĩa phân quyền. Chi tiết: [rà soát hiệu năng 25/11](docs/RA_SOAT_HIEU_NANG_2026-11-25.md) và [rà soát kiến trúc 04/11](docs/RA_SOAT_KIEN_TRUC_VA_HIEU_NANG_2026-11-04.md).

### Database có thể tái lập

- Thứ tự migration được khai báo trong [`supabase/migration-order.json`](supabase/migration-order.json), không phụ thuộc tên file. Đã gom các file tổng hợp theo phase về một baseline duy nhất.
- Migration đã commit thì không sửa. Hook trong repo sẽ chặn nếu có ai sửa.
- `npm run db:prepare` dựng một Supabase local **tách biệt**. Quy trình dựng mới và quy trình nâng cấp production là hai đường riêng, có checklist đối soát trước khi chạy trên staging.

---

## 5. Chất lượng và kiểm thử

| Tầng | Công cụ | Kiểm cái gì |
|---|---|---|
| Unit | Vitest | DTO, hợp đồng HTTP, phân giải actor, guard của Server Action, nháp offline, AI khi thiếu cấu hình, webhook thanh toán |
| Database | Vitest + **PGlite** (PostgreSQL thật chạy trong WASM) | RLS, transaction, rollback khi outbox lỗi, snapshot, idempotency, sĩ số lớp, cây học liệu. Dùng cùng recipe migration với môi trường thật. |
| Worker | Python unittest | Công thức chỉ số, xử lý thiếu dữ liệu, ngưỡng bằng chứng, backoff |
| E2E | Playwright | Đăng nhập, giao diện mobile, chuyển hướng giữa các cổng, API chưa xác thực bị chặn, endpoint health |
| CI | GitHub Actions | typecheck → lint → test → **build không có `SUPABASE_SERVICE_ROLE_KEY`** → test worker → E2E |

Build trong CI cố ý không có secret. Trang nào cần quyền cao phải render lúc request, không render lúc build, nên secret không thể lọt vào artifact.

Ngoài ra còn có [kế hoạch kiểm thử](docs/TEST_PLAN.md), [runbook vận hành hằng ngày](docs/RUNBOOK_VAN_HANH_HANG_NGAY.md) và [quy trình ứng cứu sự cố](docs/QUY_TRINH_UNG_CUU_SU_CO_SOP.md).

---

## Những gì chưa xong

Tôi ghi rõ phần này vì một hệ thống giáo dục chứa dữ liệu trẻ vị thành niên không nên được giới thiệu quá mức.

- **Chưa có người dùng thật.** Dữ liệu hiện tại là dữ liệu giả, chưa nghiệm thu pilot.
- **PGlite không chứng minh được tải đồng thời.** Chưa test 50 lượt nộp gần cùng lúc, worker restart thực tế, hay Auth/Storage thật trên staging.
- **Code cũ còn đang chuyển dần.** Một số action cũ mới chỉ kiểm "đã đăng nhập" cộng vai trò, chưa dùng membership. Một số tệp Storage cũ vẫn dùng public URL.
- **Thanh toán chưa chạy với giao dịch thật.** Webhook Stripe/VNPay đã có xác thực chữ ký, chống xử lý trùng và ghi trong transaction, nhưng mới được kiểm bằng test tự động, chưa thử sandbox của provider trên staging.
- **Chưa đo LCP/INP/CLS trên thiết bị thật**, chưa audit WCAG đầy đủ.
- **Chưa có app di động.** API v1 mới đủ cho luồng làm và nộp bài. Bài tập về nhà, tệp, học liệu và quản trị vẫn chạy qua Server Action.

Thứ tự việc tiếp theo nằm trong [trạng thái tái thiết K12](docs/REBUILD_K12_IMPLEMENTATION.md#công-việc-còn-lại-theo-thứ-tự-bắt-buộc).

---

## Chạy dự án

Yêu cầu: Node.js 24, npm. Worker cần Python 3.12+ và [uv](https://docs.astral.sh/uv/). Chạy Supabase local cần Docker.

```sh
npm ci
npm run dev            # http://localhost:3000

npm run typecheck
npm run lint
npm test               # unit + integration (PGlite, không cần Supabase thật)
npm run test:e2e       # Playwright, tự chạy dev server ở cổng 3100
npm run test:worker    # worker Python

npm run db:prepare     # dựng Supabase local riêng, in lệnh khởi động
```

Lấy tên biến môi trường từ `.env.example` và tạo file cấu hình local riêng. Không đưa service role key hay DSN của worker vào biến `NEXT_PUBLIC_*`. **Không chạy recipe dựng mới hoặc `db reset` vào database thật.**

Chạy web và worker bằng Docker: `docker compose --env-file .env.runtime up --build`. Xem [DEPLOYMENT.md](docs/DEPLOYMENT.md).

### Cấu trúc thư mục

```text
app/                 # App Router: (auth), (dashboard)/{admin,teacher,student,parent}, (super-admin), api/
lib/modules/         # Nghiệp vụ mới: academic, assessment, learning, analytics, payments, school-api-keys
lib/auth/            # actor-context, authorize (requireActor, requireClassAccess, ...)
lib/api/http.ts      # api(), jsonBody(zod), requireSameOrigin
lib/actions/         # Server Action cũ, đang chuyển dần sang lib/modules
supabase/            # migrations + migration-order.json
workers/analytics/   # Python outbox consumer
tests/               # unit, integration (PGlite), e2e (Playwright)
docs/                # ADR, kiến trúc, quy tắc, rà soát, runbook
```

---

## Đọc thêm

| Muốn hiểu | Đọc |
|---|---|
| Vì sao chuyển sang K12 | [Rà soát bối cảnh và định hướng](docs/RA_SOAT_BOI_CANH_VA_DINH_HUONG_LMS_PHO_THONG.md) |
| Các quyết định kiến trúc | [`docs/adr/`](docs/adr/) |
| Hiện trạng kỹ thuật và API | [Trạng thái tái thiết K12](docs/REBUILD_K12_IMPLEMENTATION.md), [ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Quy tắc bắt buộc | [SYSTEM_RULES.md](docs/SYSTEM_RULES.md), [SECURITY_CHECKLIST.md](docs/SECURITY_CHECKLIST.md) |
| Dữ liệu | [DB_SCHEMA.md](docs/DB_SCHEMA.md) |
| Luồng hỗ trợ học sinh sớm | [STUDENT_EARLY_INTERVENTION_FLOW.md](docs/STUDENT_EARLY_INTERVENTION_FLOW.md) |
| Toàn bộ tài liệu | [Chỉ mục docs](docs/README.md) |

Tài liệu phân tích của phiên bản 1 (UML, FDD, tiểu luận): [thư mục Google Drive](https://drive.google.com/drive/folders/1IhCMRalojCUftwbkwYgAln_cP6QMUqx3?usp=sharing).

---

## Tác giả

**Bùi Anh Quân (quanba)**: Product Owner · Solution Architect · Full-stack Developer · QA

GitHub: [@baquan3q-hub](https://github.com/baquan3q-hub)

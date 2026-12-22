# Đề xuất Giải pháp Mẫu (Mini Solution Proposal) & Bộ Câu hỏi Khảo sát Khách hàng (Discovery Checklist)

> Tài liệu chuẩn hóa theo vai trò **Chuyên viên Tư vấn Giải pháp Presales (E-learning / LMS)** — kết hợp tư duy nghiệp vụ đào tạo (Business Value), kiến trúc hệ thống (Technical Architecture) và quy trình khảo sát khách hàng (Discovery).

---

## Phần I — Mini Solution Proposal (Đề xuất Giải pháp Hệ thống E-learning & Số hóa Bài giảng)

### 1. Bối cảnh khách hàng (Case Study giả định)
- **Khách hàng:** Doanh nghiệp đa chi nhánh quy mô **1.500 nhân sự** (3 khối/chi nhánh chính: *Văn phòng*, *Kinh doanh*, *Kỹ thuật*).
- **Nhu cầu phát sinh:** Tuyển mới trung bình **80 nhân sự/tháng**; tổ chức đào tạo hội nhập (Onboarding), tuân thủ nội quy, an toàn thông tin và sát hạch định kỳ hàng quý với đỉnh tải **300–500 CCU** (người dùng thi đồng thời).
- **Nỗi đau hiện tại (Pain Points):**
  1. Tài liệu phân tán trên Google Drive / Zalo / nhóm chat, khó kiểm soát phiên bản học liệu mới nhất.
  2. Ghi danh học viên thủ công bằng Excel, HR mất nhiều giờ mỗi tuần theo dõi ai chưa học xong.
  3. Không chặn được tình trạng **học đối phó** (tua nhanh video, bỏ qua lý thuyết nhảy thẳng vào làm bài kiểm tra).
  4. Thiếu báo cáo tổng hợp thời gian thực và nhật ký truy vết (Audit Log) phục vụ đánh giá KPI đào tạo & kiểm toán nội bộ.

### 2. Mục tiêu & Chỉ số thành công (KPI)
| Mục tiêu nghiệp vụ | KPI đo lường sau 6 tháng Go-live |
| :--- | :--- |
| Chuẩn hóa & tự động hóa đào tạo Onboarding | Giảm **70%** thời gian vận hành ghi danh/nhắc học thủ công của HR. |
| Kiểm soát chất lượng học thực chất | **100%** khóa bắt buộc áp dụng khóa tiến độ tuần tự (`Completion` + `Restrict access`). |
| Số hóa & minh bạch hóa đánh giá | **95%+** học viên hoàn thành đúng hạn; xuất báo cáo Excel tổng hợp trong **< 2 phút**. |
| Sẵn sàng vận hành ổn định giờ cao điểm | Đáp ứng mượt **500 CCU** làm bài thi đồng thời, uptime hệ thống **≥ 99,5%**. |

---

### 3. Kiến trúc giải pháp tổng thể (3 trụ cột)

#### Trụ cột A — Nền tảng Quản trị Học tập (Moodle LMS Self-Hosted)
- **Phân cấp tổ chức đào tạo (`Course Categories`):** Cây thư mục theo Khối → Phòng ban → Nhóm chuyên môn, phân quyền `Manager` riêng cho HR từng chi nhánh.
- **Tự động ghi danh quy mô lớn (`Cohorts` + `Cohort sync`):** Quản lý nhân sự theo nhóm toàn hệ thống (`Phong Kinh Doanh`, `Khoi Ky Thuat`, `Nhan vien moi K12...`). Khi HR thêm nhân viên mới vào Cohort, hệ thống tự động ghi danh vào toàn bộ khóa bắt buộc.
- **Kiểm soát chất lượng học (Chống học nhảy cóc):**
  - Thiết lập `Activity completion` cho bài giảng `SCORM` (đạt trạng thái `Passed` / `Completed` hoặc điểm tối thiểu).
  - Ràng buộc `Restrict access` khóa bài thi (`Quiz`) cho tới khi hoàn thành học liệu.
  - Cấu hình `Quiz`: giới hạn thời gian (`Timing`), số lần thi (`Attempts allowed`), điểm đạt (`Grade to pass`), trộn câu hỏi và đáp án (`Shuffle`).
- **Sổ điểm & Báo cáo kiểm toán:** `Grader report` xuất Excel, ma trận hoàn thành (`Activity completion report`), nhật ký truy vết chi tiết (`Logs`), báo cáo tương tác `SCORM` (`Basic` / `Interactions report`), kết hợp `Report builder` tùy biến.
- **Nhận diện thương hiệu:** Tùy biến Logo, Compact Logo, Brand Colour, trang đăng nhập và nâng cấp giao diện qua Child Theme (`Boost`) hoặc theme thương mại.

#### Trụ cột B — Quy trình Số hóa Học liệu Tương tác
- **Bài giảng tương tác chuyên sâu:** Xây dựng bằng **Articulate Storyline 360** hoặc **ActivePresenter**, khóa thanh tua (`Restricted Navigation`), đóng gói chuẩn **SCORM 1.2** (hoặc **xAPI** khi cần theo dõi hành vi ngoài LMS).
- **Video bài giảng chống tua & tăng tương tác:** Ứng dụng **H5P Interactive Video** (chèn câu hỏi bật lên giữa video, bắt buộc trả lời đúng mới chạy tiếp).
- **Cấp chứng chỉ & Đào tạo kết hợp (Blended Learning):** Mở rộng qua plugin chuẩn như `mod_customcert` (xuất PDF chứng chỉ có mã QR), `mod_attendance` (điểm danh lớp offline).

#### Trụ cột C — Tích hợp Hệ sinh thái Doanh nghiệp
- **Đăng nhập một lần (SSO):** Kết nối **OAuth 2** (Microsoft Entra ID / Google Workspace), **LDAP** (Active Directory nội bộ) hoặc **SAML 2.0 / OIDC** (qua plugin chuẩn).
- **Đồng bộ nhân sự:** Kết nối API với phần mềm HRM/ERP để tự động tạo/khóa tài khoản và cập nhật Cohort khi nhân viên chuyển phòng hoặc nghỉ việc.
- **Lớp học trực tuyến (Live Virtual Classroom):** Tích hợp **MS Teams / Zoom / BigBlueButton** trực tiếp trong từng khóa học.

---

### 4. Kiến trúc triển khai Production & Bảng Sizing hạ tầng

```mermaid
flowchart LR
    U["Người học / Giảng viên (Web & Mobile)"] --> LB["Load Balancer / Reverse Proxy (Nginx/HTTPS)"]
    LB --> W1["Moodle Web Node 1 (PHP 8.4)"]
    LB --> W2["Moodle Web Node 2 (PHP 8.4)"]
    W1 --> R["Redis (Session & MUC Cache)"]
    W2 --> R
    W1 --> DB["PostgreSQL 17 (Primary / Replica)"]
    W2 --> DB
    W1 --> S["Shared Storage / S3 + CDN (moodledata, video)"]
    W2 --> S
    CRON["Cron Worker (Scheduled & Adhoc Tasks)"] --> DB
    CRON --> R
    CRON --> S
```

| Quy mô | Đỉnh tải đồng thời (CCU) | Web/PHP Nodes | Database (PostgreSQL 17) | Cache / Session | Lưu trữ (`moodledata`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Vừa / Pilot** | ≤ 200 CCU | 1 node (4 vCPU, 8 GB RAM) | 1 node (4 vCPU, 8 GB RAM, SSD) | Redis 7 (2 GB RAM) | Local SSD / Volume riêng |
| **Doanh nghiệp / Trường lớn** | 500 – 2.000 CCU | 2–4 node sau Load Balancer (8 vCPU, 16 GB RAM/node) | Primary + Read Replica (8–16 vCPU, 32 GB RAM, NVMe) | Redis Cluster / Sentinel (8 GB RAM) | Shared NFS / Object Storage (S3) + CDN cho video |

**Checklist An toàn thông tin & Sao lưu (Backup 3-2-1):**
- Bắt buộc **HTTPS/TLS**, tách mạng nội bộ cho Database & Redis, đặt `moodledata` và `config.php` **ngoài webroot (`public/`)**.
- Cập nhật bản vá bảo mật định kỳ theo nhánh LTS (`MOODLE_503_STABLE`).
- Sao lưu tự động hằng ngày (`pg_dump` + đồng bộ `moodledata`), giữ 3 bản sao trên 2 loại hạ tầng lưu trữ khác nhau, ít nhất 1 bản off-site; kiểm thử phục hồi (restore drill) mỗi quý.
- Thực hiện **Load Testing** bằng `JMeter` / `k6` cho kịch bản thi trắc nghiệm đồng thời trước ngày Go-live.

---

### 5. Lộ trình triển khai 4 giai đoạn (8 tuần)

| Giai đoạn | Thời gian | Đầu việc trọng tâm | Sản phẩm bàn giao |
| :--- | :---: | :--- | :--- |
| **Giai đoạn 1: Khảo sát & Thiết kế** | Tuần 1–2 | Chốt BRD/SRS, sơ đồ cây `Category`, ma trận phân quyền, thiết kế nhận diện thương hiệu, khảo sát SSO/HRM. | Tài liệu Thiết kế Giải pháp (HLD/LLD) & Kịch bản kiểm thử. |
| **Giai đoạn 2: Dựng hạ tầng & Cấu hình** | Tuần 3–4 | Cài đặt Production LMS, cấu hình SSO/LDAP/API, Redis, Cron, SMTP thật, branding giao diện. | Môi trường UAT hoàn chỉnh + Báo cáo tích hợp SSO. |
| **Giai đoạn 3: Số hóa mẫu & UAT** | Tuần 5–6 | Upload gói học liệu SCORM/H5P mẫu, dựng 3–5 khóa học chuẩn, chạy Load Test & UAT với nhóm HR/Giảng viên đại diện. | Biên bản nghiệm thu UAT & Báo cáo chịu tải (Load Test). |
| **Giai đoạn 4: Đào tạo & Go-live** | Tuần 7–8 | Đào tạo Admin / Giảng viên / Học viên, chuyển đổi dữ liệu thật, mở chạy chính thức & trực hỗ trợ Hypercare. | Tài liệu HDSD, Video hướng dẫn & Biên bản Go-live. |

---

### 6. Ma trận đáp ứng kỹ thuật mẫu (Compliance Matrix — chuẩn RFP / Đấu thầu)

| STT | Nhóm tiêu chí | Yêu cầu kỹ thuật | Mức đáp ứng | Ghi chú / Phương án |
| :---: | :--- | :--- | :---: | :--- |
| 1 | Kiến trúc & Dữ liệu | Tự chủ mã nguồn, hỗ trợ triển khai On-premise tại Việt Nam | **Đáp ứng** | Moodle 5.3 LTS (GPLv3), PHP 8.4 + PostgreSQL 17. |
| 2 | Quản trị tổ chức | Phân cấp đơn vị đa tầng, phân quyền riêng theo đơn vị | **Đáp ứng** | `Course Categories` + `Role assignment` theo nhánh. |
| 3 | Tự động hóa ghi danh | Tự động ghi danh theo phòng ban/chi nhánh | **Đáp ứng** | `Cohorts` + `Cohort sync` (kết nối HRM qua API). |
| 4 | Chuẩn học liệu | Hỗ trợ SCORM 1.2, H5P, LTI, mở rộng xAPI | **Đáp ứng** | Core hỗ trợ SCORM 1.2/H5P/LTI; xAPI qua plugin + LRS. |
| 5 | Kiểm soát chất lượng | Khóa lộ trình tuần tự, chống học nhảy cóc | **Đáp ứng** | `Activity completion` + `Restrict access` + `Restricted nav`. |
| 6 | Đánh giá & Thi cử | Trộn đề/đáp án, giới hạn giờ, chống gian lận | **Đáp ứng** | Core `Quiz` + `Safe Exam Browser (SEB)` / plugin Proctoring. |
| 7 | Tích hợp SSO | Đăng nhập một lần qua Microsoft 365 / Google / AD | **Đáp ứng** | Core `OAuth 2` & `LDAP`; `SAML 2.0/OIDC` qua plugin chuẩn. |
| 8 | Báo cáo & Kiểm toán | Xuất Excel sổ điểm, tiến độ & Audit Logs đầy đủ | **Đáp ứng** | `Grades Export`, `Completion Report`, `Logs`, `Report builder`. |

---

## Phần II — Bộ Câu hỏi Khảo sát Khách hàng (Discovery Checklist)

### 1. Năm nhóm câu hỏi thực chiến dành cho Presales

#### Nhóm 1: Quy mô & Đỉnh tải (Sizing)
1. *Tổng số học viên hiện tại là bao nhiêu, và dự kiến tăng trưởng trong 2–3 năm tới?* → **Mục đích:** Xác định quy mô lưu trữ, gói dịch vụ và chiến lược license (nếu so sánh SaaS vs Self-hosted).
2. *Trong trường hợp cao điểm nhất (ngày cuối hạn tuân thủ / giờ thi cuối kỳ), có khoảng bao nhiêu người truy cập hoặc bấm làm bài thi cùng lúc (CCU)?* → **Mục đích:** Tính đúng sizing hạ tầng (1 node vs Load Balancer + Redis + DB Replica), tránh báo giá thiếu gây sập hệ thống.

#### Nhóm 2: Cơ cấu tổ chức & Phân quyền (Governance)
3. *Anh/chị đang muốn phân chia khóa học theo phòng ban, chi nhánh, khoa/bộ môn hay theo nhóm chức danh?* → **Mục đích:** Thiết kế trước cây `Category` & `Cohort` để demo sát thực tế.
4. *Mỗi chi nhánh/khoa có cần người quản lý riêng (chỉ xem và quản trị dữ liệu của đơn vị mình) không?* → **Mục đích:** Đánh giá nhu cầu phân quyền theo `Category` hay cần `multi-tenancy` sâu.

#### Nhóm 3: Học liệu, Đánh giá & Chống học đối phó (Content & Compliance)
5. *Bên mình đã có sẵn học liệu (file Word/PPT/PDF/Video/SCORM) hay cần đơn vị triển khai hỗ trợ số hóa bài giảng mới?* → **Mục đích:** Xác định cơ hội bán kèm **Authoring Tool (`Articulate Storyline` / `ActivePresenter`)** và dịch vụ số hóa học liệu.
6. *Có yêu cầu bắt buộc học hết bài mới được thi, cấm tua video hoặc giám sát chống gian lận khi thi trực tuyến không?* → **Mục đích:** Chốt bài toán demo "ăn tiền" (`Completion` + `Restrict access` + `H5P` / `SEB` / `AI Proctoring`).
7. *Học viên có cần nhận chứng chỉ điện tử tự động sau khi đạt khóa học không?* → **Mục đích:** Đưa plugin `Custom certificate` (PDF + mã QR) vào phạm vi đề xuất.

#### Nhóm 4: Hạ tầng, SSO, Tích hợp & An toàn thông tin (Technical & Security)
8. *Hệ thống dự kiến đặt trên Cloud hay bắt buộc On-premise tại máy chủ nội bộ của đơn vị?* → **Mục đích:** Quyết định chọn mô hình triển khai (đặc biệt với Ngân hàng & Khối Nhà nước).
9. *Người dùng hiện đang đăng nhập bằng hệ thống nào (Microsoft 365, Google Workspace, Active Directory/LDAP, Keycloak, VNeID/SSO riêng)?* → **Mục đích:** Lên phương án tích hợp SSO chính xác (`OAuth 2`, `LDAP`, `SAML 2.0/OIDC`).
10. *Có cần đồng bộ hai chiều danh sách nhân sự/sinh viên hoặc điểm số với HRM / SIS / ERP sẵn có không? Có yêu cầu chứng nhận An toàn thông tin (VD: Cấp độ 2/3) không?* → **Mục đích:** Đánh giá khối lượng tích hợp API, chi phí pentest và hồ sơ bảo mật.

#### Nhóm 5: Ngân sách, Tiến độ & Tiêu chí nghiệm thu (Commercial & Closing)
11. *Mục tiêu dự kiến thời điểm nào hệ thống phải Go-live cho đợt đào tạo đầu tiên?* → **Mục đích:** Đánh giá tính khả thi, chia phase (MVP trước, mở rộng sau).
12. *Sau 6 tháng vận hành, kết quả nào sẽ khiến Ban Lãnh đạo đánh giá dự án này là "thành công"?* → **Mục đích:** Bám sát tiêu chí ra quyết định để viết Executive Summary của Proposal và chốt hợp đồng.

---

### 2. Trọng tâm tư vấn nhanh cho 3 tệp khách hàng chính

| Tiêu chí | Doanh nghiệp (Corporate) | Trường Đại học / Giáo dục | Khối Nhà nước (B2G) |
| :--- | :--- | :--- | :--- |
| **Nỗi đau lớn nhất** | Onboarding chậm, tốn công HR, nhân viên học đối phó, khó đo KPI. | Quản lý hàng chục nghìn SV, thi cuối kỳ quá tải, gian lận thi online. | Yêu cầu pháp lý, bảo mật dữ liệu nội địa, kiểm toán & báo cáo hành chính. |
| **Tính năng phải demo đầu tiên** | `Cohort sync`, lộ trình Onboarding tuần tự, `H5P` chống tua, dashboard báo cáo HR, SSO Microsoft 365. | `Quiz` trộn đề từ ngân hàng câu hỏi lớn, `SEB` / Proctoring, đồng bộ SIS, nộp bài/chấm điểm (`Assignments/Rubric`). | Phân quyền đa cấp, **`Audit Logs`** chi tiết IP/thời gian, xuất báo cáo theo mẫu, lưu trữ On-premise. |
| **Yếu tố chốt deal** | ROI rõ ràng, triển khai nhanh, giao diện đẹp + học tốt trên mobile. | Ổn định giờ thi cao điểm, hỗ trợ giảng viên dễ sử dụng, tích hợp `Zoom/Teams`. | Hồ sơ năng lực, tuân thủ ATTN (Cấp độ 2/3), đáp ứng đầy đủ Compliance Matrix đấu thầu, hỗ trợ kỹ thuật tại Việt Nam. |

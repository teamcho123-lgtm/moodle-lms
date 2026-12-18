# Hướng dẫn Thực hành Moodle LMS cho Vị trí Presales / Solution Consultant

Tài liệu tổng hợp **3 khoảng trống thường gặp (góc nhìn nhà tuyển dụng)** và **lộ trình thực hành ~75 phút** trực tiếp trên môi trường Moodle 5.3 LTS self-hosted (`http://localhost:8080`).

Điểm cốt lõi của buổi phỏng vấn Presales không nằm ở việc cài đặt hay lập trình Moodle, mà nằm ở **3 năng lực quyết định**:

1. **Phản xạ demo trực tiếp (Muscle memory):** Tự tin điều khiển màn hình trước mặt khách hàng / hội đồng mà không bị khựng.
2. **Tư duy nghiệp vụ đào tạo (End-to-end learning workflow):** Hiểu bài toán khách hàng cần giải quyết (kiểm soát chất lượng học, chống học đối phó, xuất báo cáo chứng minh tuân thủ), chứ không chỉ biết "chạy được file SCORM".
3. **Bức tranh quản trị cấp hệ thống (Enterprise readiness):** Biết mở đúng chỗ và giải thích đúng khái niệm khi khách hỏi về quy mô tổ chức, tích hợp SSO, mở rộng tính năng và nhận diện thương hiệu.

---

## Phân tích chi tiết từng khoảng trống & Cách bù trực tiếp

### Khoảng trống 1: Tự tay thao tác thay vì chỉ quan sát AI làm

- **Góc nhìn nhà tuyển dụng:** Khi phỏng vấn Presales, rất dễ có bài test kiểu *"Bạn share màn hình tạo giúp anh 1 khóa học mẫu, up bài giảng và giả lập học viên vào học xem điểm đổ về thế nào"*. Nếu chỉ nhìn công cụ AI bấm, bạn sẽ quen mắt nhưng dễ quên vị trí nút bấm, quên bước bật **Edit mode**, quên đổi vai trò hoặc dùng tài khoản học viên để test, dẫn đến lúng túng khi demo thật.
- **Nhiệm vụ cần tự làm (tắt AI, tự bấm 100%):**
  1. Tạo 1 tài khoản học viên thật (ví dụ `hocvien1`) trong `Site administration → Users → Add a new user`.
  2. Tự tạo 1 khóa học mới (`My courses` hoặc `Site administration → Courses → Add a new course`), ghi danh `hocvien1` với vai trò `Student` (tab **Participants → Enrol users**).
  3. Bật **Edit mode** (góc trên bên phải), thêm hoạt động **SCORM package**, tự kéo thả file `.zip`, chỉnh cài đặt chấm điểm (**Grade**) và **Activity completion**.
  4. Mở **cửa sổ ẩn danh (Incognito)** đăng nhập bằng `hocvien1`, tự học xong gói SCORM.
  5. Quay lại cửa sổ `admin`, kiểm tra trạng thái hoàn thành và điểm số vừa đổ về.
- **Tiêu chí đạt:** Làm lại trọn luồng này trong **dưới 5–7 phút** mà không cần tra cứu.

---

### Khoảng trống 2: Trải nghiệm bộ 3 tính năng khách hàng hay hỏi nhất (ngoài SCORM)

Khách hàng Doanh nghiệp (tuân thủ nội quy/onboarding), Trường học (thi cử/đánh giá), và Nhà nước (đào tạo công chức/chứng chỉ) gần như **luôn hỏi 3 câu**:

1. *"Làm sao tổ chức thi trắc nghiệm, trộn đề, giới hạn thời gian?"* → **Quiz**
2. *"Làm sao cấm học viên bỏ qua bài giảng nhảy thẳng vào làm bài thi?"* → **Activity completion + Restrict access**
3. *"Làm sao quản lý / giảng viên biết ai học xong, ai chưa học, được mấy điểm và xuất Excel?"* → **Grades + Reports**

- **Nhiệm vụ cần tự làm trong chính khóa học vừa tạo:**
  1. **Thiết lập Activity completion cho SCORM:** Vào cài đặt SCORM → mục **Completion conditions** → chọn **Add requirements** (yêu cầu trạng thái `Passed` hoặc `Completed` hoặc đạt điểm tối thiểu).
  2. **Tạo bài kiểm tra (Quiz):**
     - Thêm hoạt động **Quiz** → cấu hình **Timing** (giới hạn thời gian, ví dụ 15 phút), **Grade** (`Grade to pass`, số lần làm bài `Attempts allowed`), **Question behaviour** (xáo trộn đáp án).
     - Bấm **Add question** tạo thử 3–4 câu hỏi khác nhau (`Multiple choice`, `True/False`, `Short answer`) và bật **Shuffle** để biết cách trộn đề.
  3. **Chặn học nhảy cóc (Restrict access):**
     - Trong cài đặt của **Quiz**, mở mục **Restrict access → Add restriction → Activity completion**.
     - Chọn điều kiện: *"Học viên phải hoàn thành (marked complete) bài SCORM trước đó mới được mở Quiz"*.
     - *Kiểm chứng bằng cửa sổ ẩn danh (`hocvien1`):* Thấy Quiz bị khóa (mờ/hiện điều kiện), học xong SCORM thì Quiz tự mở khóa — đây là khoảnh khắc thuyết phục nhất khi demo cho khách hàng.
  4. **Xem Sổ điểm & Báo cáo (Grades / Reports):**
     - Vào tab **Grades** của khóa học: xem **Grader report** (bảng điểm tổng hợp lớp), thử chuyển sang **Export → Excel spreadsheet**.
     - Vào tab **Reports** của khóa học: mở **Activity completion** (ma trận tick xanh từng học viên × từng bài học) và **Logs** (nhật ký truy vết hành vi — khối Nhà nước/Doanh nghiệp kiểm toán rất quan tâm phần này).
     - Mở lại chính hoạt động **SCORM** → tab **Reports** để xem số lần vào học (`Attempts`), thời gian học, chi tiết từng tương tác (`Interactions report`).

---

### Khoảng trống 3: Nắm bản đồ 5 nhóm trong `Site administration`

Làm Presales không cần cấu hình sâu từng dòng, nhưng phải **bấm đúng đường dẫn ngay lập tức** và **nói được giá trị nghiệp vụ** của 5 nhóm sau:

| Nhóm khách hay hỏi | Đường dẫn trên Moodle 5.3 | Cần mở ra xem gì & nói gì với khách (góc độ Presales) |
| :--- | :--- | :--- |
| **1. Phân nhóm học viên (`Users / Cohorts`)** | `Site administration → Users → Accounts → Cohorts` | Hiểu **Cohort** là nhóm cấp toàn hệ thống (theo phòng ban, chi nhánh, khóa tuyển sinh). Khi dùng **Cohort sync**, thêm nhân viên mới vào phòng Kinh doanh là tự động được ghi danh vào toàn bộ khóa học bắt buộc của phòng đó — giảm tải vận hành thủ công. |
| **2. Cây thư mục khóa học (`Courses / Categories`)** | `Site administration → Courses → Manage courses and categories` | Thử tạo cây thư mục 2 cấp (VD: *Khối Kỹ thuật → An toàn thông tin*, *Khối Kinh doanh → Kỹ năng bán hàng*). Giải thích được Moodle cho phép **phân quyền quản trị theo từng Category** (trưởng khoa / HR chi nhánh chỉ quản lý cây của đơn vị mình). |
| **3. Đăng nhập một lần SSO (`Authentication`)** | `Site administration → Plugins → Authentication → Manage authentication` | Biết chỗ bật/tắt các phương thức xác thực có sẵn (**OAuth 2** cho Google/Microsoft Entra ID/Azure AD, **LDAP** cho Active Directory nội bộ, **Shibboleth**), và biết cách trả lời khi khách hỏi **SAML 2.0 / OpenID Connect / đồng bộ từ HRM**: Moodle hỗ trợ qua plugin chuẩn hoặc Web Services API. |
| **4. Hệ sinh thái mở rộng (`Plugins`)** | `Site administration → Plugins → Plugins overview` & `Install plugins` | Giải thích thế mạnh lớn nhất của Moodle self-hosted: kiến trúc module hóa (Activity, Theme, Auth, Enrolment, Report, AI providers...), có hơn 2.000 plugin cộng đồng (VD: Zoom/MS Teams/BigBlueButton, chứng chỉ `Custom certificate`, gamification `Level Up XP`, chấm công `Attendance`) và hoàn toàn tùy biến được theo yêu cầu riêng. |
| **5. Đổi logo & thương hiệu (`Appearance`)** | `Site administration → Appearance → Logos` và `Themes → Boost` | Thử đổi **Brand colour** (màu chủ đạo) hoặc tải thử **Logo** lên để thấy giao diện đổi màu ngay lập tức. Khi khách hỏi *"Có làm giống nhận diện thương hiệu / giao diện hiện đại hơn được không?"*, chỉ vào đây và giải thích 3 cấp độ: đổi màu/logo nhanh, cài theme thương mại/cộng đồng (Edwiser RemUI, Moove, Adaptable), hoặc phát triển Child Theme từ Boost. |

---

## Lộ trình thực hành đề xuất (~75 phút tự làm)

1. **Chặng 1 (20 phút) – Tự xây 1 khóa học chuẩn demo:** Tạo 1 Category mẫu, 1 Course mẫu, 1 tài khoản `hocvien1`, tải SCORM + tạo 1 Quiz 3 câu hỏi + đặt `Activity completion` & `Restrict access`.
2. **Chặng 2 (15 phút) – Đóng vai học viên & quản trị viên:** Dùng trình duyệt ẩn danh đóng vai `hocvien1` trải nghiệm bị chặn Quiz → học xong SCORM → mở khóa Quiz → làm bài thi → sang cửa sổ Admin kiểm tra `Grades`, `Activity completion report`, `SCORM report`, xuất thử 1 file Excel.
3. **Chặng 3 (20 phút) – Đi tour 5 mục `Site administration`:** Tự bấm vào đúng 5 mục ở bảng trên, tạo thử 1 Cohort, tạo 2 Category, xem trang `Manage authentication`, xem `Plugins overview`, đổi thử `Brand colour` trong `Appearance → Themes → Boost`.
4. **Chặng 4 (20 phút) – Tự diễn tập bài Demo 10 phút (nói thành tiếng):** Giả lập đang đứng trước khách hàng doanh nghiệp/trường học, đi liền mạch từ **giao diện thương hiệu → cấu trúc cây khóa học → trải nghiệm học viên (SCORM bị ràng buộc → Quiz) → báo cáo quản lý & khả năng tích hợp SSO/Plugin**.

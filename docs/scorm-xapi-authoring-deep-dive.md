# Cẩm nang Chuyên sâu: SCORM 1.2 vs SCORM 2004 vs xAPI & Công cụ Soạn Bài giảng (`Storyline` / `ActivePresenter`)

Tài liệu kỹ thuật kết hợp góc nhìn **Presales E-learning**, giúp bạn tự tin tư vấn chuẩn học liệu, công cụ soạn bài giảng tương tác và xử lý ngay các tình huống lỗi thực tế khi triển khai cho Doanh nghiệp, Trường học và khối Nhà nước.

---

## Phần I — So sánh chuyên sâu `SCORM 1.2` vs `SCORM 2004` vs `xAPI` (+ `cmi5` & `H5P`)

### 1. Bảng so sánh kỹ thuật & nghiệp vụ

| Tiêu chí | **SCORM 1.2** | **SCORM 2004** *(Ed. 2–4)* | **xAPI (Tin Can API)** | **cmi5** *(tham khảo thêm)* |
| :--- | :--- | :--- | :--- | :--- |
| **Cơ chế giao tiếp** | JavaScript API (`window.API`) chạy trực tiếp trong trình duyệt, phụ thuộc phiên LMS. | JavaScript API (`window.API_1484_11`) chạy trong trình duyệt, phụ thuộc phiên LMS. | **REST API (JSON)** gửi câu lệnh tới **LRS (Learning Record Store)**. | Kết hợp tính kỷ luật khởi chạy của SCORM trên LMS với dữ liệu giàu có của xAPI. |
| **Nơi lưu dữ liệu** | Trong database của chính LMS. | Trong database của chính LMS. | Lưu trong **LRS** (độc lập hoặc tích hợp), đồng bộ được nhiều nguồn. | Lưu trong **LRS** kết hợp phiên học do LMS quản lý. |
| **Giới hạn `suspend_data`** *(lưu trạng thái quay lại đúng slide)* | **4.096 ký tự** *(điểm yếu kinh điển của bài dài!)*. | **64.000 ký tự** (rộng gấp ~15 lần SCORM 1.2). | **Không giới hạn cứng** (tùy năng lực LRS). | Không giới hạn cứng. |
| **Trạng thái hoàn thành & Đạt** | **Gộp chung 1 biến** `cmi.core.lesson_status` (`passed`, `completed`, `failed`, `incomplete`, `browsed`, `not attempted`). | **Tách riêng 2 biến:** `cmi.completion_status` (học hết chưa) & `cmi.success_status` (đỗ/trượt). | Cấu trúc **Statement** linh hoạt: **`Actor – Verb – Object`** (VD: *An – answered – Câu 3*). | Định nghĩa sẵn tập câu lệnh chuẩn (`initialized`, `completed`, `passed`, `failed`, `terminated`). |
| **Theo dõi ngoài LMS / Mobile / Offline** | Kém — bắt buộc mở online qua trình duyệt từ LMS. | Kém — vẫn phụ thuộc trình duyệt & kết nối LMS. | **Rất mạnh** — ghi nhận được Mobile App, VR/AR, game, hội thảo offline, đọc tài liệu. | Tốt — hỗ trợ đa thiết bị & đồng bộ sau. |
| **Sequencing (rẽ nhánh phức tạp)** | Không hỗ trợ gốc (chỉ điều khiển trong nội bộ gói bài giảng). | Có hỗ trợ Sequencing & Navigation (rất phức tạp, ít LMS hỗ trợ đồng đều). | Linh hoạt qua rule ở ứng dụng/LRS. | Do LMS điều phối phiên học. |
| **Mức độ tương thích thực tế với Moodle** | **Tốt nhất / Khuyên dùng** (Moodle tối ưu chuẩn SCORM 1.2 ổn định nhất). | **Hạn chế** — Moodle không hỗ trợ đầy đủ mọi đặc tả SCORM 2004 (đặc biệt Sequencing). | Cần **LRS ngoài** (VD: Learning Locker, Veracity) + plugin (`mod_xapi`, `logstore_xapi`). | Đang mở rộng dần, cần plugin `mod_cmi5launch` nếu dùng trên Moodle. |

> **Lưu ý về `H5P`:** Trên Moodle 5.x, **H5P** được tích hợp sẵn gốc (Core) — không cần đóng gói `.zip` phức tạp, tải nhanh, hiển thị tốt trên mobile, đặc biệt mạnh cho **Interactive Video** (chèn câu hỏi giữa video để chống tua), Flashcards, Kéo thả.

### 2. Quy tắc tư vấn Presales (Nên chọn chuẩn nào?)
- **Chọn `SCORM 1.2`** khi: khách hàng cần triển khai nhanh trên **Moodle / LMS phổ thông**, bài giảng ngắn–trung bình (10–25 slide), chỉ cần theo dõi *tiến độ hoàn thành + điểm số + thời gian học*. Đây vẫn là chuẩn phổ biến nhất tại Việt Nam (~80% dự án).
- **Chọn `SCORM 2004`** khi: bài giảng rất dài, nhiều biến/state cần lưu `suspend_data` vượt 4.096 ký tự và LMS đích **cam kết hỗ trợ tốt SCORM 2004** (nên kiểm thử trước trên Moodle!).
- **Chọn `xAPI + LRS`** khi: khách hàng là tập đoàn/đại học lớn muốn gom dữ liệu học tập từ **nhiều nguồn** (LMS + App di động + VR/mô phỏng + hoạt động ngoài thực địa + offline) về một kho phân tích tập trung (`LRS`).
- **Chọn `H5P`** khi: muốn sản xuất nhanh các học liệu tương tác nhẹ (đặc biệt video có câu hỏi bật lên chống tua) trực tiếp ngay trên Moodle mà không tốn license công cụ authoring.

---

## Phần II — Công cụ Soạn Bài giảng Tương tác: `Articulate Storyline 360` vs `ActivePresenter`

### 1. Bảng so sánh trực diện (đặc biệt sát thị trường Việt Nam & Khoa Trí)

| Tiêu chí | **Articulate Storyline 360** | **ActivePresenter** *(Atomi Systems)* |
| :--- | :--- | :--- |
| **Định vị & Độ phổ biến** | Chuẩn mực quốc tế số 1 cho **e-learning tương tác & tình huống (scenario-based)**; phổ biến ở tập đoàn lớn, ngân hàng, trường đại học. | Rất phổ biến tại **Việt Nam & khối trường học / trung tâm / doanh nghiệp vừa** (sản phẩm của công ty Việt Nam, hỗ trợ tiếng Việt tốt). |
| **Điểm mạnh nổi bật** | Tương tác nhánh rẽ phức tạp (gamification, mô phỏng hội thoại, variables mạnh), đi kèm hệ sinh thái **Articulate 360** (Rise 360 responsive cực nhanh, thư viện nhân vật & template khổng lồ). | **Tích hợp sẵn quay màn hình + chỉnh sửa video chuyên sâu** (rất mạnh khi làm video hướng dẫn phần mềm), giao diện dễ tiếp cận, xuất **HTML5, Video, PPT, SCORM 1.2/2004, xAPI**. |
| **Mô hình bản quyền** | Thuê bao theo năm (subscription, chi phí cao hơn — tính bằng USD/user/năm). | Có **bản miễn phí** để học/thử nghiệm (chỉ gắn watermark khi xuất nâng cao ở một số tính năng); bản Pro phí mềm hơn, mua bản quyền linh hoạt. |
| **Hệ điều hành** | Chạy gốc trên **Windows** (Mac dùng qua máy ảo/Parallels). | Hỗ trợ cả **Windows và macOS**. |
| **Góc nhìn khi phỏng vấn Khoa Trí** | Khoa Trí phân phối & triển khai giải pháp **Articulate 360 (Storyline)** kết hợp nền tảng **LOOP LMS** và dịch vụ số hóa học liệu — nắm chắc khái niệm Storyline là điểm cộng rất lớn. | Dễ cài đặt miễn phí ngay trên máy cá nhân để tự tay làm 1 gói SCORM mẫu upload thử lên Moodle chứng minh năng lực thực hành. |

### 2. Năm khái niệm lõi cần nói trôi chảy trước khách hàng
1. **Slide & Slide Layers:** Một slide có thể chứa nhiều lớp (`Layer`) chồng lên nhau để hiển thị phản hồi Đúng/Sai, pop-up giải thích hoặc thông tin bổ sung mà không phải nhảy sang slide khác.
2. **States:** Các trạng thái hiển thị của một đối tượng (ví dụ nút bấm: `Normal`, `Hover`, `Selected`, `Visited`, `Disabled`).
3. **Triggers:** Luật điều khiển tương tác dạng `Action – When – Condition` (VD: *Mở Layer "Chính xác" khi người học click nút Submit nếu biến `score >= 80`*).
4. **Variables:** Biến lưu dữ liệu xuyên suốt bài giảng (tên người học, điểm số, số lượt thử, cờ kiểm tra đã xem hết các mục chưa).
5. **Player & Restricted Navigation:** Cấu hình giao diện khung bài giảng (menu, nút Next/Prev, thanh tua seekbar) — khóa **Restricted** giúp ngăn học viên bấm Next bỏ qua hoặc kéo tua nhanh thanh tiến độ.

### 3. Checklist `Publish to LMS` chuẩn không lỗi
- [ ] **Output format:** Chọn đúng `SCORM 1.2` (ưu tiên cho Moodle) hoặc `xAPI` (nếu có LRS).
- [ ] **Reporting / Status:** Chọn cặp trạng thái khớp với cài đặt `Activity completion` trên LMS:
  - Dùng `Passed/Incomplete` hoặc `Completed/Incomplete` (tránh `Passed/Failed` nếu muốn học viên làm lại thoải mái khi chưa đạt, tùy chính sách khóa học).
- [ ] **Tracking criteria:** Chốt rõ điều kiện tính hoàn thành — theo *số slide đã xem* (VD: 100% slide), *kết quả Quiz slide*, hoặc *trigger hoàn thành*.
- [ ] **Resume:** Bật chế độ **`Always resume`** (hoặc `Prompt to resume`) để học viên rớt mạng/thoát ra vào lại đúng slide đang học.
- [ ] **Cấu trúc file `.zip`:** Đảm bảo file `imsmanifest.xml` nằm **ngay ở thư mục gốc** bên trong file `.zip` (không lồng trong 1 thư mục con thừa).

---

## Phần III — 5 Lỗi Triển khai SCORM Kinh điển Ngoài Thực tế & Cách Xử lý

### Lỗi 1: Học viên học xong bài giảng nhưng LMS vẫn báo "Chưa hoàn thành" hoặc không có điểm
- **Nguyên nhân gốc:** Lệch cấu hình giữa công cụ soạn bài và LMS — ví dụ bài giảng gửi trạng thái `completed` nhưng trên Moodle lại đặt `Require status = Passed`, hoặc tác giả đặt tracking theo `Quiz result slide` nhưng bài không có Quiz slide / học viên thoát trước khi tới slide cuối.
- **Cách xử lý:**
  1. Đồng bộ cặp trạng thái (`Passed` ↔ `Passed`, hoặc `Completed` ↔ `Completed`) ở **cả hai đầu**: lúc `Publish` và mục `Activity completion` trên Moodle.
  2. Trên `Storyline` / `ActivePresenter`, đảm bảo trigger gửi hoàn thành chạy trước khi đóng cửa sổ.
  3. Kiểm tra thực tế bằng chế độ **`Enable SCORM debugging`** trong Moodle (chỉ bật tạm khi test) để đọc chính xác giá trị `LMSGetValue` / `LMSSetValue`.

### Lỗi 2: Mở lại bài giảng bị mất tiến độ, quay về slide 1
- **Nguyên nhân gốc:**
  - Chưa bật chế độ **Resume** khi publish gói SCORM.
  - Bài giảng SCORM 1.2 quá dài/nhiều câu hỏi tương tác làm dữ liệu **`cmi.suspend_data` vượt ngưỡng 4.096 ký tự**, bị LMS cắt cụt chuỗi nên không khôi phục được trạng thái.
- **Cách xử lý:**
  1. Kiểm tra đã bật `Resume` trong Player settings khi xuất bài.
  2. Rút gọn bài giảng dài thành nhiều module/gói SCORM nhỏ hơn (10–15 phút/gói — tốt cho cả trải nghiệm học micro-learning!).
  3. Giảm trạng thái lưu không cần thiết (đặt các slide tĩnh là `Reset to initial state` thay vì `Resume saved state`), hoặc chuyển sang **SCORM 2004 / xAPI** nếu LMS hỗ trợ đầy đủ.

### Lỗi 3: Upload lên Moodle báo lỗi `Incorrect file package` / `imsmanifest.xml not found`
- **Nguyên nhân gốc:** Người dùng giải nén rồi **tự nén lại cả thư mục cha**, khiến đường dẫn bên trong `.zip` trở thành `BaiGiang/imsmanifest.xml` thay vì `imsmanifest.xml` ở ngay cấp gốc.
- **Cách xử lý:** Luôn dùng trực tiếp file `.zip` do `Storyline`/`ActivePresenter` xuất ra; nếu bắt buộc nén lại, phải **chọn toàn bộ file bên trong thư mục** rồi nén, đảm bảo mở file `.zip` lên là thấy `imsmanifest.xml` ngay lập tức.

### Lỗi 4: Gói SCORM quá nặng (chứa nhiều video HD) gây lỗi upload hoặc giật lag
- **Nguyên nhân gốc:** Nhúng nhiều video độ phân giải cao (500 MB – 2 GB) thẳng vào gói SCORM, vượt giới hạn `upload_max_filesize` / `post_max_size` của PHP/Nginx hoặc làm nghẽn băng thông khi hàng trăm học viên mở bài cùng lúc.
- **Cách xử lý:**
  1. Nén video tối ưu web (`H.264 / MP4`, 720p, bitrate hợp lý) trước khi đưa vào công cụ soạn bài.
  2. Tách video nặng lên **Streaming Server / Object Storage + CDN** (hoặc dùng `H5P Interactive Video` trỏ nguồn tối ưu) thay vì nhồi hết vào 1 file `.zip` SCORM.
  3. Trên hạ tầng server, kiểm tra đồng bộ giới hạn upload giữa **Reverse Proxy (`client_max_body_size`) → PHP (`upload_max_filesize`, `post_max_size`, `max_execution_time`) → Moodle Course settings**.

### Lỗi 5: Mất mạng giữa chừng / chặn popup & cookie khiến rớt `LMSCommit`
- **Nguyên nhân gốc:** SCORM giao tiếp với LMS qua phiên trình duyệt; nếu học viên mất Wi-Fi, đóng gấp trình duyệt, mở quá nhiều tab hoặc trình duyệt chặn **pop-up / third-party cookie** khi nhúng `iframe`, lệnh `LMSCommit` / `LMSFinish` không kịp gửi về server → mất phiên học.
- **Cách xử lý:**
  1. Cấu hình `Display package` mở trong **cửa sổ hiện tại (`Current window`)** thay vì popup nếu không bắt buộc, hạn chế lỗi bị trình duyệt chặn.
  2. Đảm bảo toàn bộ LMS và học liệu chạy cùng domain qua **HTTPS**, không bị lỗi mixed-content (`http` lồng trong `https`).
  3. Bật **SCORM API Activity Log / Debugger** trên Moodle khi tái hiện lỗi để kiểm tra chính xác lệnh `LMSCommit` trả về `true` hay `false` và mã lỗi là gì (VD: mất session `error 101` / quá ký tự `error 405`).

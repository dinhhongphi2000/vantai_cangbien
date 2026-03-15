# BẢNG BÁO GIÁ DỰ ÁN — GIAI ĐOẠN 1: ĐẾN BÁO GIÁ (PRICING)

> **Ngày tạo:** 15/03/2026  
> **Dự án:** Phần mềm quản lý nội bộ + Website public cho công ty Freight Forwarder  
> **Phạm vi:** Giai đoạn 1 — từ Public Website đến Quotation (chưa bao gồm Shipment, Trucking, Chứng từ, Kế toán, Báo cáo)  
> **Ghi chú:** Cột **Giá (VNĐ)** để trống — điền theo thỏa thuận  
> **Đơn vị thời gian:** ngày công (1 ngày = 8h)

---

## MỤC LỤC

1. [Tổng hợp theo Phase](#1-tổng-hợp-theo-phase)
2. [Chi tiết — Phần A: Public Website](#2-chi-tiết--phần-a-public-website)
3. [Chi tiết — Phần B: Hệ thống nội bộ](#3-chi-tiết--phần-b-hệ-thống-nội-bộ)
4. [Hạ tầng & Vận hành](#4-hạ-tầng--vận-hành)
5. [Tổng kết báo giá](#5-tổng-kết-báo-giá)

---

## 1. TỔNG HỢP THEO PHASE

| Phase | Nội dung | Thiết kế (ngày) | Phát triển (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|
| **Phase 0** | Phân tích & Thiết kế tổng thể | ___ | — | — | ___ | ___________ |
| **Phase 1** | Public Website (6 trang + i18n) | ___ | ___ | ___ | ___ | ___________ |
| **Phase 2** | Nền tảng nội bộ (Auth + Master Data) | ___ | ___ | ___ | ___ | ___________ |
| **Phase 3** | Pricing + Quotation + Lead/Round Robin | ___ | ___ | ___ | ___ | ___________ |
| **Phase 4** | Testing tổng thể + UAT | — | — | ___ | ___ | ___________ |
| **Phase 5** | Deploy + Training | — | ___ | — | ___ | ___________ |
| | **TỔNG GIAI ĐOẠN 1** | **___** | **___** | **___** | **___** | **___________** |

---

## 2. CHI TIẾT — PHẦN A: PUBLIC WEBSITE

### A1. Thiết kế UI/UX Website

| ID | Hạng mục thiết kế | Mô tả | Số ngày | Giá (VNĐ) |
|---|---|---|---|---|
| D-01 | Thiết kế tổng thể | Style guide, màu sắc, typography, component library | ___ | ___________ |
| D-02 | Thiết kế Trang chủ (Home) | Hero banner, dịch vụ nổi bật, dự án, đối tác, CTA | ___ | ___________ |
| D-03 | Thiết kế Giới thiệu (About) | Milestones, sứ mệnh, gallery, ban lãnh đạo | ___ | ___________ |
| D-04 | Thiết kế Dịch vụ (Services) | Trang list + trang chi tiết dịch vụ + FAQ | ___ | ___________ |
| D-05 | Thiết kế Dự án (Projects) | Trang list (grid + filter) + trang chi tiết dự án | ___ | ___________ |
| D-06 | Thiết kế Tuyển dụng (Jobs) | Trang list + trang chi tiết + form ứng tuyển | ___ | ___________ |
| D-07 | Thiết kế Liên hệ & Báo giá | Form báo giá, trang cảm ơn, bản đồ, thông tin LH | ___ | ___________ |
| D-08 | Thiết kế Responsive | Responsive cho Mobile + Tablet cho tất cả trang | ___ | ___________ |
| D-09 | Thiết kế email template | Email xác nhận (3 ngôn ngữ), email thông báo Sales | ___ | ___________ |
| | **Tổng thiết kế Website** | | **___** | **___________** |

### A2. Phát triển tính năng Public

| ID | Tính năng | Mô tả | Thiết kế (ngày) | Dev (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|---|
| PW-01 | Trang chủ (Home) | Hero slider, cards dịch vụ, dự án nổi bật, logo đối tác, CTA | ___ | ___ | ___ | ___ | ___________ |
| PW-02 | Giới thiệu (About) | Timeline milestones, sứ mệnh/tầm nhìn, gallery lightbox | ___ | ___ | ___ | ___ | ___________ |
| PW-03 | Dịch vụ (Services) | Trang list + 7 trang chi tiết dịch vụ + FAQ accordion | ___ | ___ | ___ | ___ | ___________ |
| PW-04 | Dự án tiêu biểu (Projects) | Trang list grid + filter + trang chi tiết + album ảnh | ___ | ___ | ___ | ___ | ___________ |
| PW-05 | Tuyển dụng (Jobs) | Danh sách vị trí + chi tiết + form ứng tuyển (upload CV) | ___ | ___ | ___ | ___ | ___________ |
| PW-06 | Liên hệ & Báo giá | Form báo giá (14 trường), CAPTCHA, trang cảm ơn, map | ___ | ___ | ___ | ___ | ___________ |
| PW-07 | Đa ngôn ngữ (i18n) | 3 ngôn ngữ (VI/EN/ZH): URL prefix, switcher, auto-detect, SEO hreflang | ___ | ___ | ___ | ___ | ___________ |
| PW-08 | SEO & Performance | SSR, meta tags đa ngôn ngữ, sitemap, structured data, image optimize | ___ | ___ | ___ | ___ | ___________ |
| PW-09 | Email tự động | Email xác nhận KH (3 ngôn ngữ), email thông báo Sales, nhắc nhở | ___ | ___ | ___ | ___ | ___________ |
| PW-10 | Admin CMS nội dung | Quản lý nội dung trang (dịch vụ, dự án, tuyển dụng, gallery) từ backend | ___ | ___ | ___ | ___ | ___________ |
| | **Tổng Public Website** | | **___** | **___** | **___** | **___** | **___________** |

---

## 3. CHI TIẾT — PHẦN B: HỆ THỐNG NỘI BỘ

### B0. Phân tích & Thiết kế tổng thể

| ID | Hạng mục | Mô tả | Số ngày | Giá (VNĐ) |
|---|---|---|---|---|
| DS-01 | Phân tích nghiệp vụ (BA) | Hoàn thiện SRS, user story, acceptance criteria | ___ | ___________ |
| DS-02 | Thiết kế database (ERD) | Tables liên quan (Auth, Master Data, Pricing, Quotation, Lead), quan hệ, index | ___ | ___________ |
| DS-03 | Thiết kế UI/UX hệ thống nội bộ | Wireframe + Mockup tất cả màn hình GĐ1 (Figma) | ___ | ___________ |
| DS-04 | Thiết kế kiến trúc hệ thống | Architecture, API design, deployment diagram | ___ | ___________ |
| | **Tổng thiết kế nội bộ** | | **___** | **___________** |

### B1. Auth & User Management

| ID | Tính năng | Mô tả | Thiết kế (ngày) | Dev (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|---|
| UM-01 | Đăng nhập / Đăng xuất | Login bằng username/email + password, JWT | ___ | ___ | ___ | ___ | ___________ |
| UM-02 | Quản lý tài khoản | CRUD user (nhân viên) | ___ | ___ | ___ | ___ | ___________ |
| UM-03 | Quản lý vai trò (Role) | CRUD role, gán nhiều role cho 1 user | ___ | ___ | ___ | ___ | ___________ |
| UM-04 | Phân quyền chi tiết | Gán permission cho role, ma trận quyền | ___ | ___ | ___ | ___ | ___________ |
| UM-05 | Đổi mật khẩu | User tự đổi mật khẩu | ___ | ___ | ___ | ___ | ___________ |
| UM-06 | Thông báo nội bộ (Notification) | Thông báo Pricing Request, lead mới, nhắc nhở | ___ | ___ | ___ | ___ | ___________ |
| UM-07 | Nhật ký hoạt động (Activity Log) | Ghi log mọi thao tác trên hệ thống | ___ | ___ | ___ | ___ | ___________ |
| | **Tổng Auth & Users** | | **___** | **___** | **___** | **___** | **___________** |

### B2. Master Data

| ID | Tính năng | Mô tả | Thiết kế (ngày) | Dev (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|---|
| MD-01 | Quản lý Khách hàng | CRUD Shipper / Consignee (19 trường) | ___ | ___ | ___ | ___ | ___________ |
| MD-02 | Quản lý Hãng tàu | CRUD Carrier (ocean, air, road) | ___ | ___ | ___ | ___ | ___________ |
| MD-03 | Quản lý Nhà xe | CRUD công ty vận tải nội địa | ___ | ___ | ___ | ___ | ___________ |
| MD-04 | Quản lý Đại lý nước ngoài | CRUD Overseas Agent | ___ | ___ | ___ | ___ | ___________ |
| MD-05 | Quản lý Cảng (Port) | CRUD Port (UN/LOCODE) | ___ | ___ | ___ | ___ | ___________ |
| MD-06 | Quản lý Kho / Depot | CRUD Warehouse, Depot | ___ | ___ | ___ | ___ | ___________ |
| MD-07 | Quản lý Loại container | CRUD container type (20DC, 40HC, ...) | ___ | ___ | ___ | ___ | ___________ |
| MD-08 | Quản lý Loại hàng hóa | CRUD commodity | ___ | ___ | ___ | ___ | ___________ |
| MD-09 | Danh mục phí Local Services | CRUD charge types (THC, B/L fee, ...) | ___ | ___ | ___ | ___ | ___________ |
| MD-10 | Quản lý Đơn vị tính | CRUD unit (per cont, per CBM, ...) | ___ | ___ | ___ | ___ | ___________ |
| MD-11 | Quản lý Tiền tệ & Tỷ giá | CRUD currency + tỷ giá hàng ngày | ___ | ___ | ___ | ___ | ___________ |
| | **Tổng Master Data** | | **___** | **___** | **___** | **___** | **___________** |

### B3. Pricing

| ID | Tính năng | Mô tả | Thiết kế (ngày) | Dev (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|---|
| PR-01 | Quản lý bảng giá cước | CRUD Rate Card theo tuyến/hãng tàu/container | ___ | ___ | ___ | ___ | ___________ |
| PR-02 | Tra giá cước | Tìm giá theo POL→POD + loại container | ___ | ___ | ___ | ___ | ___________ |
| PR-03 | Pricing Request | Sales gửi yêu cầu → Pricing xử lý → hoàn tất | ___ | ___ | ___ | ___ | ___________ |
| PR-04 | Lịch sử giá | Xem lịch sử thay đổi giá theo tuyến | ___ | ___ | ___ | ___ | ___________ |
| PR-05 | Import giá hàng loạt | Upload Excel bảng giá | ___ | ___ | ___ | ___ | ___________ |
| PR-06 | Cảnh báo giá hết hạn | Tự động cảnh báo khi giá sắp/đã hết hạn | ___ | ___ | ___ | ___ | ___________ |
| | **Tổng Pricing** | | **___** | **___** | **___** | **___** | **___________** |

### B4. Quotation

| ID | Tính năng | Mô tả | Thiết kế (ngày) | Dev (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|---|
| QT-01 | Tạo báo giá | Chọn tuyến → tra giá → thêm local charges → tạo QT | ___ | ___ | ___ | ___ | ___________ |
| QT-02 | Tra giá tự động | Hệ thống tự tìm giá trong rate_cards khi chọn tuyến | ___ | ___ | ___ | ___ | ___________ |
| QT-03 | Gửi Pricing Request | Tạo yêu cầu giá nếu chưa có → liên kết Pricing | ___ | ___ | ___ | ___ | ___________ |
| QT-04 | Thêm phí Local Services | Thêm các dòng phí local vào báo giá | ___ | ___ | ___ | ___ | ___________ |
| QT-05 | Xuất file báo giá | Xuất PDF / Excel để gửi email cho khách | ___ | ___ | ___ | ___ | ___________ |
| QT-06 | Sao chép báo giá | Duplicate báo giá cũ để tạo mới nhanh | ___ | ___ | ___ | ___ | ___________ |
| QT-07 | Lịch sử báo giá | Danh sách, lọc theo KH/tuyến/status | ___ | ___ | ___ | ___ | ___________ |
| QT-08 | Chuyển trạng thái | Draft → Sent → Accepted / Rejected / Negotiating | ___ | ___ | ___ | ___ | ___________ |
| | **Tổng Quotation** | | **___** | **___** | **___** | **___** | **___________** |

### B5. Lead Management & Round Robin

| ID | Tính năng | Mô tả | Thiết kế (ngày) | Dev (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|---|
| LD-01 | Nhận lead từ Public Website | API nhận yêu cầu báo giá, validate, lưu DB | ___ | ___ | ___ | ___ | ___________ |
| LD-02 | Phân bổ Round Robin | Tự động gán lead cho Sales theo vòng tròn | ___ | ___ | ___ | ___ | ___________ |
| LD-03 | Quản lý Sales Pool | Thêm/bớt Sales, cấu hình chi nhánh, weight, bật/tắt | ___ | ___ | ___ | ___ | ___________ |
| LD-04 | Lead Inbox cho Sales | Danh sách lead được gán, lọc, quick actions | ___ | ___ | ___ | ___ | ___________ |
| LD-05 | Chuyển trạng thái lead | new → assigned → contacted → quoted → won/lost | ___ | ___ | ___ | ___ | ___________ |
| LD-06 | Timeout & Reassignment | Nhắc nhở 24h, tự động chuyển tiếp 48h | ___ | ___ | ___ | ___ | ___________ |
| LD-07 | Liên kết Lead → Quotation | Chuyển lead thành Quotation khi Sales báo giá | ___ | ___ | ___ | ___ | ___________ |
| LD-08 | Lịch sử phân bổ (Audit) | Log ai được gán, lúc nào, lần thứ mấy | ___ | ___ | ___ | ___ | ___________ |
| | **Tổng Lead & Round Robin** | | **___** | **___** | **___** | **___** | **___________** |

---

## 4. HẠ TẦNG & VẬN HÀNH

| ID | Hạng mục | Mô tả | Thời gian | Giá (VNĐ) |
|---|---|---|---|---|
| IF-01 | Setup dự án & DevOps | Cấu hình repo, CI/CD, Docker, staging/production | ___ ngày | ___________ |
| IF-02 | Server & Hosting (năm 1) | VPS / Cloud server chạy hệ thống | 12 tháng | ___________ |
| IF-03 | Domain & SSL | Tên miền + chứng chỉ SSL | 12 tháng | ___________ |
| IF-04 | File Storage (S3/MinIO) | Lưu trữ ảnh upload, CV ứng tuyển | 12 tháng | ___________ |
| IF-05 | Email Service | Gửi email tự động (Mailgun/SES/SMTP) | 12 tháng | ___________ |
| IF-06 | Bảo trì & Hỗ trợ (năm 1) | Fix bug, hỗ trợ kỹ thuật sau go-live | 12 tháng | ___________ |
| IF-07 | Training & Tài liệu HDSD | Đào tạo nhân viên + tài liệu hướng dẫn sử dụng | ___ ngày | ___________ |
| | **Tổng Hạ tầng** | | | **___________** |

---

## 5. TỔNG KẾT BÁO GIÁ

### 5.1. Tổng hợp theo nhóm

| STT | Nhóm | Thiết kế (ngày) | Dev (ngày) | Test (ngày) | Tổng (ngày) | Giá (VNĐ) |
|---|---|---|---|---|---|---|
| A1 | **Thiết kế UI/UX Website** (9 hạng mục) | ___ | — | — | ___ | ___________ |
| A2 | **Phát triển Public Website** (10 tính năng) | ___ | ___ | ___ | ___ | ___________ |
| B0 | **Phân tích & Thiết kế tổng thể** (4 hạng mục) | ___ | — | — | ___ | ___________ |
| B1 | **Auth & User Management** (7 tính năng) | ___ | ___ | ___ | ___ | ___________ |
| B2 | **Master Data** (11 tính năng) | ___ | ___ | ___ | ___ | ___________ |
| B3 | **Pricing** (6 tính năng) | ___ | ___ | ___ | ___ | ___________ |
| B4 | **Quotation** (8 tính năng) | ___ | ___ | ___ | ___ | ___________ |
| B5 | **Lead & Round Robin** (8 tính năng) | ___ | ___ | ___ | ___ | ___________ |
| C | **Hạ tầng & Vận hành** (7 hạng mục) | — | — | — | — | ___________ |
| | | | | | | |
| | **TỔNG GIAI ĐOẠN 1** | **___** | **___** | **___** | **___** | **___________** |

### 5.2. Ghi chú

- **Phạm vi Giai đoạn 1:** Public Website + Auth + Master Data + Pricing + Quotation + Lead/Round Robin.
- **Chưa bao gồm:** Shipment, Trucking, Documentation, Accounting, Reports (sẽ báo giá riêng trong Giai đoạn 2).
- **Thiết kế (ngày)** = UI/UX design (Figma/wireframe) + phân tích nghiệp vụ cho tính năng đó.
- **Dev (ngày)** = Frontend + Backend development.
- **Test (ngày)** = Kiểm thử chức năng + integration test.
- **Giá (VNĐ)** = Giá trọn gói hoặc tính theo đơn giá ngày công × số ngày.
- Tổng tính năng GĐ1: **~50 tính năng** (10 public + 40 private) + 9 hạng mục thiết kế + 7 hạng mục hạ tầng.

### 5.3. Đơn giá tham khảo (để trống — điền theo thỏa thuận)

| Vai trò | Đơn giá / ngày (VNĐ) |
|---|---|
| Business Analyst | ___________ |
| UI/UX Designer | ___________ |
| Frontend Developer | ___________ |
| Backend Developer | ___________ |
| Fullstack Developer | ___________ |
| QA / Tester | ___________ |
| DevOps | ___________ |
| Project Manager | ___________ |

---

> **Hướng dẫn sử dụng bảng này:**  
> 1. Điền cột **Số ngày** (Thiết kế, Dev, Test) cho từng tính năng.  
> 2. Tính **Tổng ngày** = Thiết kế + Dev + Test.  
> 3. Điền **Đơn giá / ngày** ở mục 5.3.  
> 4. Tính **Giá (VNĐ)** = Tổng ngày × Đơn giá tương ứng (hoặc điền giá trọn gói).  
> 5. Cộng tổng ở mục 5.1 để ra tổng Giai đoạn 1.  
> 6. Giai đoạn 2 (Shipment → Reports) sẽ được báo giá riêng sau khi hoàn thành GĐ1.

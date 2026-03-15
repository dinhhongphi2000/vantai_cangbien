# MÔ TẢ TÍNH NĂNG — PHẦN PUBLIC WEBSITE

> **Phiên bản:** 1.0  
> **Ngày tạo:** 15/03/2026  
> **Phạm vi:** Phần công khai (public) của website — dành cho khách truy cập & khách hàng tiềm năng  
> **Ngôn ngữ hỗ trợ:** 🇻🇳 Tiếng Việt · 🇬🇧 Tiếng Anh · 🇨🇳 Tiếng Trung

---

## MỤC LỤC

1. [Tổng quan](#1-tổng-quan)
2. [Đa ngôn ngữ (i18n)](#2-đa-ngôn-ngữ-i18n)
3. [Trang chủ (Home)](#3-trang-chủ-home)
4. [Giới thiệu doanh nghiệp (About)](#4-giới-thiệu-doanh-nghiệp-about)
5. [Dịch vụ (Services)](#5-dịch-vụ-services)
6. [Dự án tiêu biểu (Projects)](#6-dự-án-tiêu-biểu-projects)
7. [Tuyển dụng (Jobs)](#7-tuyển-dụng-jobs)
8. [Liên hệ & Yêu cầu báo giá (Contact & Get Quote)](#8-liên-hệ--yêu-cầu-báo-giá)
9. [Round Robin — Phân bổ lead tự động](#9-round-robin--phân-bổ-lead-tự-động)
10. [Yêu cầu chung (SEO, bảo mật, hiệu năng)](#10-yêu-cầu-chung)

---

## 1. TỔNG QUAN

### 1.1. Mục tiêu

- Trình bày hình ảnh chuyên nghiệp về công ty và dịch vụ logistics.
- Thu hút khách hàng tiềm năng, cho phép gửi **yêu cầu báo giá** trực tuyến.
- Tự động **phân bổ lead** cho nhân viên Sales theo cơ chế Round Robin.
- Hỗ trợ **3 ngôn ngữ**: Tiếng Việt, Tiếng Anh, Tiếng Trung.

### 1.2. Đối tượng sử dụng

| Đối tượng | Mô tả |
|---|---|
| Khách truy cập | Xem thông tin công ty, dịch vụ, dự án |
| Khách hàng tiềm năng | Gửi yêu cầu báo giá qua form |
| Ứng viên tuyển dụng | Xem vị trí tuyển dụng, nộp hồ sơ |

### 1.3. Các trang chính

| Trang | URL gợi ý | Mô tả ngắn |
|---|---|---|
| Trang chủ | `/` | Hero, dịch vụ nổi bật, dự án, đối tác |
| Giới thiệu | `/about` | Lịch sử, văn hóa, gallery |
| Dịch vụ | `/services` | Danh sách & chi tiết dịch vụ |
| Dự án | `/projects` | Dự án tiêu biểu |
| Tuyển dụng | `/jobs` | Danh sách vị trí tuyển dụng |
| Liên hệ & Báo giá | `/contact` | Form liên hệ, form báo giá, bản đồ |

---

## 2. ĐA NGÔN NGỮ (i18n)

### 2.1. Ngôn ngữ hỗ trợ

| Ngôn ngữ | Mã | Mặc định |
|---|---|---|
| Tiếng Việt | `vi` | ✅ Mặc định |
| Tiếng Anh | `en` | |
| Tiếng Trung (Giản thể) | `zh` | |

### 2.2. Cách hoạt động

| Tính năng | Mô tả |
|---|---|
| **Nút chuyển ngôn ngữ** | Hiển thị trên header (cờ quốc gia hoặc mã ngôn ngữ VI / EN / ZH), luôn có mặt trên mọi trang |
| **URL theo ngôn ngữ** | Sử dụng prefix: `/vi/about`, `/en/about`, `/zh/about`. URL mặc định `/about` → redirect sang `/vi/about` |
| **Tự động phát hiện** | Lần đầu truy cập: phát hiện ngôn ngữ trình duyệt (`Accept-Language`), gợi ý chuyển ngôn ngữ phù hợp |
| **Ghi nhớ lựa chọn** | Lưu ngôn ngữ đã chọn vào cookie/localStorage, lần sau tự động áp dụng |
| **Nội dung tĩnh** | Tất cả label, menu, tiêu đề, mô tả, nút bấm đều có bản dịch 3 ngôn ngữ |
| **Nội dung động** | Bài viết dịch vụ, dự án, tuyển dụng: mỗi bản ghi có 3 phiên bản ngôn ngữ (title_vi, title_en, title_zh, ...) |
| **SEO đa ngôn ngữ** | Mỗi trang có thẻ `<link rel="alternate" hreflang="...">` trỏ sang các bản ngôn ngữ khác. Sitemap chứa tất cả URL theo 3 ngôn ngữ |
| **Form** | Label form, placeholder, thông báo lỗi, trang cảm ơn — đều hiển thị theo ngôn ngữ đang chọn |

### 2.3. Phạm vi dịch thuật

| Nội dung | Dịch 3 ngôn ngữ |
|---|---|
| Menu, header, footer | ✅ |
| Tiêu đề & mô tả từng trang | ✅ |
| Nội dung dịch vụ (Services) | ✅ |
| Nội dung dự án (Projects) | ✅ |
| Mô tả tuyển dụng (Jobs) | ✅ |
| Form label, placeholder, validation | ✅ |
| Email tự động (xác nhận, thông báo) | ✅ |
| SEO meta (title, description, OG tags) | ✅ |

---

## 3. TRANG CHỦ (Home)

### 3.1. Hero Banner

- Hình ảnh / video nền lớn, chuyển đổi tự động (slider) theo từng dự án tiêu biểu.
- Tiêu đề ngắn gọn + slogan công ty (đa ngôn ngữ).
- Nút CTA chính: **"Yêu cầu báo giá"** → dẫn tới form báo giá.

### 3.2. Dịch vụ nổi bật

- 4–6 ô (cards) giới thiệu nhanh các dịch vụ chính:
  - Vận tải biển (Sea Freight / 海运)
  - Vận tải hàng không (Air Freight / 空运)
  - Kho bãi (Warehousing / 仓储)
  - Thủ tục hải quan (Customs Clearance / 报关)
  - Project Logistics (Hàng siêu trường siêu trọng / 大件物流)
- Mỗi ô: icon, tên dịch vụ, mô tả 1–2 dòng, link "Xem chi tiết".

### 3.3. Dự án tiêu biểu (Featured Projects)

- Hiển thị 3–4 dự án nổi bật dạng thẻ (card) có ảnh lớn.
- Mỗi thẻ: ảnh, tên dự án, tóm tắt ngắn, nút "Xem chi tiết".
- Ví dụ: Vận chuyển thiết bị điện gió, hàng container xuất Mỹ, hàng siêu trường siêu trọng.

### 3.4. Đối tác & Chứng nhận

- Dãy logo đối tác (hãng tàu, đại lý, khách hàng lớn) chạy tự động (carousel).
- Chứng nhận / giải thưởng (nếu có).

### 3.5. CTA Liên hệ

- Banner cuối trang: "Liên hệ với chúng tôi" / "Get a Free Quote" / "联系我们".
- Nút dẫn tới trang `/contact`.

---

## 4. GIỚI THIỆU DOANH NGHIỆP (About)

### 4.1. Lịch sử hình thành (Milestones)

- Timeline dọc hoặc ngang, hiển thị các mốc quan trọng:
  - Năm thành lập, mở chi nhánh, đạt chứng nhận, dự án lớn, số lượng nhân viên, ...
- Mỗi mốc: năm, tiêu đề, mô tả ngắn, ảnh minh họa (tùy chọn).

### 4.2. Sứ mệnh — Tầm nhìn — Giá trị cốt lõi

- 3 khối nội dung, mỗi khối có icon + tiêu đề + đoạn mô tả.
- Nội dung đa ngôn ngữ.

### 4.3. Thư viện ảnh (Gallery)

- Grid ảnh (lightbox khi click phóng to).
- Phân loại: Văn phòng, Dự án, Sự kiện, Đội ngũ.
- Có thể lọc theo nhóm.

### 4.4. Ban lãnh đạo (tùy chọn)

- Ảnh, tên, chức vụ, mô tả ngắn cho mỗi thành viên ban lãnh đạo.

---

## 5. DỊCH VỤ (Services)

### 5.1. Trang danh sách dịch vụ

- Hiển thị tất cả dịch vụ dạng card hoặc list.
- Mỗi dịch vụ: icon, tên, mô tả tóm tắt, nút "Chi tiết".

### 5.2. Trang chi tiết dịch vụ

Mỗi dịch vụ có trang riêng, bao gồm:

| Phần | Nội dung |
|---|---|
| Tiêu đề + ảnh banner | Tên dịch vụ + hình ảnh minh họa |
| Mô tả chi tiết | Giải thích dịch vụ, quy trình, phạm vi |
| Lợi thế cạnh tranh | 3–5 điểm mạnh (icon + text) |
| FAQ | 3–5 câu hỏi thường gặp (accordion) |
| CTA | Nút "Yêu cầu báo giá" / "Liên hệ tư vấn" |

### 5.3. Danh sách dịch vụ dự kiến

| Dịch vụ | Tiếng Anh | Tiếng Trung |
|---|---|---|
| Vận tải biển (FCL / LCL) | Sea Freight | 海运 (整箱/拼箱) |
| Vận tải hàng không | Air Freight | 空运 |
| Kho bãi & Phân phối | Warehousing & Distribution | 仓储与配送 |
| Thủ tục hải quan | Customs Clearance | 报关服务 |
| Vận tải nội địa (Trucking) | Inland Trucking | 内陆运输 |
| Project Logistics | Project Logistics | 大件物流 |
| Dịch vụ tư vấn Incoterms | Incoterms Consulting | 贸易术语咨询 |

---

## 6. DỰ ÁN TIÊU BIỂU (Projects)

### 6.1. Trang danh sách dự án

- Grid ảnh lớn, có bộ lọc theo loại dự án (điện gió, container, hàng đặc biệt, ...).
- Mỗi thẻ: ảnh, tên dự án, loại hàng, tuyến, năm thực hiện.

### 6.2. Trang chi tiết dự án

| Phần | Nội dung |
|---|---|
| Ảnh / Album | Nhiều ảnh (gallery lightbox) |
| Thông tin chung | Khách hàng (tùy chọn), loại hàng, tuyến (POL → POD), năm |
| Mô tả | Thách thức, giải pháp, kết quả |
| Thông số | Khối lượng, kích thước, số container, phương tiện sử dụng |
| Dịch vụ liên quan | Link sang trang dịch vụ tương ứng |

---

## 7. TUYỂN DỤNG (Jobs)

### 7.1. Trang danh sách

- Danh sách vị trí đang tuyển.
- Bộ lọc: Chi nhánh (HCM / Hải Phòng), Phòng ban, Loại hợp đồng.
- Mỗi vị trí: tên, chi nhánh, phòng ban, ngày đăng, nút "Xem chi tiết".

### 7.2. Trang chi tiết vị trí

| Phần | Nội dung |
|---|---|
| Tên vị trí | Ví dụ: Nhân viên Sales — Chi nhánh HCM |
| Mô tả công việc | Nhiệm vụ chính, phạm vi công việc |
| Yêu cầu | Kinh nghiệm, trình độ, kỹ năng |
| Quyền lợi | Lương, phúc lợi, môi trường làm việc |
| Thông tin liên hệ | Email HR, SĐT |
| Form ứng tuyển | Họ tên, email, SĐT, upload CV (PDF/DOC), lời nhắn |

### 7.3. Lưu ý đa ngôn ngữ cho tuyển dụng

- Mô tả vị trí viết bằng tiếng Việt là chính.
- Tiếng Anh / Trung: có thể để tóm tắt hoặc không dịch nếu vị trí chỉ tuyển nội địa.
- Label form ứng tuyển vẫn dịch đầy đủ 3 ngôn ngữ.

---

## 8. LIÊN HỆ & YÊU CẦU BÁO GIÁ

### 8.1. Thông tin liên hệ

- Địa chỉ các chi nhánh (HCM, Hải Phòng) + bản đồ nhúng (Google Maps embed).
- Số điện thoại, email, giờ làm việc.

### 8.2. Form yêu cầu báo giá

Khách hàng điền form để gửi yêu cầu báo giá. Hệ thống tự động phân bổ cho Sales theo Round Robin (mục 9).

#### Các trường form

| Trường | Bắt buộc | Loại | Ghi chú |
|---|---|---|---|
| Tên công ty | ✅ | Text | |
| Người liên hệ | ✅ | Text | |
| Email | ✅ | Email | Validate định dạng |
| Số điện thoại | ✅ | Tel | |
| Cảng xếp (POL) | ✅ | Dropdown | Danh sách cảng phổ biến |
| Cảng dỡ (POD) | ✅ | Dropdown | |
| Loại dịch vụ | ✅ | Select | FCL / LCL / Air / Project |
| Loại container | | Select | 20DC, 40HC, ... (hiện khi chọn FCL) |
| Số lượng | | Number | Số container hoặc CBM / KGS |
| Mô tả hàng hóa | | Textarea | |
| Ngày mong muốn (ETD) | | Date | |
| Ghi chú thêm | | Textarea | |
| Đồng ý liên hệ | ✅ | Checkbox | Chính sách bảo mật |
| CAPTCHA | ✅ | Invisible | Chống spam, bot |

> Label, placeholder, thông báo lỗi đều hiển thị theo ngôn ngữ đang chọn.

#### Hành vi sau khi submit

| Bước | Mô tả |
|---|---|
| Validate | Kiểm tra dữ liệu (client + server), hiển thị lỗi inline nếu sai |
| Lưu lead | Ghi vào database, tạo mã lead (LEAD-2026-00045) |
| Round Robin | Phân bổ tự động cho Sales (xem mục 9) |
| Trang cảm ơn | Hiển thị "Cảm ơn, chúng tôi sẽ liên hệ trong 24h" + mã lead |
| Email xác nhận | Gửi email tự động cho khách (có mã lead, thông tin đã gửi) — theo ngôn ngữ khách đang chọn |
| Thông báo Sales | Gửi email + thông báo nội bộ cho Sales được phân bổ |

---

## 9. ROUND ROBIN — PHÂN BỔ LEAD TỰ ĐỘNG

### 9.1. Nguyên tắc hoạt động

| Nguyên tắc | Mô tả |
|---|---|
| **Phân bổ vòng tròn** | Mỗi lead mới được gán cho Sales tiếp theo trong danh sách (luân phiên) |
| **Chỉ Sales đang hoạt động** | Chỉ những Sales có trạng thái `active` và `accept_leads = true` mới nhận lead |
| **Theo chi nhánh (tùy chọn)** | Nếu lead có chi nhánh ưu tiên (HCM / HP), phân bổ trong pool chi nhánh đó; nếu không → pool chung |
| **Trọng số (weight)** | Có thể cấu hình trọng số cho từng Sales (ví dụ: Sales senior nhận nhiều hơn) |
| **Con trỏ (pointer)** | Hệ thống lưu Sales cuối cùng được gán, lần sau gán cho người tiếp theo |

### 9.2. Quy trình phân bổ

```
Lead mới từ form
       │
       ▼
Xác định pool Sales (theo chi nhánh hoặc global)
       │
       ▼
Lấy danh sách Sales active + accept_leads = true
       │
       ▼
Tìm con trỏ hiện tại → Chọn Sales tiếp theo (vòng tròn)
       │
       ▼
Gán lead cho Sales đó
       │
       ├─ Cập nhật con trỏ
       ├─ Gửi email + thông báo nội bộ cho Sales
       └─ Ghi log phân bổ (audit)
```

### 9.3. Quy tắc timeout & chuyển tiếp

| Tình huống | Xử lý |
|---|---|
| Sales không phản hồi trong 24h | Hệ thống gửi nhắc nhở (email + notification) |
| Sales không phản hồi trong 48h | Tự động chuyển lead cho Sales tiếp theo, ghi log chuyển tiếp |
| Không có Sales nào trong pool | Đánh dấu lead `unassigned`, thông báo cho Manager |
| Chuyển thủ công | Manager có thể gán lại lead cho Sales khác bất kỳ lúc nào |

### 9.4. Quản lý Sales Pool (admin nội bộ)

| Tính năng | Mô tả |
|---|---|
| Thêm / bớt Sales vào pool | Admin chọn user có role Sales, bật/tắt nhận lead |
| Cấu hình chi nhánh | Gán Sales vào pool HCM, HP, hoặc global |
| Cấu hình trọng số | Đặt weight cho từng Sales (1 = bình thường, 2 = nhận gấp đôi) |
| Bật / tắt tạm thời | Sales nghỉ phép → tắt `accept_leads`, không nhận lead mới |
| Cấu hình timeout | Admin đặt thời gian nhắc nhở (24h) và chuyển tiếp (48h) |

### 9.5. Dữ liệu lưu trữ

| Bảng | Mô tả |
|---|---|
| `leads` | Thông tin yêu cầu báo giá từ khách (tên, email, tuyến, hàng hóa, status, assigned_to, ...) |
| `sales_pool` | Danh sách Sales tham gia nhận lead (user_id, chi nhánh, weight, active, accept_leads) |
| `rr_pointers` | Con trỏ Round Robin — lưu Sales cuối cùng được gán theo từng pool |
| `lead_assignments` | Lịch sử phân bổ (lead_id, sales_id, thời gian, lần thứ mấy, ghi chú) |

### 9.6. Trạng thái Lead

| Status | Mô tả |
|---|---|
| `new` | Vừa nhận từ form, chưa phân bổ |
| `assigned` | Đã gán cho Sales |
| `contacted` | Sales đã liên hệ khách |
| `quoted` | Đã gửi báo giá (liên kết với Quotation trong hệ thống nội bộ) |
| `won` | Khách đồng ý, chuyển sang tạo Shipment |
| `lost` | Khách từ chối / không phản hồi |

---

## 10. YÊU CẦU CHUNG

### 10.1. SEO

| Yêu cầu | Chi tiết |
|---|---|
| Server-Side Rendering | Các trang public cần SSR hoặc Static Generation để công cụ tìm kiếm index được |
| Meta tags đa ngôn ngữ | Mỗi trang có title, description, OG tags bằng ngôn ngữ tương ứng |
| Hreflang | Thẻ alternate hreflang trên mọi trang, trỏ sang các bản ngôn ngữ khác |
| Sitemap | Chứa tất cả URL của cả 3 ngôn ngữ |
| Structured Data | schema.org: Organization, Service, JobPosting, BreadcrumbList |
| URL thân thiện | `/vi/dich-vu/van-tai-bien`, `/en/services/sea-freight`, `/zh/services/海运` |

### 10.2. Bảo mật

| Yêu cầu | Chi tiết |
|---|---|
| CAPTCHA | Form báo giá + form ứng tuyển có CAPTCHA chống spam |
| Rate Limiting | Giới hạn số lần submit form theo IP |
| Input Validation | Validate server-side, chống XSS, SQL Injection |
| HTTPS | Bắt buộc toàn bộ website |
| Chính sách bảo mật | Trang Privacy Policy (đa ngôn ngữ) |

### 10.3. Hiệu năng & Responsive

| Yêu cầu | Chi tiết |
|---|---|
| Responsive | Hiển thị tốt trên Desktop, Tablet, Mobile |
| Tốc độ tải | Tối ưu ảnh (WebP/AVIF), CDN cho static assets, lazy loading |
| Lighthouse Score | Mục tiêu ≥ 90 cho Performance, Accessibility, SEO |

### 10.4. Email tự động

| Email | Người nhận | Nội dung | Ngôn ngữ |
|---|---|---|---|
| Xác nhận yêu cầu báo giá | Khách hàng | Cảm ơn + mã lead + thông tin đã gửi | Theo ngôn ngữ KH chọn trên web |
| Thông báo lead mới | Sales | Thông tin lead + link vào hệ thống nội bộ | Tiếng Việt |
| Nhắc nhở chưa phản hồi | Sales | Nhắc xử lý lead sau 24h | Tiếng Việt |
| Thông báo chuyển tiếp | Sales cũ + Sales mới | Lead được chuyển tiếp do quá hạn | Tiếng Việt |

---

> **Ghi chú cuối:**  
> Tài liệu này mô tả **tính năng** phần public của website.  
> Phần **private** (hệ thống nội bộ: Quotation, Pricing, Shipment, ...) được mô tả trong các tài liệu riêng:  
> - `QUY_TRINH_BAO_GIA.md` — Quy trình báo giá  
> - `THIET_KE_HE_THONG_FORWARDING.md` — Thiết kế hệ thống tổng thể  
> - `MO_TA_NGHIEP_VU_FORWARDING.md` — Mô tả nghiệp vụ  
> - `MO_TA_CHUNG_TU_FORWARDING.md` — Mô tả chứng từ

# QUY TRÌNH BÁO GIÁ — PHẦN MỀM QUẢN LÝ FORWARDING

> **Phiên bản:** 1.0  
> **Ngày tạo:** 13/03/2026  
> **Phạm vi:** Quy trình từ khi nhận yêu cầu khách hàng đến khi báo giá được chấp nhận  
> **Loại hình:** Phần mềm quản lý nội bộ cho công ty Freight Forwarder (FWD)  
> **Tham chiếu:** Bản mô tả nghiệp vụ Forwarding, Bản mô tả chứng từ, Bản thiết kế hệ thống

---

## MỤC LỤC

1. [Tổng quan quy trình](#1-tổng-quan-quy-trình)
2. [Các bên liên quan](#2-các-bên-liên-quan)
3. [Quy trình báo giá chi tiết](#3-quy-trình-báo-giá-chi-tiết)
4. [Dữ liệu danh mục cần thiết (Master Data)](#4-dữ-liệu-danh-mục-cần-thiết-master-data)
5. [Module Pricing — Quản lý giá cước](#5-module-pricing--quản-lý-giá-cước)
6. [Module Quotation — Báo giá](#6-module-quotation--báo-giá)
7. [Điều kiện nghiệp vụ](#7-điều-kiện-nghiệp-vụ)
8. [Phân quyền](#8-phân-quyền)
9. [Database — Các bảng liên quan](#9-database--các-bảng-liên-quan)
10. [Sơ đồ quan hệ dữ liệu (ERD rút gọn)](#10-sơ-đồ-quan-hệ-dữ-liệu-erd-rút-gọn)
11. [Phụ lục: Thuật ngữ](#11-phụ-lục-thuật-ngữ)

---

## 1. TỔNG QUAN QUY TRÌNH

### 1.1. Phạm vi tài liệu

Tài liệu này mô tả **quy trình báo giá** trong phần mềm quản lý Forwarding, bao gồm toàn bộ các bước từ khi **nhận yêu cầu của khách hàng** đến khi **báo giá được khách chấp nhận**.

**Quy trình kết thúc tại:** Khách hàng đồng ý báo giá → Quotation status = `Accepted`.

> Các bước sau (tạo Shipment, Booking, Trucking, Documentation, Accounting) **KHÔNG nằm trong phạm vi** tài liệu này.

### 1.2. Nguyên tắc cốt lõi

| Nguyên tắc | Giải thích |
|---|---|
| **Phần mềm chỉ dùng nội bộ** | Khách hàng KHÔNG có tài khoản, KHÔNG truy cập hệ thống |
| **Báo giá = xuất file + gửi email** | Sales tải file báo giá (PDF/Excel), gửi qua email cho khách |
| **Giá cước do Pricing quản lý** | Pricing quản lý bảng giá cước (Rate Card) theo tuyến, hãng tàu, container |
| **Local charges do Sales thêm** | Sales tự thêm các phí dịch vụ nội địa (THC, trucking, customs, ...) vào báo giá |
| **1 Quotation = 1 lô hàng** | Mỗi báo giá tương ứng 1 lô hàng tiềm năng |

### 1.3. Sơ đồ tổng quan

```
┌──────────────────────────────────────────────────────────────────┐
│                  QUY TRÌNH BÁO GIÁ TỔNG QUAN                    │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  📋 MASTER DATA (chuẩn bị trước)                                │
│  ├─ Khách hàng, Cảng, Hãng tàu, Loại container                 │
│  └─ Danh mục phí Local Services                                 │
│           │                                                      │
│           ▼                                                      │
│  💲 PRICING (duy trì bảng giá)                                  │
│  ├─ Cập nhật giá cước (Rate Card) theo tuyến                   │
│  └─ Xử lý Pricing Request từ Sales                             │
│           │                                                      │
│           ▼                                                      │
│  💰 QUOTATION (Sales tạo báo giá)                               │
│  ├─ Chọn tuyến → Hệ thống tra giá → Thêm Local charges        │
│  ├─ Tạo Quotation hoàn chỉnh → Xuất file PDF/Excel             │
│  └─ Gửi email cho khách → Theo dõi phản hồi                    │
│           │                                                      │
│           ▼                                                      │
│  ✅ KHÁCH ĐỒNG Ý → KẾT THÚC QUY TRÌNH                         │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 2. CÁC BÊN LIÊN QUAN

### 2.1. Người dùng hệ thống (trong phạm vi báo giá)

| Vai trò | Mô tả | Công việc liên quan |
|---|---|---|
| **Sales** | Nhân viên kinh doanh | Nhận yêu cầu KH, chọn tuyến, tra giá, thêm local charges, tạo Quotation, xuất file, gửi email |
| **Pricing** | Nhân viên định giá | Quản lý bảng giá cước, xử lý Pricing Request, cập nhật giá |
| **Admin** | Quản trị viên | Quản lý danh mục (Master Data), toàn quyền |
| **Manager** | Quản lý | Xem tất cả báo giá, báo cáo tổng hợp |

### 2.2. Bên ngoài (KHÔNG dùng hệ thống)

| Vai trò | Mô tả | Tương tác |
|---|---|---|
| **Khách hàng** (Shipper / Consignee) | Gửi yêu cầu báo giá, nhận báo giá | Qua email / điện thoại |
| **Hãng tàu** (Carrier) | Cung cấp giá cước cho FWD | Pricing liên hệ để lấy giá |

---

## 3. QUY TRÌNH BÁO GIÁ CHI TIẾT

### 3.1. Sơ đồ quy trình

```
┌──────────────────────────────────────────────────────────────────┐
│              QUY TRÌNH BÁO GIÁ (QUOTATION FLOW)                 │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ① SALES NHẬN YÊU CẦU TỪ KHÁCH                                │
│  │  └─ Khách gửi email / gọi điện yêu cầu báo giá             │
│  │  └─ Thông tin cần: hàng hóa, tuyến (từ đâu → đến đâu),     │
│  │     loại container, khối lượng, Incoterms                    │
│  ▼                                                              │
│  ② SALES LÊN HỆ THỐNG CHỌN TUYẾN                              │
│  │  └─ Mở màn hình "Tạo Báo giá"                               │
│  │  └─ Chọn Khách hàng (hoặc tạo mới)                          │
│  │  └─ Chọn POL (cảng xếp) → POD (cảng dỡ)                   │
│  │  └─ Chọn loại dịch vụ: FCL / LCL / Air                     │
│  │  └─ Chọn loại container: 20DC, 40HC, ...                    │
│  │  └─ Nhập số lượng container, Incoterms                       │
│  ▼                                                              │
│  ③ HỆ THỐNG TRA GIÁ TỰ ĐỘNG                                   │
│  │  └─ Hệ thống tìm trong bảng `rate_cards`:                   │
│  │     Lọc theo POL + POD + Loại container + status='active'   │
│  │     + valid_from ≤ hôm nay ≤ valid_to                       │
│  │                                                              │
│  │  ├─ ✅ CÓ GIÁ → Hiển thị danh sách giá cước               │
│  │  │     (hãng tàu, giá, transit time, free time, hiệu lực)  │
│  │  │     → Sales chọn 1 giá → Bước ⑤                         │
│  │  │                                                          │
│  │  └─ ❌ CHƯA CÓ GIÁ → Bước ④                               │
│  ▼                                                              │
│  ④ GỬI PRICING REQUEST (nếu chưa có giá)                       │
│  │  └─ Sales tạo Pricing Request trên hệ thống                │
│  │     (POL, POD, loại container, loại dịch vụ, commodity)     │
│  │  └─ Hệ thống thông báo cho bộ phận Pricing                 │
│  │  └─ Pricing nhận yêu cầu → Liên hệ hãng tàu / Agent       │
│  │  └─ Pricing cập nhật giá lên bảng `rate_cards`             │
│  │  └─ Hoàn tất Pricing Request → Hệ thống thông báo Sales    │
│  │  └─ Sales quay lại → Hệ thống tra giá → Có giá → Bước ⑤  │
│  ▼                                                              │
│  ⑤ SALES THÊM PHÍ LOCAL SERVICES                               │
│  │  └─ Chọn từ danh mục `charge_types` hoặc nhập tùy chỉnh   │
│  │  └─ Ví dụ các phí thường gặp:                               │
│  │     ├─ THC (Terminal Handling Charge)                        │
│  │     ├─ B/L Fee (phí vận đơn)                                │
│  │     ├─ Seal Fee (phí niêm chì)                              │
│  │     ├─ AMS / ENS Fee (nếu đi Mỹ / EU)                      │
│  │     ├─ D/O Fee (phí lệnh giao hàng)                        │
│  │     ├─ Phí khai hải quan (Customs fee)                      │
│  │     ├─ Phí trucking nội địa                                 │
│  │     └─ Các phụ phí khác                                     │
│  │  └─ Mỗi dòng phí: Tên phí, Đơn giá, ĐVT, SL, Tiền tệ    │
│  ▼                                                              │
│  ⑥ TẠO QUOTATION HOÀN CHỈNH                                   │
│  │  └─ Hệ thống tự tính:                                       │
│  │     Tổng cước = Giá cước × Số lượng container               │
│  │     Tổng local (USD) = Σ local charges (USD)                │
│  │     Tổng local (VND) = Σ local charges (VND)                │
│  │     GRAND TOTAL = Tổng cước + Tổng local                   │
│  │  └─ Nhập ghi chú, điều kiện thanh toán, ngày hết hạn       │
│  │  └─ Lưu nháp (status = 'draft')                             │
│  ▼                                                              │
│  ⑦ XUẤT FILE & GỬI KHÁCH                                       │
│  │  └─ Sales nhấn "Xuất PDF" hoặc "Xuất Excel"                │
│  │  └─ Tải file về máy                                          │
│  │  └─ Gửi file qua email cho khách                            │
│  │  └─ Cập nhật status = 'sent'                                │
│  ▼                                                              │
│  ⑧ KHÁCH PHẢN HỒI                                              │
│     ├─ ✅ ĐỒNG Ý                                               │
│     │     → Sales cập nhật status = 'accepted'                  │
│     │     → ★ KẾT THÚC QUY TRÌNH BÁO GIÁ ★                   │
│     │                                                          │
│     ├─ 🔄 THƯƠNG LƯỢNG                                         │
│     │     → Sales cập nhật status = 'negotiating'              │
│     │     → Điều chỉnh giá (tạo Quotation mới hoặc sửa)      │
│     │     → Quay lại Bước ⑦                                    │
│     │                                                          │
│     └─ ❌ TỪ CHỐI                                              │
│           → Sales cập nhật status = 'rejected'                 │
│           → Lưu lịch sử                                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 3.2. Bảng tóm tắt các bước

| Bước | Người thực hiện | Hành động | Đầu vào | Đầu ra |
|---|---|---|---|---|
| ① | Khách hàng → Sales | Nhận yêu cầu báo giá | Email / điện thoại | Thông tin yêu cầu |
| ② | Sales | Chọn tuyến trên hệ thống | POL, POD, container type, service type | Tuyến vận chuyển xác định |
| ③ | Hệ thống | Tra giá tự động | Tuyến + loại cont + ngày hiện tại | Danh sách giá cước hoặc "không có" |
| ④ | Sales → Pricing | Gửi Pricing Request (nếu cần) | POL, POD, container, dịch vụ | Rate Card mới trên hệ thống |
| ⑤ | Sales | Thêm phí Local Services | Danh mục phí, đơn giá, SL | Danh sách local charges |
| ⑥ | Sales | Tạo Quotation hoàn chỉnh | Cước + Local + KH + ghi chú | Quotation (status = draft) |
| ⑦ | Sales | Xuất file gửi khách | Quotation | File PDF/Excel + Email |
| ⑧ | Khách hàng → Sales | Phản hồi | Quyết định KH | Status: Accepted / Rejected / Negotiating |

### 3.3. Trạng thái Quotation (Lifecycle)

```
                    ┌──────────────┐
                    │    Draft     │  ← Vừa tạo / lưu nháp
                    └──────┬───────┘
                           │ Xuất file gửi khách
                           ▼
                    ┌──────────────┐
                    │    Sent      │  ← Đã gửi cho khách
                    └──────┬───────┘
                           │ Khách phản hồi
               ┌───────────┼───────────┐
               ▼           ▼           ▼
        ┌──────────┐ ┌───────────┐ ┌──────────┐
        │ Accepted │ │Negotiating│ │ Rejected │
        │   ✅     │ │    🔄     │ │    ❌    │
        └──────────┘ └─────┬─────┘ └──────────┘
                           │ Điều chỉnh giá
                           │ (tạo QT mới hoặc sửa)
                           ▼
                    ┌──────────────┐
                    │  Sent (lại)  │
                    └──────────────┘

    ※ Ngoài ra: status = 'expired' (tự động khi quá validity_date)
```

---

## 4. DỮ LIỆU DANH MỤC CẦN THIẾT (Master Data)

Trước khi sử dụng quy trình báo giá, cần thiết lập các danh mục sau:

### 4.1. Danh sách danh mục

| STT | Danh mục | Mô tả | Ví dụ | Quyền quản lý |
|---|---|---|---|---|
| 1 | **Khách hàng** | Shipper / Consignee | ABC Corp, XYZ Inc | Admin, Sales |
| 2 | **Cảng (Port)** | Cảng biển, sân bay, ICD | VNSGN (Cát Lái), USLAX (LA) | Admin |
| 3 | **Quốc gia** | Danh mục quốc gia | Việt Nam, USA, Japan | Admin |
| 4 | **Hãng tàu (Carrier)** | Hãng tàu, hãng bay | MAERSK, MSC, COSCO | Admin, Pricing |
| 5 | **Loại container** | Container type | 20DC, 40DC, 40HC, 20RF | Admin |
| 6 | **Danh mục phí** (Charge Types) | Các loại phí Local Services | THC, B/L Fee, Seal Fee, D/O Fee | Admin, Pricing |
| 7 | **Tiền tệ** | Đồng tiền | USD, VND, EUR | Admin |
| 8 | **Tỷ giá** | Tỷ giá quy đổi hàng ngày | 1 USD = 25,400 VND | Admin, Accountant |

### 4.2. Màn hình Master Data quan trọng

#### Quản lý Khách hàng

```
┌─────────────────────────────────────────────────────────────┐
│  QUẢN LÝ KHÁCH HÀNG                          [+ Thêm mới] │
├─────────────────────────────────────────────────────────────┤
│  🔍 Tìm kiếm: [____________] Loại: [Tất cả ▼] [Tìm]      │
├─────┬──────────────┬──────────┬───────────┬────────┬───────┤
│ STT │ Tên công ty  │ Loại     │ Quốc gia  │ SĐT    │ ⚙️   │
├─────┼──────────────┼──────────┼───────────┼────────┼───────┤
│ 1   │ ABC Corp     │ Shipper  │ Việt Nam  │ 028... │ ✏️🗑️ │
│ 2   │ XYZ Inc      │ Consignee│ USA       │ +1...  │ ✏️🗑️ │
├─────┴──────────────┴──────────┴───────────┴────────┴───────┤
│  Trang: < 1 2 3 ... >                     Tổng: 150 KH    │
└─────────────────────────────────────────────────────────────┘
```

**Form thêm/sửa khách hàng — Các trường:**

| Trường | Bắt buộc | Ghi chú |
|---|---|---|
| Mã KH | Tự động | KH00001, KH00002, ... |
| Tên công ty | ✅ | |
| Tên viết tắt | | |
| Loại | ✅ | Shipper / Consignee / Cả hai |
| MST | | Mã số thuế |
| Địa chỉ | ✅ | |
| Quốc gia | ✅ | Dropdown từ `countries` |
| Thành phố | | |
| Người liên hệ | | |
| SĐT | ✅ | |
| Email | ✅ | |
| Trạng thái | ✅ | Active / Inactive |

#### Quản lý Danh mục phí (Charge Types)

```
┌─────────────────────────────────────────────────────────────────┐
│  DANH MỤC PHÍ LOCAL SERVICES                     [+ Thêm mới] │
├─────┬──────────┬──────────────────┬──────────┬────────┬────────┤
│ STT │ Mã phí   │ Tên phí          │ Nhóm     │ ĐV mặc │ Tiền   │
│     │          │                  │          │ định   │ mặc    │
│     │          │                  │          │        │ định   │
├─────┼──────────┼──────────────────┼──────────┼────────┼────────┤
│ 1   │ THC      │ Terminal Handling │ Origin   │ /cont  │ USD    │
│ 2   │ BL_FEE   │ B/L Fee          │ Freight  │ /bl    │ USD    │
│ 3   │ SEAL     │ Seal Fee         │ Origin   │ /cont  │ USD    │
│ 4   │ DO_FEE   │ D/O Fee          │ Dest     │ /bl    │ USD    │
│ 5   │ CUSTOMS  │ Khai hải quan    │ Origin   │ /tờ khai│ VND   │
│ 6   │ TRUCKING │ Trucking nội địa │ Origin   │ /cont  │ VND    │
└─────┴──────────┴──────────────────┴──────────┴────────┴────────┘
```

---

## 5. MODULE PRICING — QUẢN LÝ GIÁ CƯỚC

### 5.1. Tổng quan

Bộ phận **Pricing** quản lý **bảng giá cước** (Rate Card) — chỉ bao gồm **giá cước vận chuyển chính** (ocean freight / air freight). **KHÔNG bao gồm** phí Local Services (do Sales thêm riêng vào từng báo giá).

### 5.2. Tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| PR-01 | Quản lý bảng giá cước | CRUD giá cước theo tuyến / hãng tàu / container | Pricing, Admin |
| PR-02 | Tra giá cước | Tìm giá theo tuyến (POL→POD) + loại container | Sales, Pricing |
| PR-03 | Pricing Request | Sales gửi yêu cầu → Pricing xử lý | Sales (tạo), Pricing (xử lý) |
| PR-04 | Lịch sử giá | Xem lịch sử thay đổi giá theo tuyến | Pricing, Manager |
| PR-05 | Import giá hàng loạt | Upload Excel bảng giá | Pricing, Admin |
| PR-06 | Cảnh báo giá hết hạn | Tự động cảnh báo khi giá sắp/đã hết hạn | Pricing |

### 5.3. Màn hình: Bảng giá cước

#### Danh sách giá cước

```
┌─────────────────────────────────────────────────────────────────────┐
│  BẢNG GIÁ CƯỚC                            [+ Thêm giá] [📥 Import]│
├─────────────────────────────────────────────────────────────────────┤
│  Hãng tàu: [Tất cả ▼]  POL: [____] POD: [____]  Cont: [Tất cả ▼] │
│  Trạng thái: [◉ Còn hiệu lực  ○ Hết hạn  ○ Tất cả]    [Tìm]     │
├────┬────────┬────────┬────────┬───────┬───────┬────────┬───────────┤
│STT │Hãng tàu│POL     │POD     │Cont   │Giá($)│Hiệu lực│Hết hạn   │
├────┼────────┼────────┼────────┼───────┼───────┼────────┼───────────┤
│ 1  │MAERSK  │VNSGN   │USLAX   │40HC   │2,500  │01/03/26│31/03/26  │
│ 2  │MSC     │VNHPH   │DEHAM   │20DC   │1,200  │01/03/26│15/04/26  │
│ 3  │COSCO   │VNSGN   │CNSHA   │40HC   │800    │01/03/26│30/04/26  │
│⚠️4 │ONE     │VNSGN   │JPYOK   │40HC   │1,100  │01/02/26│28/02/26  │
├────┴────────┴────────┴────────┴───────┴───────┴────────┴───────────┤
│  ⚠️ = Giá đã hết hạn                      Tổng: 234 bảng giá     │
└─────────────────────────────────────────────────────────────────────┘
```

#### Form thêm/sửa giá cước

```
┌─────────────────────────────────────────────────────────────┐
│  THÊM / SỬA GIÁ CƯỚC                                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Hãng tàu:      [MAERSK ▼        ] *                       │
│  POL:           [VNSGN ▼         ] * (Cảng Cát Lái)        │
│  POD:           [USLAX ▼         ] * (Los Angeles)          │
│  Loại container:[40HC ▼          ] *                        │
│  Loại dịch vụ:  [FCL ▼           ] *                        │
│                                                              │
│  ── GIÁ CƯỚC ──                                             │
│  Giá:           [2,500           ] *                        │
│  Đồng tiền:     [USD ▼           ] *                        │
│  Đơn vị:        [Per Container ▼ ] *                        │
│                                                              │
│  ── THỜI HẠN ──                                             │
│  Ngày hiệu lực: [01/03/2026      ] *                       │
│  Ngày hết hạn:  [31/03/2026      ] *                       │
│                                                              │
│  ── THÔNG TIN BỔ SUNG ──                                   │
│  Transit time:  [25 ] ngày                                  │
│  Free time:     [14 ] ngày                                  │
│  T/S Port:      [SGSIN ▼         ] (Cảng trung chuyển)     │
│  Ghi chú:       [_____________________]                     │
│                                                              │
│                              [Hủy]  [Lưu]                  │
└─────────────────────────────────────────────────────────────┘
```

### 5.4. Màn hình: Pricing Request

#### Danh sách Pricing Request (dành cho bộ phận Pricing)

```
┌─────────────────────────────────────────────────────────────────┐
│  PRICING REQUEST                                                │
├─────────────────────────────────────────────────────────────────┤
│  Trạng thái: [◉ Chờ xử lý  ○ Đang xử lý  ○ Hoàn tất  ○ All] │
├────┬──────────┬────────┬────────┬──────────┬────────┬──────────┤
│STT │Mã yêu cầu│POL    │POD     │Loại cont │Sales   │Trạng thái│
├────┼──────────┼────────┼────────┼──────────┼────────┼──────────┤
│🔴1 │PRQ-00045 │VNSGN  │GBFXT   │40HC      │Lan NTT │Chờ XL    │
│🟡2 │PRQ-00044 │VNHPH  │AEJEA   │20DC      │Hùng TV │Đang XL   │
│🟢3 │PRQ-00043 │VNSGN  │USLAX   │40HC      │Lan NTT │Hoàn tất  │
├────┴──────────┴────────┴────────┴──────────┴────────┴──────────┤
│  🔴 Chờ xử lý: 12  │  🟡 Đang xử lý: 5  │  🟢 Hoàn tất: 89  │
└─────────────────────────────────────────────────────────────────┘
```

#### Quy trình xử lý Pricing Request

```
Sales tạo yêu cầu     Pricing nhận           Pricing cập nhật
(status: pending)  →   (status: processing)  →  giá lên rate_cards
                                                     │
                                                     ▼
                    Sales tiếp tục ←  (status: completed)
                    tạo Quotation      + thông báo Sales
```

### 5.5. Trạng thái Pricing Request

| Status | Tiếng Việt | Mô tả |
|---|---|---|
| `pending` | Chờ xử lý | Sales vừa tạo, chưa có ai nhận |
| `processing` | Đang xử lý | Pricing đã nhận và đang liên hệ hãng tàu |
| `completed` | Hoàn tất | Pricing đã cập nhật giá, thông báo Sales |
| `cancelled` | Đã hủy | Sales hủy yêu cầu |

---

## 6. MODULE QUOTATION — BÁO GIÁ

### 6.1. Tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| QT-01 | Tạo báo giá | Chọn tuyến → tra giá → thêm local charges → tạo QT | Sales |
| QT-02 | Tra giá tự động | Khi chọn tuyến, hệ thống tự tìm giá trong `rate_cards` | Sales |
| QT-03 | Gửi Pricing Request | Nếu chưa có giá → tạo yêu cầu cho Pricing | Sales |
| QT-04 | Thêm phí Local Services | Thêm các dòng phí local vào báo giá | Sales |
| QT-05 | Xuất file báo giá | Xuất PDF / Excel để gửi email cho khách | Sales |
| QT-06 | Sao chép báo giá | Duplicate báo giá cũ để tạo mới nhanh | Sales |
| QT-07 | Lịch sử báo giá | Xem danh sách tất cả báo giá, lọc theo KH/tuyến/status | Sales, Manager |
| QT-08 | Chuyển trạng thái | Draft → Sent → Accepted / Rejected / Negotiating | Sales |

### 6.2. Màn hình: Tạo Báo giá

```
┌──────────────────────────────────────────────────────────────────────┐
│  TẠO BÁO GIÁ MỚI                                                   │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ── THÔNG TIN CHUNG ──                                              │
│  Mã báo giá:    [AUTO - QT-2026-00125   ]                          │
│  Ngày báo giá:  [13/03/2026             ]                           │
│  Ngày hết hạn:  [27/03/2026             ] * (Validity)              │
│  Khách hàng:    [ABC Corp ▼             ] * [+ Thêm KH mới]        │
│  Người liên hệ: [Nguyễn Văn A           ]                          │
│  Incoterms:     [FOB ▼                  ] *                        │
│                                                                      │
│  ── TUYẾN VẬN CHUYỂN ──                                            │
│  POL:           [VNSGN ▼ - Cát Lái      ] *                        │
│  POD:           [USLAX ▼ - Los Angeles  ] *                        │
│  Loại dịch vụ:  [FCL ▼                  ] *                        │
│  Loại container:[40HC ▼                 ] *                        │
│  Số lượng cont: [2                      ] *                        │
│  Commodity:     [Garment                ]                           │
│                                                                      │
│  ── GIÁ CƯỚC (TỰ ĐỘNG TRA TỪ PRICING) ──                          │
│  ┌──────────────────────────────────────────────────────────┐       │
│  │ ✅ Tìm thấy 3 giá cước:                                 │       │
│  │ ┌────┬────────┬───────┬────────┬───────┬───────────────┐│       │
│  │ │ ○  │Hãng tàu│Giá    │ĐVT    │T/T    │Hiệu lực      ││       │
│  │ ├────┼────────┼───────┼────────┼───────┼───────────────┤│       │
│  │ │ ◉  │MAERSK  │$2,500 │/cont  │25 ngày│01/03-31/03/26 ││       │
│  │ │ ○  │MSC     │$2,300 │/cont  │28 ngày│01/03-15/04/26 ││       │
│  │ │ ○  │COSCO   │$2,100 │/cont  │32 ngày│01/03-30/04/26 ││       │
│  │ └────┴────────┴───────┴────────┴───────┴───────────────┘│       │
│  │                                                          │       │
│  │ ❌ Nếu không có giá phù hợp:                            │       │
│  │    [📩 Gửi Pricing Request]                              │       │
│  └──────────────────────────────────────────────────────────┘       │
│                                                                      │
│  Giá cước đã chọn: MAERSK — $2,500 / container                     │
│                                                                      │
│  ── PHÍ LOCAL SERVICES ──                              [+ Thêm phí] │
│  ┌────┬────────────────────┬───────┬───────┬──────┬────────┬───────┐│
│  │STT │Tên phí             │Đơn giá│ĐVT    │SL    │Tiền tệ │Thành $││
│  ├────┼────────────────────┼───────┼───────┼──────┼────────┼───────┤│
│  │ 1  │THC                 │175    │/cont  │2     │USD     │350    ││
│  │ 2  │B/L Fee             │50     │/bl    │1     │USD     │50     ││
│  │ 3  │Seal Fee            │15     │/cont  │2     │USD     │30     ││
│  │ 4  │AMS Fee             │35     │/bl    │1     │USD     │35     ││
│  │ 5  │Trucking nội địa    │8,000  │/cont  │2     │VND(000)│16,000 ││
│  │ 6  │Khai hải quan       │1,500  │/tờ khai│1    │VND(000)│1,500  ││
│  │    │                    │       │       │      │        │ 🗑️   ││
│  └────┴────────────────────┴───────┴───────┴──────┴────────┴───────┘│
│                                                                      │
│  ── TỔNG HỢP ──                                                    │
│  Cước biển:       2 cont × $2,500     = $5,000                     │
│  Local (USD):                          = $465                       │
│  Local (VND):                          = 17,500,000 VND             │
│  ──────────────────────────────────────────                         │
│  TỔNG (USD):      $5,465                                           │
│  TỔNG (VND):      17,500,000 VND                                   │
│                                                                      │
│  Ghi chú:        [Free time: 14 days at destination               ]│
│  Điều kiện TT:   [Thanh toán trong 30 ngày ▼                     ]│
│                                                                      │
│           [Hủy]  [Lưu nháp]  [📄 Xuất PDF]  [📊 Xuất Excel]      │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.3. Màn hình: Danh sách báo giá

```
┌─────────────────────────────────────────────────────────────────────┐
│  DANH SÁCH BÁO GIÁ                                  [+ Tạo mới]   │
├─────────────────────────────────────────────────────────────────────┤
│  KH: [______] Tuyến: [___→___] TT: [Tất cả ▼] Từ: [__] Đến: [__]│
├────┬──────────┬──────────┬────────┬────────┬────────┬──────┬──────┤
│STT │Mã QT     │Khách hàng│Tuyến   │Tổng giá│Ngày tạo│Status│ ⚙️  │
├────┼──────────┼──────────┼────────┼────────┼────────┼──────┼──────┤
│ 1  │QT-26-125 │ABC Corp  │SGN→LAX │$5,465  │13/03/26│Sent  │📋📄 │
│ 2  │QT-26-124 │DEF Ltd   │HPH→HAM │$3,200  │12/03/26│Accept│📋📄 │
│ 3  │QT-26-123 │GHI Inc   │SGN→FXT │$4,100  │11/03/26│Reject│📋📄 │
├────┴──────────┴──────────┴────────┴────────┴────────┴──────┴──────┤
│  📋 = Sao chép   📄 = Xuất file            Tổng: 125 báo giá     │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.4. Mẫu file báo giá (Quotation PDF / Excel)

File xuất ra bao gồm các phần:

| Phần | Nội dung |
|---|---|
| **Header** | Logo công ty, tên công ty, địa chỉ, SĐT, email |
| **Tiêu đề** | QUOTATION — Mã báo giá, Ngày, Validity |
| **Thông tin khách** | Tên công ty, người liên hệ, địa chỉ |
| **Tuyến vận chuyển** | POL → POD, loại dịch vụ, loại container, số lượng |
| **Giá cước** | Hãng tàu, giá cước / ĐVT, transit time, free time |
| **Local charges** | Bảng chi tiết các phí local (tên, đơn giá, ĐVT, SL, thành tiền) |
| **Tổng cộng** | Tổng cước + Tổng local → Grand Total (USD + VND) |
| **Điều kiện** | Payment terms, ghi chú, validity |
| **Footer** | Chữ ký / tên Sales, thông tin công ty |

---

## 7. ĐIỀU KIỆN NGHIỆP VỤ

### 7.1. Pricing

| ID | Điều kiện | Chi tiết |
|---|---|---|
| PR-C01 | Giá cước unique | Không trùng: Hãng tàu + POL + POD + Loại cont + Thời hạn hiệu lực |
| PR-C02 | Ngày hết hạn > Ngày hiệu lực | Validate khi tạo/sửa |
| PR-C03 | Tự động expired | Khi ngày hiện tại > `valid_to` → status = 'expired' |
| PR-C04 | Pricing Request bắt buộc POL + POD | Không cho tạo nếu thiếu |
| PR-C05 | Chỉ Pricing mới xử lý Request | Sales chỉ tạo và xem, không sửa status |
| PR-C06 | Thông báo Sales khi hoàn tất | Gửi notification khi Pricing hoàn tất request |

### 7.2. Quotation

| ID | Điều kiện | Chi tiết |
|---|---|---|
| QT-C01 | Bắt buộc KH + Tuyến + Dịch vụ | Không tạo QT nếu thiếu |
| QT-C02 | Tra giá tự động | Lọc `rate_cards` theo POL + POD + container type + status='active' + còn hạn |
| QT-C03 | Validity > ngày tạo | Validate ngày hết hạn phải sau ngày tạo |
| QT-C04 | Tự động expired | Cron job kiểm tra `validity_date` → chuyển status = 'expired' |
| QT-C05 | Sales chỉ thấy QT của mình | Manager / Admin thấy tất cả |
| QT-C06 | Xuất file không qua phần mềm | Sales tải file về máy, tự gửi email |

### 7.3. Master Data

| ID | Điều kiện | Chi tiết |
|---|---|---|
| MD-C01 | Mã khách hàng unique | Tự động tăng (KH00001, KH00002, ...) |
| MD-C02 | Mã cảng unique | Theo chuẩn UN/LOCODE |
| MD-C03 | Mã phí unique | THC, BL_FEE, SEAL, ... |
| MD-C04 | Trạng thái Active / Inactive | Không xóa cứng, chỉ chuyển Inactive |
| MD-C05 | Tỷ giá theo ngày | Mỗi cặp tiền tệ có 1 tỷ giá / ngày |

---

## 8. PHÂN QUYỀN

### 8.1. Ma trận phân quyền (trong phạm vi báo giá)

| Tính năng \ Role | Admin | Manager | Sales | Pricing |
|---|---|---|---|---|
| **Master Data** | CRUD | View | View | View |
| **Rate Cards** | CRUD | View | View | CRUD |
| **Pricing Request** | CRUD | View | Create + View | Process |
| **Quotation** | CRUD | View All | CRUD (own) | — |
| **Xuất file QT** | ✅ | ✅ | ✅ | — |
| **Users** | CRUD | View | — | — |

> **CRUD** = Create, Read, Update, Delete  
> **View** = Chỉ xem  
> **Own** = Chỉ xem/sửa của mình  
> **Process** = Nhận, xử lý, hoàn tất  
> **—** = Không truy cập

### 8.2. Quy tắc phân quyền

- 1 user có thể có **nhiều role** (ví dụ: vừa Sales vừa CS).
- Quyền thực tế = **UNION** (hợp) tất cả permission từ các role.
- Nếu cùng 1 permission có nhiều scope (own / all) → áp dụng **scope rộng nhất**.

---

## 9. DATABASE — CÁC BẢNG LIÊN QUAN

### 9.1. Tổng quan

Quy trình báo giá sử dụng **16 bảng** trong database:

| STT | Table Name | Nhóm | Mô tả |
|---|---|---|---|
| 1 | `countries` | Master Data | Danh mục quốc gia |
| 2 | `ports` | Master Data | Danh mục cảng |
| 3 | `container_types` | Master Data | Loại container |
| 4 | `charge_types` | Master Data | Danh mục phí Local Services |
| 5 | `currencies` | Master Data | Đồng tiền |
| 6 | `exchange_rates` | Master Data | Tỷ giá hàng ngày |
| 7 | `customers` | Master Data | Khách hàng |
| 8 | `carriers` | Master Data | Hãng tàu |
| 9 | `rate_cards` | Pricing | Bảng giá cước |
| 10 | `pricing_requests` | Pricing | Yêu cầu báo giá nội bộ |
| 11 | `quotations` | Quotation | Báo giá |
| 12 | `quotation_charges` | Quotation | Chi tiết phí local trên báo giá |
| 13 | `users` | User Mgmt | Tài khoản nhân viên |
| 14 | `roles` | User Mgmt | Vai trò |
| 15 | `user_roles` | User Mgmt | Gán role cho user |
| 16 | `notifications` | User Mgmt | Thông báo nội bộ |

### 9.2. Chi tiết cấu trúc từng bảng

#### 9.2.1. MASTER DATA

**Table: `countries`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| code | VARCHAR(3) | NO | Mã quốc gia (VN, US, JP, ...) |
| name | VARCHAR(100) | NO | Tên quốc gia |
| name_vi | VARCHAR(100) | YES | Tên tiếng Việt |

---

**Table: `ports`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(10) | NO | Mã cảng UN/LOCODE (VNSGN, USLAX, ...) |
| name | VARCHAR(200) | NO | Tên cảng |
| port_type | ENUM | NO | 'seaport', 'airport', 'icd', 'depot' |
| country_id | INT FK | NO | FK → countries.id |
| city | VARCHAR(100) | YES | Thành phố |
| status | ENUM | NO | 'active', 'inactive' |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `container_types`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| code | VARCHAR(10) | NO | 20DC, 40DC, 40HC, 20RF, ... |
| name | VARCHAR(50) | NO | Tên đầy đủ |
| teu | DECIMAL(3,1) | NO | TEU (20DC=1, 40HC=2) |
| max_weight_kg | INT | YES | Trọng lượng tối đa (kg) |
| internal_cbm | DECIMAL(5,2) | YES | Thể tích bên trong (m³) |
| status | ENUM | NO | 'active', 'inactive' |

---

**Table: `charge_types`** (Danh mục phí Local Services)

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | THC, BL_FEE, SEAL, DO_FEE, ... |
| name | VARCHAR(100) | NO | Tên phí |
| name_vi | VARCHAR(100) | YES | Tên tiếng Việt |
| charge_category | ENUM | NO | 'origin', 'freight', 'destination', 'other' |
| default_currency | VARCHAR(3) | YES | Đồng tiền mặc định (USD/VND) |
| default_unit | VARCHAR(20) | YES | Đơn vị mặc định (per_cont, per_bl, ...) |
| note | TEXT | YES | Mô tả |
| status | ENUM | NO | 'active', 'inactive' |

---

**Table: `currencies`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| code | VARCHAR(3) | NO | USD, VND, EUR, ... |
| name | VARCHAR(50) | NO | Tên đồng tiền |
| symbol | VARCHAR(5) | YES | $, ₫, €, ... |

---

**Table: `exchange_rates`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| from_currency | VARCHAR(3) | NO | Đồng tiền nguồn |
| to_currency | VARCHAR(3) | NO | Đồng tiền đích |
| rate | DECIMAL(15,4) | NO | Tỷ giá |
| effective_date | DATE | NO | Ngày hiệu lực |
| created_by | INT FK | YES | FK → users.id |
| created_at | TIMESTAMP | NO | |

---

**Table: `customers`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã KH (unique, auto) |
| company_name | VARCHAR(255) | NO | Tên công ty |
| short_name | VARCHAR(100) | YES | Tên viết tắt |
| customer_type | ENUM | NO | 'shipper', 'consignee', 'both' |
| tax_code | VARCHAR(50) | YES | Mã số thuế |
| address | TEXT | NO | Địa chỉ |
| country_id | INT FK | NO | FK → countries.id |
| city | VARCHAR(100) | YES | Thành phố |
| contact_person | VARCHAR(100) | YES | Người liên hệ |
| contact_title | VARCHAR(50) | YES | Chức vụ |
| phone | VARCHAR(50) | NO | SĐT |
| email | VARCHAR(100) | NO | Email |
| website | VARCHAR(200) | YES | Website |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'active', 'inactive' |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `carriers`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã hãng tàu (MAERSK, MSC, ...) |
| name | VARCHAR(255) | NO | Tên đầy đủ |
| short_name | VARCHAR(50) | YES | Tên viết tắt |
| carrier_type | ENUM | NO | 'ocean', 'air', 'road', 'rail' |
| scac_code | VARCHAR(10) | YES | Mã SCAC |
| country_id | INT FK | YES | FK → countries.id |
| address | TEXT | YES | Địa chỉ |
| contact_person | VARCHAR(100) | YES | Người liên hệ |
| phone | VARCHAR(50) | YES | SĐT |
| email | VARCHAR(100) | YES | Email |
| website | VARCHAR(200) | YES | Website |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'active', 'inactive' |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

#### 9.2.2. PRICING

**Table: `rate_cards`** (Bảng giá cước)

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| carrier_id | BIGINT FK | NO | FK → carriers.id |
| pol_id | BIGINT FK | NO | FK → ports.id (cảng xếp) |
| pod_id | BIGINT FK | NO | FK → ports.id (cảng dỡ) |
| container_type_id | INT FK | NO | FK → container_types.id |
| service_type | ENUM | NO | 'fcl', 'lcl', 'air' |
| rate | DECIMAL(12,2) | NO | Giá cước |
| currency | VARCHAR(3) | NO | USD, VND, EUR |
| unit | VARCHAR(20) | NO | 'per_cont', 'per_cbm', 'per_kg' |
| valid_from | DATE | NO | Ngày bắt đầu hiệu lực |
| valid_to | DATE | NO | Ngày hết hạn |
| transit_days | INT | YES | Số ngày vận chuyển |
| free_time_days | INT | YES | Số ngày miễn phí |
| transshipment_port_id | BIGINT FK | YES | FK → ports.id (cảng trung chuyển) |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'active', 'expired', 'draft' |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `pricing_requests`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã yêu cầu (PRQ-00001) |
| requested_by | INT FK | NO | FK → users.id (Sales gửi) |
| pol_id | BIGINT FK | NO | FK → ports.id |
| pod_id | BIGINT FK | NO | FK → ports.id |
| container_type_id | INT FK | YES | FK → container_types.id |
| service_type | ENUM | NO | 'fcl', 'lcl', 'air' |
| commodity | VARCHAR(255) | YES | Mô tả hàng hóa |
| customer_id | BIGINT FK | YES | FK → customers.id |
| note | TEXT | YES | Ghi chú Sales |
| status | ENUM | NO | 'pending', 'processing', 'completed', 'cancelled' |
| assigned_to | INT FK | YES | FK → users.id (Pricing xử lý) |
| response_note | TEXT | YES | Phản hồi của Pricing |
| rate_card_id | BIGINT FK | YES | FK → rate_cards.id (giá đã cập nhật) |
| completed_at | TIMESTAMP | YES | Ngày hoàn tất |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

#### 9.2.3. QUOTATION

**Table: `quotations`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã báo giá (QT-2026-00125) |
| customer_id | BIGINT FK | NO | FK → customers.id |
| contact_person | VARCHAR(100) | YES | Người liên hệ |
| incoterms | VARCHAR(10) | NO | FOB, CIF, DDP, ... |
| pol_id | BIGINT FK | NO | FK → ports.id |
| pod_id | BIGINT FK | NO | FK → ports.id |
| service_type | ENUM | NO | 'fcl', 'lcl', 'air' |
| container_type_id | INT FK | YES | FK → container_types.id |
| container_qty | INT | YES | Số lượng container |
| commodity | VARCHAR(255) | YES | Mô tả hàng hóa |
| rate_card_id | BIGINT FK | YES | FK → rate_cards.id (giá cước đã chọn) |
| carrier_id | BIGINT FK | YES | FK → carriers.id |
| freight_rate | DECIMAL(12,2) | YES | Giá cước / đơn vị |
| freight_currency | VARCHAR(3) | YES | Đồng tiền cước |
| freight_unit | VARCHAR(20) | YES | Đơn vị tính cước |
| total_freight | DECIMAL(15,2) | YES | Tổng cước = rate × qty |
| total_local_usd | DECIMAL(15,2) | YES | Tổng phí local (USD) |
| total_local_vnd | DECIMAL(18,0) | YES | Tổng phí local (VND) |
| grand_total_usd | DECIMAL(15,2) | YES | Tổng cộng (USD) |
| grand_total_vnd | DECIMAL(18,0) | YES | Tổng cộng (VND) |
| transit_days | INT | YES | Thời gian vận chuyển |
| free_time_days | INT | YES | Free time |
| payment_terms | VARCHAR(100) | YES | Điều kiện thanh toán |
| validity_date | DATE | NO | Ngày hết hạn báo giá |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'draft', 'sent', 'accepted', 'rejected', 'negotiating', 'expired' |
| pricing_request_id | BIGINT FK | YES | FK → pricing_requests.id (nếu có) |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `quotation_charges`** (Chi tiết phí local trên báo giá)

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| quotation_id | BIGINT FK | NO | FK → quotations.id |
| charge_type_id | INT FK | NO | FK → charge_types.id |
| charge_name | VARCHAR(100) | NO | Tên phí (có thể ghi đè) |
| unit_price | DECIMAL(12,2) | NO | Đơn giá |
| unit | VARCHAR(20) | NO | Đơn vị (per_cont, per_bl, ...) |
| quantity | INT | NO | Số lượng |
| currency | VARCHAR(3) | NO | USD, VND |
| amount | DECIMAL(15,2) | NO | Thành tiền = unit_price × quantity |
| note | TEXT | YES | Ghi chú |
| sort_order | INT | YES | Thứ tự hiển thị |

---

#### 9.2.4. USER MANAGEMENT (rút gọn — chỉ các bảng liên quan)

**Table: `users`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| username | VARCHAR(50) | NO | Tên đăng nhập |
| email | VARCHAR(100) | NO | Email |
| password_hash | VARCHAR(255) | NO | Mật khẩu mã hóa |
| full_name | VARCHAR(100) | NO | Họ tên |
| phone | VARCHAR(20) | YES | SĐT |
| department | VARCHAR(50) | YES | Phòng ban |
| avatar_url | VARCHAR(500) | YES | Ảnh đại diện |
| status | ENUM | NO | 'active', 'inactive', 'locked' |
| last_login | TIMESTAMP | YES | Lần đăng nhập cuối |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `roles`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | admin, sales, pricing, manager, ... |
| name | VARCHAR(50) | NO | Tên vai trò |
| description | TEXT | YES | Mô tả |

---

**Table: `user_roles`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| user_id | INT FK | NO | FK → users.id |
| role_id | INT FK | NO | FK → roles.id |
| assigned_at | TIMESTAMP | NO | Ngày gán |

---

**Table: `notifications`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| user_id | INT FK | NO | FK → users.id (người nhận) |
| title | VARCHAR(200) | NO | Tiêu đề |
| message | TEXT | NO | Nội dung |
| type | VARCHAR(30) | YES | 'pricing_request', 'quotation', ... |
| reference_id | BIGINT | YES | ID bản ghi liên quan |
| reference_type | VARCHAR(30) | YES | 'pricing_request', 'quotation' |
| is_read | BOOLEAN | NO | Đã đọc chưa (default: false) |
| created_at | TIMESTAMP | NO | |

---

## 10. SƠ ĐỒ QUAN HỆ DỮ LIỆU (ERD RÚT GỌN)

```
┌──────────┐         ┌──────────┐         ┌──────────────┐
│countries │◄────────│  ports   │         │container_types│
└──────────┘    ┌────└──────────┘────┐    └──────┬───────┘
                │         │         │            │
                │         │         │            │
          ┌─────▼──┐ ┌────▼───┐ ┌───▼────┐      │
          │carriers │ │  POL   │ │  POD   │      │
          └───┬────┘ └───┬────┘ └───┬────┘      │
              │          │          │            │
              │     ┌────▼──────────▼────┐      │
              ├────►│    rate_cards      │◄─────┘
              │     └────────┬───────────┘
              │              │
              │         (tra giá)
              │              │
┌──────────┐  │     ┌────────▼───────────┐     ┌──────────────┐
│customers │──┼────►│    quotations      │────►│pricing_requests│
└──────────┘  │     └────────┬───────────┘     └──────────────┘
              │              │
              │     ┌────────▼───────────┐
              │     │ quotation_charges  │
              │     └────────────────────┘
              │              │
              │     ┌────────▼───────────┐
              │     │   charge_types     │
              │     └────────────────────┘
              │
┌──────────┐  │     ┌──────────┐    ┌──────────┐
│  users   │──┘     │  roles   │───►│user_roles│
└──────────┘        └──────────┘    └──────────┘
     │
     └─────────────►┌──────────────┐
                    │notifications │
                    └──────────────┘

┌──────────┐    ┌──────────────┐
│currencies│    │exchange_rates│
└──────────┘    └──────────────┘
```

**Quan hệ chính:**

| Quan hệ | Mô tả |
|---|---|
| `quotations` → `customers` | N:1 — Mỗi QT thuộc 1 khách hàng |
| `quotations` → `rate_cards` | N:1 — Mỗi QT chọn 1 giá cước |
| `quotations` → `ports` (POL, POD) | N:1 — Mỗi QT có 1 cảng xếp, 1 cảng dỡ |
| `quotations` → `carriers` | N:1 — Mỗi QT gắn 1 hãng tàu |
| `quotations` → `pricing_requests` | 1:1 (tùy chọn) — Nếu tạo từ Pricing Request |
| `quotations` → `quotation_charges` | 1:N — Mỗi QT có nhiều dòng phí local |
| `quotation_charges` → `charge_types` | N:1 — Mỗi dòng phí thuộc 1 loại phí |
| `rate_cards` → `carriers` + `ports` + `container_types` | N:1 — Giá cước theo hãng + tuyến + cont |
| `pricing_requests` → `users` | N:1 — Sales tạo, Pricing xử lý |

---

## 11. PHỤ LỤC: THUẬT NGỮ

| Thuật ngữ | Tiếng Việt | Giải thích |
|---|---|---|
| FWD / Forwarder | Đại lý giao nhận | Công ty trung gian tổ chức vận chuyển |
| Shipper | Chủ hàng | Người gửi hàng / xuất khẩu |
| Consignee | Người nhận hàng | Bên nhận hàng tại đầu đến |
| Carrier | Hãng vận tải | Hãng tàu, hãng bay |
| POL | Cảng xếp hàng | Port of Loading |
| POD | Cảng dỡ hàng | Port of Discharge |
| FCL | Hàng nguyên cont | Full Container Load |
| LCL | Hàng lẻ | Less than Container Load |
| Incoterms | Điều kiện giao hàng | FOB, CIF, DDP, DAP, ... |
| Rate Card | Bảng giá cước | Bảng giá cước vận chuyển theo tuyến |
| Pricing Request | Yêu cầu báo giá nội bộ | Sales gửi cho Pricing khi tuyến chưa có giá |
| Quotation | Báo giá | Bản báo giá gửi khách hàng |
| Local Charges | Phí dịch vụ nội địa | THC, trucking, customs fee, D/O fee, ... |
| THC | Phí xếp dỡ | Terminal Handling Charge |
| B/L | Vận đơn | Bill of Lading |
| D/O | Lệnh giao hàng | Delivery Order |
| Transit Time | Thời gian vận chuyển | Số ngày tàu chạy từ POL → POD |
| Free Time | Thời gian miễn phí | Số ngày miễn phí lưu container tại cảng đến |
| Validity | Hiệu lực | Thời hạn hiệu lực của báo giá hoặc giá cước |
| UN/LOCODE | Mã cảng quốc tế | United Nations Code for Trade and Transport Locations |

---

> **Ghi chú cuối:**  
> Tài liệu này chỉ mô tả quy trình **từ khi nhận yêu cầu khách hàng đến khi báo giá được chấp nhận**.  
> Các quy trình tiếp theo (Shipment, Trucking, Documentation, Accounting) được mô tả trong tài liệu thiết kế hệ thống tổng thể (`THIET_KE_HE_THONG_FORWARDING.md`).  
> Database schema trong tài liệu này là **tập con** của schema đầy đủ trong tài liệu thiết kế hệ thống.

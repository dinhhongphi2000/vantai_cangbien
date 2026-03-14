# TÀI LIỆU THIẾT KẾ HỆ THỐNG PHẦN MỀM QUẢN LÝ FORWARDING

> **Phiên bản:** 1.0  
> **Ngày tạo:** 13/03/2026  
> **Tham chiếu:** Bản mô tả nghiệp vụ & Bản mô tả chứng từ Forwarding  
> **Loại hình:** Phần mềm quản lý nội bộ cho công ty Freight Forwarder

---

## MỤC LỤC

1. [Tổng quan hệ thống](#1-tổng-quan-hệ-thống)
2. [Module 1: Quản lý danh mục (Master Data)](#2-module-1-quản-lý-danh-mục)
3. [Module 2: Pricing (Quản lý giá cước)](#3-module-2-pricing)
4. [Module 3: Quotation (Báo giá)](#4-module-3-quotation)
5. [Module 4: Shipment (Quản lý lô hàng)](#5-module-4-shipment)
6. [Module 5: Trucking (Điều xe)](#6-module-5-trucking)
7. [Module 6: Documentation (Chứng từ)](#7-module-6-documentation)
8. [Module 7: Accounting (Tài chính)](#8-module-7-accounting)
9. [Module 8: Reports (Báo cáo)](#9-module-8-reports)
10. [Module 9: User Management (Phân quyền)](#10-module-9-user-management)
11. [Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)
12. [Timeline & Báo giá dự án](#12-timeline--báo-giá-dự-án)

---

## 1. TỔNG QUAN HỆ THỐNG

### 1.1. Thông tin chung

| Hạng mục | Chi tiết |
|---|---|
| **Loại phần mềm** | Web Application (SPA) |
| **Người dùng** | Nhân viên nội bộ công ty (Sales, Pricing, CS, Docs, Kế toán, Admin) |
| **Khách hàng** | ❌ KHÔNG truy cập phần mềm |
| **Đa ngôn ngữ** | Tiếng Việt (chính), Tiếng Anh (tùy chọn) |
| **Đa tiền tệ** | USD, VND, EUR (có tỷ giá quy đổi) |

### 1.2. Phân quyền tổng quan

| Role | Mô tả | Quyền chính |
|---|---|---|
| **Admin** | Quản trị viên | Toàn quyền hệ thống |
| **Manager** | Quản lý | Xem tất cả, duyệt, báo cáo |
| **Sales** | Nhân viên kinh doanh | Quotation, xem Shipment, xem Pricing |
| **Pricing** | Nhân viên định giá | Quản lý bảng giá, xử lý Pricing Request |
| **CS** | Customer Service | Shipment, Booking, Trucking, Pre-alert |
| **Docs** | Chứng từ | Quản lý chứng từ, khai hải quan |
| **Accountant** | Kế toán | Debit/Credit Note, Profit/Loss, công nợ |

> Ghi chú:
> - 1 nhân viên (user) co the duoc gan nhieu role.
> - Quyen thuc te cua user = tong hop (UNION) quyen tu tat ca role dang duoc gan.

### 1.3. Sơ đồ module

```
┌─────────────────────────────────────────────────────────────┐
│                      HỆ THỐNG FWD                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ Master   │  │ Pricing  │  │Quotation │  │ Shipment │    │
│  │ Data     │→ │          │→ │          │→ │          │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
│                                                 │            │
│                              ┌──────────────────┼──────┐    │
│                              │                  │      │    │
│                         ┌────▼───┐  ┌───▼────┐ ┌▼─────┐   │
│                         │Trucking│  │  Docs  │ │ Acct │   │
│                         └────────┘  └────────┘ └──────┘   │
│                                                              │
│  ┌──────────┐  ┌──────────┐                                  │
│  │ Reports  │  │  Users   │                                  │
│  └──────────┘  └──────────┘                                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. MODULE 1: QUẢN LÝ DANH MỤC (Master Data)

### 2.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| MD-01 | Quản lý Khách hàng | CRUD khách hàng (Shipper / Consignee) | Admin, Sales, CS |
| MD-02 | Quản lý Hãng tàu | CRUD Carrier (hãng tàu, hãng bay) | Admin, Pricing |
| MD-03 | Quản lý Nhà xe | CRUD công ty vận tải nội địa | Admin, CS |
| MD-04 | Quản lý Đại lý nước ngoài | CRUD Overseas Agent | Admin, CS, Sales |
| MD-05 | Quản lý Cảng | CRUD Port (cảng biển, sân bay, ICD) | Admin |
| MD-06 | Quản lý Kho / Depot | CRUD Warehouse, Depot | Admin, CS |
| MD-07 | Quản lý Loại container | CRUD container type (20DC, 40HC, ...) | Admin |
| MD-08 | Quản lý Loại hàng hóa | CRUD commodity | Admin |
| MD-09 | Danh mục phí Local Services | CRUD các loại phí (THC, B/L fee, ...) | Admin, Pricing |
| MD-10 | Quản lý Đơn vị tính | CRUD unit (Per cont, Per CBM, ...) | Admin |
| MD-11 | Quản lý Tiền tệ & Tỷ giá | CRUD currency, tỷ giá hàng ngày | Admin, Accountant |

### 2.2. Màn hình: Quản lý Khách hàng (MD-01)

#### Màn hình danh sách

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
│ 3   │ DEF Ltd      │ Cả hai   │ Japan     │ +81... │ ✏️🗑️ │
├─────┴──────────────┴──────────┴───────────┴────────┴───────┤
│  Trang: < 1 2 3 ... >                     Tổng: 150 KH    │
└─────────────────────────────────────────────────────────────┘
```

#### Màn hình thêm/sửa

```
┌─────────────────────────────────────────────────────────────┐
│  THÊM / SỬA KHÁCH HÀNG                                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Mã KH:        [AUTO - KH00001     ]                       │
│  Tên công ty:  [_____________________] *                    │
│  Tên viết tắt: [_____________________]                      │
│  Loại:         [Shipper ▼] (Shipper / Consignee / Cả hai)  │
│  MST:          [_____________________]                      │
│  Địa chỉ:     [_____________________] *                    │
│  Quốc gia:     [Việt Nam ▼         ] *                     │
│  Thành phố:    [_____________________]                      │
│  Người LH:     [_____________________]                      │
│  Chức vụ:      [_____________________]                      │
│  SĐT:          [_____________________] *                    │
│  Email:        [_____________________] *                    │
│  Website:      [_____________________]                      │
│  Ghi chú:      [_____________________]                      │
│  Trạng thái:   [◉ Active  ○ Inactive]                      │
│                                                              │
│                              [Hủy]  [Lưu]                  │
└─────────────────────────────────────────────────────────────┘
```

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `customers` | Khách hàng (Shipper / Consignee) |
| `carriers` | Hãng tàu / hãng bay |
| `trucking_companies` | Công ty vận tải nội địa |
| `overseas_agents` | Đại lý nước ngoài |
| `ports` | Cảng biển, sân bay, ICD |
| `countries` | Danh mục quốc gia |
| `container_types` | Loại container (20DC, 40HC, ...) |
| `charge_types` | Danh mục phí Local Services |
| `currencies` | Đồng tiền |
| `exchange_rates` | Tỷ giá hàng ngày |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

---

## 3. MODULE 2: PRICING (Quản lý giá cước)

### 3.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| PR-01 | Quản lý bảng giá cước | CRUD giá cước theo tuyến/hãng tàu/container | Pricing, Admin |
| PR-02 | Tra giá cước | Tìm giá theo tuyến (POL→POD) + loại cont | Sales, Pricing |
| PR-03 | Pricing Request | Sales gửi yêu cầu, Pricing xử lý | Sales (tạo), Pricing (xử lý) |
| PR-04 | Lịch sử giá | Xem lịch sử thay đổi giá theo tuyến | Pricing, Manager |
| PR-05 | Import giá hàng loạt | Upload Excel bảng giá | Pricing, Admin |
| PR-06 | Cảnh báo giá hết hạn | Tự động cảnh báo khi giá sắp/đã hết hạn | Pricing |

### 3.2. Màn hình: Bảng giá cước (PR-01)

#### Màn hình danh sách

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

#### Màn hình thêm/sửa giá cước

```
┌─────────────────────────────────────────────────────────────┐
│  THÊM / SỬA GIÁ CƯỚC                                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Hãng tàu:      [MAERSK ▼        ] *                       │
│  POL:           [VNSGN ▼         ] * (Cảng Cát Lái)        │
│  POD:           [USLAX ▼         ] * (Los Angeles)          │
│  Loại container:[40HC ▼          ] *                        │
│  Loại hàng:     [FCL ▼           ] *                        │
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

### 3.3. Màn hình: Pricing Request (PR-03)

#### Màn hình danh sách (dành cho Pricing)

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

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `rate_cards` | Bảng giá cước theo tuyến / hãng tàu / container |
| `pricing_requests` | Yêu cầu báo giá từ Sales → Pricing |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

### 3.4. Điều kiện nghiệp vụ — Pricing

| ID | Điều kiện | Chi tiết |
|---|---|---|
| PR-C01 | Giá cước unique | Không trùng: Hãng tàu + POL + POD + Loại cont + Thời hạn |
| PR-C02 | Ngày hết hạn > Ngày hiệu lực | Validate khi tạo/sửa |
| PR-C03 | Tự động chuyển status = 'expired' | Khi ngày hiện tại > valid_to |
| PR-C04 | Pricing Request bắt buộc có POL + POD | Không cho tạo nếu thiếu |
| PR-C05 | Chỉ Pricing mới xử lý Request | Sales chỉ tạo và xem, không sửa status |
| PR-C06 | Thông báo Sales khi hoàn tất | Gửi notification khi Pricing hoàn tất request |

---

## 4. MODULE 3: QUOTATION (Báo giá)

### 4.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| QT-01 | Tạo báo giá | Chọn tuyến → tra giá → thêm local charges → tạo QT | Sales |
| QT-02 | Tra giá tự động | Khi chọn tuyến, hệ thống tự tìm giá trong rate_cards | Sales |
| QT-03 | Gửi Pricing Request | Nếu chưa có giá → tạo yêu cầu cho Pricing | Sales |
| QT-04 | Thêm phí Local Services | Thêm các dòng phí local vào báo giá | Sales |
| QT-05 | Xuất file báo giá | Xuất PDF / Excel để gửi email cho khách | Sales |
| QT-06 | Sao chép báo giá | Duplicate báo giá cũ để tạo mới | Sales |
| QT-07 | Lịch sử báo giá | Xem danh sách tất cả báo giá, lọc theo KH/tuyến/status | Sales, Manager |
| QT-08 | Chuyển trạng thái | Draft → Sent → Accepted / Rejected / Negotiating | Sales |

### 4.2. Màn hình: Tạo báo giá (QT-01)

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

### 4.3. Màn hình: Danh sách báo giá (QT-07)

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

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `quotations` | Báo giá |
| `quotation_charges` | Chi tiết phí local trên báo giá |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

### 4.4. Điều kiện nghiệp vụ — Quotation

| ID | Điều kiện | Chi tiết |
|---|---|---|
| QT-C01 | Bắt buộc chọn KH + Tuyến + Loại dịch vụ | Không tạo QT nếu thiếu |
| QT-C02 | Tra giá tự động khi chọn tuyến | Lọc rate_cards theo POL + POD + cont + status='active' + còn hạn |
| QT-C03 | Validity phải > ngày tạo | Validate |
| QT-C04 | Tự động expired khi hết hạn | Cron job kiểm tra validity_date |
| QT-C05 | Chỉ Sales tạo cho KH của mình | Hoặc Manager/Admin thấy tất cả |
| QT-C06 | Accepted → có thể tạo Shipment | Tạo link từ QT sang Shipment |
| QT-C07 | Xuất file không qua phần mềm | Sales tải file về, tự gửi email |

---

## 5. MODULE 4: SHIPMENT (Quản lý lô hàng)

### 5.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| SH-01 | Tạo Shipment | Tạo mới từ Quotation accepted hoặc tạo trực tiếp | CS |
| SH-02 | Cập nhật Shipment | Sửa thông tin lô hàng | CS |
| SH-03 | Booking Request | Gửi booking cho hãng tàu | CS |
| SH-04 | Nhận Booking Confirmation | Cập nhật thông tin booking xác nhận | CS |
| SH-05 | Timeline / Tracking | Theo dõi trạng thái từng bước | CS, Sales, Manager |
| SH-06 | Dashboard Shipment | Tổng quan tất cả shipment đang xử lý | CS, Manager |
| SH-07 | Tìm kiếm Shipment | Tìm theo mã, B/L, khách hàng, tuyến | Tất cả |
| SH-08 | Đóng Shipment | Đánh dấu hoàn tất khi đã đối soát xong | CS, Accountant |

### 5.2. Màn hình: Chi tiết Shipment (SH-01/02)

```
┌──────────────────────────────────────────────────────────────────────┐
│  SHIPMENT: SHP-2026-00089                    Trạng thái: [Booking ▼]│
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─── Tab ──────────────────────────────────────────────────────┐   │
│  │[Thông tin] [Booking] [Trucking] [Chứng từ] [Chi phí] [Log] │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                      │
│  ══ TAB: THÔNG TIN CHUNG ══                                        │
│                                                                      │
│  ── THÔNG TIN SHIPMENT ──                                           │
│  Mã Shipment:   SHP-2026-00089          Từ QT: QT-2026-00125       │
│  Loại:          [Xuất khẩu ▼]           Dịch vụ: [FCL ▼]          │
│  Ngày tạo:      13/03/2026              Người tạo: Hoa NTT (CS)   │
│                                                                      │
│  ── CÁC BÊN LIÊN QUAN ──                                           │
│  Shipper:       [ABC Corp ▼            ] *                          │
│  Consignee:     [XYZ Inc ▼             ] *                          │
│  Notify Party:  [XYZ Inc               ]                            │
│  Agent:         [US Logistics LLC ▼    ]                            │
│  Sales phụ trách: [Lan NTT ▼          ]                            │
│                                                                      │
│  ── TUYẾN VẬN CHUYỂN ──                                            │
│  POL:           VNSGN — Cát Lái                                     │
│  POD:           USLAX — Los Angeles                                 │
│  Incoterms:     FOB                                                  │
│                                                                      │
│  ── HÀNG HÓA ──                                                    │
│  Commodity:     Garment (quần áo)                                   │
│  HS Code:       6204.62                                              │
│  Gross Weight:  12,500 KGS                                          │
│  Volume:        45.5 CBM                                             │
│  Packages:      250 Cartons                                          │
│                                                                      │
│  ── CONTAINER ──                                    [+ Thêm cont]  │
│  ┌────┬────────────────┬──────────┬────────┬────────┬──────────┐   │
│  │STT │Container No.   │Seal No.  │Type    │Weight  │Trạng thái│   │
│  ├────┼────────────────┼──────────┼────────┼────────┼──────────┤   │
│  │ 1  │MSKU1234567     │VN123456  │40HC    │6,200 kg│Đã đóng   │   │
│  │ 2  │MSKU7654321     │VN654321  │40HC    │6,300 kg│Đã đóng   │   │
│  └────┴────────────────┴──────────┴────────┴────────┴──────────┘   │
│                                                                      │
│                                          [Lưu]                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 5.3. Trạng thái Shipment (Timeline)

```
Draft → Booking → Confirmed → In Transit → Arrived → Customs → Delivered → Closed
  │        │          │            │           │         │          │          │
  │        │          │            │           │         │          │          └─ Đã đối soát
  │        │          │            │           │         │          └─ Đã giao hàng
  │        │          │            │           │         └─ Đang thông quan
  │        │          │            │           └─ Hàng đã đến cảng
  │        │          │            └─ Tàu đang chạy
  │        │          └─ Đã xác nhận booking
  │        └─ Đã gửi booking request
  └─ Mới tạo / nháp
```

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `shipments` | Lô hàng (thông tin chính) |
| `shipment_containers` | Container theo từng shipment |
| `shipment_timeline` | Lịch sử trạng thái shipment |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

---

## 6. MODULE 5: TRUCKING (Điều xe)

### 6.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| TR-01 | Ghi nhận thông tin xe | Nhập: nhà xe, tài xế, SĐT, biển số | CS |
| TR-02 | Gán trucking cho container | Mỗi container gắn 1 thông tin trucking | CS |
| TR-03 | Cập nhật trạng thái | Chờ lấy → Đang chuyển → Đã giao | CS |
| TR-04 | Xem tổng hợp trucking | Danh sách xe đang hoạt động | CS, Sales, Manager |
| TR-05 | Ghi nhận chi phí trucking | Nhập chi phí từng chuyến xe | CS, Accountant |

### 6.2. Màn hình: Trucking (trong Tab Shipment)

```
┌──────────────────────────────────────────────────────────────────────┐
│  SHIPMENT: SHP-2026-00089 → Tab: TRUCKING               [+ Thêm]  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌────┬──────────────┬──────────────┬──────────┬──────────┬────────┐│
│  │Cont│Nhà xe        │Tài xế       │SĐT      │Ngày lấy  │Status  ││
│  ├────┼──────────────┼──────────────┼──────────┼──────────┼────────┤│
│  │MSK │Vận tải Hoàng │Nguyễn Văn B │0909xxx   │15/03/26  │🟡 Chờ ││
│  │123 │Long          │             │          │          │  lấy   ││
│  ├────┼──────────────┼──────────────┼──────────┼──────────┼────────┤│
│  │MSK │Vận tải Hoàng │Trần Văn C   │0912xxx   │15/03/26  │🟢 Đã  ││
│  │765 │Long          │             │          │          │  giao  ││
│  └────┴──────────────┴──────────────┴──────────┴──────────┴────────┘│
│                                                                      │
│  ── CHI TIẾT CHUYẾN XE ── (click vào dòng)                         │
│  Container:     MSKU1234567                                          │
│  Nhà xe:        [Vận tải Hoàng Long ▼  ] *                         │
│  Tài xế:        [Nguyễn Văn B          ] *                          │
│  SĐT tài xế:   [0909 123 456          ] *                          │
│  Biển số xe:    [51C-12345             ]                             │
│  Điểm lấy hàng:[KCN Tân Bình, HCM     ] *                         │
│  Ngày lấy:      [15/03/2026            ] *                          │
│  Điểm trả hàng:[Cảng Cát Lái          ]                             │
│  Chi phí:       [4,000,000  ] VND                                   │
│  Trạng thái:    [Chờ lấy ▼            ] *                          │
│  Ghi chú:       [Lấy hàng buổi sáng   ]                            │
│                                                                      │
│                              [Hủy]  [Lưu]                          │
└──────────────────────────────────────────────────────────────────────┘
```

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `trucking_assignments` | Phân công xe cho từng container |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

---

## 7. MODULE 6: DOCUMENTATION (Chứng từ)

### 7.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| DC-01 | Quản lý chứng từ theo Shipment | Mỗi Shipment có danh sách chứng từ | Docs, CS |
| DC-02 | Upload chứng từ | Upload file PDF/Image cho từng loại CT | Docs, CS |
| DC-03 | Tạo HBL | Nhập thông tin HBL trên hệ thống | Docs |
| DC-04 | Tạo D/O | Nhập thông tin D/O | Docs |
| DC-05 | Quản lý Tờ khai HQ | Ghi nhận thông tin tờ khai | Docs |
| DC-06 | Gửi Pre-alert | Tạo và ghi nhận pre-alert cho Agent | CS, Docs |
| DC-07 | Tạo Arrival Notice | Tạo AN cho Consignee (hàng nhập) | CS |
| DC-08 | Checklist chứng từ | Đánh dấu chứng từ đã có / chưa có | Docs |

### 7.2. Màn hình: Tab Chứng từ trong Shipment

```
┌──────────────────────────────────────────────────────────────────────┐
│  SHIPMENT: SHP-2026-00089 → Tab: CHỨNG TỪ               [+Upload] │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ── CHECKLIST CHỨNG TỪ ──                                           │
│  ┌────┬──────────────────────┬────────┬──────────┬────────┬────────┐│
│  │    │Loại chứng từ         │Số chứng│Ngày      │File    │Status  ││
│  │    │                      │từ      │          │        │        ││
│  ├────┼──────────────────────┼────────┼──────────┼────────┼────────┤│
│  │ ✅ │Commercial Invoice    │INV-123 │10/03/26  │📎 PDF  │Đã có   ││
│  │ ✅ │Packing List          │PL-123  │10/03/26  │📎 PDF  │Đã có   ││
│  │ ✅ │Master B/L            │MAEU123 │15/03/26  │📎 PDF  │Đã có   ││
│  │ ✅ │House B/L             │HBL-089 │15/03/26  │📎 PDF  │Đã có   ││
│  │ ⬜ │C/O                   │—       │—         │—       │Chưa có ││
│  │ ✅ │Tờ khai Hải quan      │TK-456  │14/03/26  │📎 PDF  │Thông Q ││
│  │ ✅ │D/O                   │DO-089  │15/03/26  │📎 PDF  │Đã có   ││
│  │ ✅ │Pre-alert             │—       │15/03/26  │📎 Email│Đã gửi  ││
│  └────┴──────────────────────┴────────┴──────────┴────────┴────────┘│
│                                                                      │
│  Hoàn tất: 7/8 chứng từ (87.5%)  ████████████████░░ 87%            │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `shipment_documents` | Chứng từ theo shipment (upload, checklist) |
| `customs_declarations` | Chi tiết tờ khai hải quan |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

---

## 8. MODULE 7: ACCOUNTING (Tài chính)

### 8.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| AC-01 | Tạo Debit Note | Lập phiếu thu từ khách cho Shipment | Accountant, CS |
| AC-02 | Tạo Credit Note | Ghi nhận chi phí trả cho nhà cung cấp | Accountant |
| AC-03 | Profit / Loss | Xem lãi / lỗ từng Shipment | Accountant, Manager |
| AC-04 | Quản lý công nợ KH | Danh sách công nợ khách hàng | Accountant |
| AC-05 | Quản lý công nợ NCC | Danh sách công nợ nhà cung cấp | Accountant |
| AC-06 | Xuất hóa đơn VAT | Ghi nhận VAT invoice | Accountant |
| AC-07 | Ghi nhận thanh toán | Ghi nhận thu/chi tiền | Accountant |
| AC-08 | Xuất Debit Note PDF | Xuất file DN gửi khách | Accountant |

### 8.2. Màn hình: Tab Chi phí trong Shipment

```
┌──────────────────────────────────────────────────────────────────────┐
│  SHIPMENT: SHP-2026-00089 → Tab: CHI PHÍ                           │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ══ DOANH THU (DEBIT NOTE — Thu từ khách) ══          [+ Thêm DN]  │
│  DN No: DN-2026-00089-01                Khách: ABC Corp              │
│  ┌────┬──────────────────┬──────┬──────┬────┬───────┬──────────┐   │
│  │STT │Mô tả             │ĐGiá  │ĐVT   │SL  │Tiền tệ│Thành tiền│   │
│  ├────┼──────────────────┼──────┼──────┼────┼───────┼──────────┤   │
│  │ 1  │Ocean Freight     │2,500 │/cont │ 2  │USD    │5,000     │   │
│  │ 2  │THC               │175   │/cont │ 2  │USD    │350       │   │
│  │ 3  │B/L Fee           │50    │/bl   │ 1  │USD    │50        │   │
│  │ 4  │Seal Fee          │15    │/cont │ 2  │USD    │30        │   │
│  │ 5  │AMS Fee           │35    │/bl   │ 1  │USD    │35        │   │
│  │ 6  │Trucking          │4,000 │/cont │ 2  │VND(k) │8,000     │   │
│  │ 7  │Customs Fee       │1,500 │/tk   │ 1  │VND(k) │1,500     │   │
│  └────┴──────────────────┴──────┴──────┴────┴───────┴──────────┘   │
│  Tổng USD: $5,465          Tổng VND: 9,500,000                     │
│  Trạng thái: 🟡 Chưa thanh toán                                    │
│                                                                      │
│  ══ CHI PHÍ (CREDIT NOTE — Trả cho NCC) ══           [+ Thêm CN]  │
│  ┌────┬──────────────────┬────────────────┬───────┬──────────┐     │
│  │STT │Mô tả             │Nhà cung cấp    │Tiền tệ│Số tiền   │     │
│  ├────┼──────────────────┼────────────────┼───────┼──────────┤     │
│  │ 1  │Ocean Freight     │MAERSK          │USD    │4,200     │     │
│  │ 2  │THC (gốc)         │Cảng Cát Lái    │USD    │280       │     │
│  │ 3  │Trucking          │VT Hoàng Long   │VND(k) │7,000     │     │
│  │ 4  │Customs (gốc)     │HQ Broker ABC   │VND(k) │1,200     │     │
│  └────┴──────────────────┴────────────────┴───────┴──────────┘     │
│  Tổng USD: $4,480          Tổng VND: 8,200,000                     │
│  Trạng thái: 🟡 Chưa thanh toán                                    │
│                                                                      │
│  ══ LÃI / LỖ ══                                                    │
│  ┌─────────────┬──────────┬──────────┬──────────┐                  │
│  │             │USD       │VND       │QĐ (VND)  │                  │
│  ├─────────────┼──────────┼──────────┼──────────┤                  │
│  │Doanh thu    │$5,465    │9,500,000 │145,XXX   │                  │
│  │Chi phí      │$4,480    │8,200,000 │120,XXX   │                  │
│  │Lợi nhuận    │$985      │1,300,000 │25,XXX    │                  │
│  │Biên lợi nhuận│18.0%    │          │          │                  │
│  └─────────────┴──────────┴──────────┴──────────┘                  │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `debit_notes` | Phiếu thu khách hàng |
| `debit_note_items` | Chi tiết dòng phí trên phiếu thu |
| `credit_notes` | Phiếu chi nhà cung cấp |
| `credit_note_items` | Chi tiết dòng phí trên phiếu chi |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

---

## 9. MODULE 8: REPORTS (Báo cáo)

### 9.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| RP-01 | Dashboard tổng quan | Shipment đang xử lý, doanh thu tháng, ... | Manager, Admin |
| RP-02 | Báo cáo doanh thu | Theo tháng, khách hàng, tuyến, Sales | Manager, Accountant |
| RP-03 | Báo cáo lợi nhuận | P/L theo Shipment, theo tháng | Manager, Accountant |
| RP-04 | Báo cáo công nợ KH | Danh sách công nợ phải thu | Accountant, Manager |
| RP-05 | Báo cáo công nợ NCC | Danh sách công nợ phải trả | Accountant, Manager |
| RP-06 | Báo cáo Shipment | Số lượng theo tuyến, hãng tàu, loại | Manager |
| RP-07 | Báo cáo KPI Sales | Số QT, tỉ lệ chốt, doanh thu theo Sales | Manager |
| RP-08 | Báo cáo Pricing Request | Thống kê yêu cầu, thời gian xử lý | Manager, Pricing |

### 9.2. Màn hình: Dashboard

```
┌──────────────────────────────────────────────────────────────────────┐
│  DASHBOARD                                      Tháng: [03/2026 ▼] │
├──────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ 45       │  │ $125,000 │  │ $22,500  │  │ 18.0%    │            │
│  │ Shipment │  │ Doanh thu│  │ Lợi nhuận│  │ Margin   │            │
│  │ tháng này│  │ tháng    │  │ tháng    │  │ TB       │            │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘            │
│                                                                      │
│  ┌─────────────────────────┐  ┌─────────────────────────┐          │
│  │ SHIPMENT ĐANG XỬ LÝ    │  │ CÔNG NỢ                 │          │
│  │ Booking:    8           │  │ Phải thu:  $45,000      │          │
│  │ In Transit: 15          │  │ Phải trả:  $38,000      │          │
│  │ Arrived:    5           │  │ Quá hạn:   $12,000 ⚠️   │          │
│  │ Customs:    3           │  │                         │          │
│  └─────────────────────────┘  └─────────────────────────┘          │
│                                                                      │
│  ┌─────────────────────────┐  ┌─────────────────────────┐          │
│  │ PRICING REQUEST         │  │ TOP 5 KHÁCH HÀNG        │          │
│  │ Chờ xử lý: 12 🔴       │  │ 1. ABC Corp  $35,000    │          │
│  │ Đang XL:   5  🟡       │  │ 2. DEF Ltd   $28,000    │          │
│  │ Hoàn tất:  89 🟢       │  │ 3. GHI Inc   $22,000    │          │
│  └─────────────────────────┘  └─────────────────────────┘          │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 10. MODULE 9: USER MANAGEMENT (Phân quyền)

### 10.1. Danh sách tính năng

| ID | Tính năng | Mô tả | Quyền |
|---|---|---|---|
| UM-01 | Quản lý tài khoản | CRUD user (nhân viên) | Admin |
| UM-02 | Quản lý vai trò | CRUD role (Sales, Pricing, CS, Docs, Accountant, ...) | Admin |
| UM-03 | Phân quyền chi tiết | Gán permission cho từng role | Admin |
| UM-04 | Nhật ký hoạt động | Ghi log mọi thao tác trên hệ thống | Admin, Manager |
| UM-05 | Đổi mật khẩu | User tự đổi mật khẩu | Tất cả |
| UM-06 | Notification | Thông báo nội bộ (Pricing Request, Shipment status, ...) | Tất cả |

### 10.2. Ma trận phân quyền chi tiết

| Tính năng \ Role | Admin | Manager | Sales | Pricing | CS | Docs | Accountant |
|---|---|---|---|---|---|---|---|
| **Master Data** | CRUD | View | View | View | View | View | View |
| **Rate Cards** | CRUD | View | View | CRUD | — | — | — |
| **Pricing Request** | CRUD | View | Create+View | Process | View | — | — |
| **Quotation** | CRUD | View All | CRUD (own) | — | View | — | — |
| **Shipment** | CRUD | View All | View (own) | — | CRUD | View | View |
| **Trucking** | CRUD | View | View | — | CRUD | — | View |
| **Documents** | CRUD | View | View | — | CRU | CRUD | View |
| **Debit Note** | CRUD | View | View | — | Create | View | CRUD |
| **Credit Note** | CRUD | View | — | — | — | — | CRUD |
| **Reports** | All | All | Own | Pricing | Own | — | Financial |
| **Users** | CRUD | View | — | — | — | — | — |

> **CRUD** = Create, Read, Update, Delete  
> **CRU** = Create, Read, Update (không xóa)  
> **View** = Chỉ xem  
> **Own** = Chỉ xem của mình  
> **—** = Không truy cập

#### Database Tables sử dụng

| Table | Mô tả |
|---|---|
| `users` | Tài khoản nhân viên |
| `user_roles` | Gan nhieu role cho 1 user |
| `roles` | Vai trò (Admin, Sales, CS, ...) |
| `permissions` | Quyền hệ thống |
| `role_permissions` | Gán quyền cho vai trò |
| `activity_logs` | Nhật ký hoạt động |
| `notifications` | Thông báo nội bộ |

> 📌 Chi tiết cấu trúc từng table xem tại [Mục 11 — Thiết kế Database tổng hợp](#11-thiết-kế-database-tổng-hợp)

### 10.3. Quy tắc phan quyen (multi-role)

- User co the co nhieu role.
- Quyen thuc te cua user = hop (OR/UNION) tat ca permission tu cac role.
- Truong hop cung 1 permission co nhieu `scope` (own/department/all) thi ap dung scope rong nhat theo thu tu: `all` > `department` > `own`.
- He thong khong can mo hinh "deny" de don gian (muon chan thi bo permission khoi tat ca role).

### 10.4. Man hinh: Quan ly tai khoan (UM-01)

#### Man hinh danh sach user

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  QUAN LY USER                                              [+ Them moi]   │
├─────────────────────────────────────────────────────────────────────────────┤
│  Tim: [____________]  Phong ban: [Tat ca ▼]  Role: [Tat ca ▼]   [Tim]      │
├────┬──────────────┬─────────────────────┬───────────────┬────────┬─────────┤
│STT │Username/Email │Ho ten               │Roles          │Status  │  ⚙️     │
├────┼──────────────┼─────────────────────┼───────────────┼────────┼─────────┤
│ 1  │lan.ntt        │Lan NTT              │Sales, CS      │Active  │✏️  🔒  │
│ 2  │hoa.cs         │Hoa NTT              │CS             │Active  │✏️  🔒  │
│ 3  │admin          │System Admin         │Admin          │Active  │✏️  🔒  │
├────┴──────────────┴─────────────────────┴───────────────┴────────┴─────────┤
│  Ghi chu: User co the co nhieu role.                                      │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Man hinh them/sua user

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  THEM / SUA USER                                                            │
├─────────────────────────────────────────────────────────────────────────────┤
│  Username:    [____________________] *                                      │
│  Email:       [____________________] *                                      │
│  Ho ten:      [____________________] *                                      │
│  Phone:       [____________________]                                        │
│  Phong ban:   [____________________]                                        │
│  Roles:       [ ] Admin   [ ] Manager   [ ] Sales   [ ] Pricing              │
│              [ ] CS      [ ] Docs      [ ] Accountant                        │
│  Trang thai:  [◉ Active  ○ Inactive]                                         │
│                                                                              │
│  Mat khau:    [***************]  [Dat lai mat khau]                          │
│                                                                              │
│                              [Huy]  [Luu]                                   │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 10.5. Man hinh: Quan ly vai tro (UM-02)

#### Danh sach role

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  QUAN LY ROLE                                              [+ Them role]  │
├─────────────────────────────────────────────────────────────────────────────┤
│  Tim: [____________]                                                     [Tim]│
├────┬───────────┬──────────────────────┬───────────────┬─────────────────────┤
│STT │Code       │Ten role              │Mo ta          │  ⚙️                 │
├────┼───────────┼──────────────────────┼───────────────┼─────────────────────┤
│ 1  │admin      │Admin                 │Toan quyen     │✏️  🔑 Phan quyen    │
│ 2  │sales      │Sales                 │Kinh doanh     │✏️  🔑 Phan quyen    │
│ 3  │cs         │CS                    │Dieu hanh      │✏️  🔑 Phan quyen    │
└────┴───────────┴──────────────────────┴───────────────┴─────────────────────┘
```

#### Gan permission cho role (UM-03)

- UI theo dang cay Module -> Action (create/read/update/delete) va cho phep set `scope`.
- Khi luu thay doi, ghi log vao `activity_logs`.

---

## 11. THIẾT KẾ DATABASE TỔNG HỢP

### 11.1. Danh sách tất cả Tables

| STT | Table Name | Module | Mô tả | Số cột |
|---|---|---|---|---|
| 1 | `countries` | Master Data | Danh mục quốc gia | 4 |
| 2 | `ports` | Master Data | Danh mục cảng | 7 |
| 3 | `container_types` | Master Data | Loại container | 7 |
| 4 | `charge_types` | Master Data | Danh mục phí | 9 |
| 5 | `currencies` | Master Data | Đồng tiền | 4 |
| 6 | `exchange_rates` | Master Data | Tỷ giá | 7 |
| 7 | `customers` | Master Data | Khách hàng | 19 |
| 8 | `carriers` | Master Data | Hãng tàu | 14 |
| 9 | `trucking_companies` | Master Data | Nhà xe | 10 |
| 10 | `overseas_agents` | Master Data | Đại lý nước ngoài | 13 |
| 11 | `rate_cards` | Pricing | Bảng giá cước | 18 |
| 12 | `pricing_requests` | Pricing | Yêu cầu báo giá | 16 |
| 13 | `quotations` | Quotation | Báo giá | 30 |
| 14 | `quotation_charges` | Quotation | Chi tiết phí local QT | 11 |
| 15 | `shipments` | Shipment | Lô hàng | 40 |
| 16 | `shipment_containers` | Shipment | Container theo shipment | 13 |
| 17 | `shipment_timeline` | Shipment | Lịch sử trạng thái | 7 |
| 18 | `trucking_assignments` | Trucking | Phân công xe | 17 |
| 19 | `shipment_documents` | Documentation | Chứng từ | 12 |
| 20 | `customs_declarations` | Documentation | Tờ khai hải quan | 13 |
| 21 | `debit_notes` | Accounting | Phiếu thu khách | 19 |
| 22 | `debit_note_items` | Accounting | Chi tiết phiếu thu | 10 |
| 23 | `credit_notes` | Accounting | Phiếu chi NCC | 16 |
| 24 | `credit_note_items` | Accounting | Chi tiết phiếu chi | 6 |
| 25 | `users` | User Mgmt | Tài khoản | 12 |
| 26 | `roles` | User Mgmt | Vai trò | 4 |
| 27 | `user_roles` | User Mgmt | Gan nhieu role cho 1 user | 4 |
| 28 | `permissions` | User Mgmt | Quyền | 4 |
| 29 | `role_permissions` | User Mgmt | Gán quyền | 3 |
| 30 | `activity_logs` | User Mgmt | Nhật ký | 10 |
| 31 | `notifications` | User Mgmt | Thông báo | 9 |

> **Tổng: 31 tables**

---

### 11.2. Chi tiết cấu trúc từng Table

#### 11.2.1. MASTER DATA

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
| created_at | TIMESTAMP | NO | Ngày tạo |
| updated_at | TIMESTAMP | YES | Ngày cập nhật |

---

**Table: `carriers`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã hãng tàu (MAERSK, MSC, ...) |
| name | VARCHAR(255) | NO | Tên đầy đủ |
| short_name | VARCHAR(50) | YES | Tên viết tắt |
| carrier_type | ENUM | NO | 'ocean', 'air', 'road', 'rail' |
| scac_code | VARCHAR(10) | YES | Mã SCAC (Standard Carrier Alpha Code) |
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

**Table: `trucking_companies`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã nhà xe |
| company_name | VARCHAR(255) | NO | Tên công ty vận tải |
| contact_person | VARCHAR(100) | YES | Người liên hệ |
| phone | VARCHAR(50) | NO | SĐT |
| email | VARCHAR(100) | YES | Email |
| address | TEXT | YES | Địa chỉ |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'active', 'inactive' |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `overseas_agents`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã đại lý |
| company_name | VARCHAR(255) | NO | Tên đại lý |
| country_id | INT FK | NO | FK → countries.id |
| city | VARCHAR(100) | YES | Thành phố |
| address | TEXT | YES | Địa chỉ |
| contact_person | VARCHAR(100) | YES | Người liên hệ |
| phone | VARCHAR(50) | YES | SĐT |
| email | VARCHAR(100) | NO | Email |
| network | VARCHAR(100) | YES | Thuộc network nào |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'active', 'inactive' |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

#### 11.2.2. PRICING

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

#### 11.2.3. QUOTATION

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

#### 11.2.4. SHIPMENT

**Table: `shipments`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | Mã shipment (SHP-2026-00089) |
| quotation_id | BIGINT FK | YES | FK → quotations.id |
| shipment_type | ENUM | NO | 'export', 'import' |
| service_type | ENUM | NO | 'fcl', 'lcl', 'air' |
| customer_id | BIGINT FK | NO | FK → customers.id (KH chính) |
| shipper_id | BIGINT FK | NO | FK → customers.id |
| consignee_id | BIGINT FK | NO | FK → customers.id |
| notify_party | VARCHAR(255) | YES | Tên notify party |
| agent_id | BIGINT FK | YES | FK → overseas_agents.id |
| sales_id | INT FK | YES | FK → users.id (Sales phụ trách) |
| incoterms | VARCHAR(10) | YES | FOB, CIF, DDP, ... |
| pol_id | BIGINT FK | NO | FK → ports.id |
| pod_id | BIGINT FK | NO | FK → ports.id |
| place_of_receipt | VARCHAR(200) | YES | Nơi nhận hàng |
| place_of_delivery | VARCHAR(200) | YES | Nơi giao hàng |
| commodity | VARCHAR(255) | YES | Mô tả hàng hóa |
| hs_code | VARCHAR(20) | YES | Mã HS |
| gross_weight_kg | DECIMAL(12,2) | YES | Trọng lượng tổng (KGS) |
| volume_cbm | DECIMAL(10,3) | YES | Thể tích (CBM) |
| package_qty | INT | YES | Số kiện |
| package_type | VARCHAR(50) | YES | Loại kiện (Cartons, Pallets, ...) |
| carrier_id | BIGINT FK | YES | FK → carriers.id |
| vessel_name | VARCHAR(100) | YES | Tên tàu |
| voyage_no | VARCHAR(50) | YES | Số chuyến |
| etd | DATE | YES | Estimated Time of Departure |
| eta | DATE | YES | Estimated Time of Arrival |
| atd | DATE | YES | Actual Time of Departure |
| ata | DATE | YES | Actual Time of Arrival |
| mbl_no | VARCHAR(50) | YES | Số MBL |
| hbl_no | VARCHAR(50) | YES | Số HBL |
| booking_no | VARCHAR(50) | YES | Số booking |
| freight_terms | ENUM | YES | 'prepaid', 'collect' |
| bl_type | ENUM | YES | 'original', 'surrendered', 'seaway_bill' |
| si_cutoff | DATETIME | YES | Hạn gửi SI |
| vgm_cutoff | DATETIME | YES | Hạn gửi VGM |
| cargo_closing | DATETIME | YES | Hạn đóng hàng |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'draft','booking','confirmed','in_transit','arrived','customs','delivered','closed','cancelled' |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `shipment_containers`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| shipment_id | BIGINT FK | NO | FK → shipments.id |
| container_no | VARCHAR(20) | YES | Mã container (MSKU1234567) |
| seal_no | VARCHAR(20) | YES | Mã seal |
| container_type_id | INT FK | NO | FK → container_types.id |
| gross_weight_kg | DECIMAL(10,2) | YES | Trọng lượng |
| tare_weight_kg | DECIMAL(10,2) | YES | Trọng lượng vỏ |
| vgm_weight_kg | DECIMAL(10,2) | YES | VGM |
| volume_cbm | DECIMAL(8,3) | YES | Thể tích |
| package_qty | INT | YES | Số kiện trong cont |
| status | ENUM | YES | 'empty_pickup','loading','gate_in','on_board','discharged','delivered','returned' |
| note | TEXT | YES | Ghi chú |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `shipment_timeline`** (Lịch sử trạng thái)

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| shipment_id | BIGINT FK | NO | FK → shipments.id |
| status | VARCHAR(30) | NO | Trạng thái |
| description | TEXT | YES | Mô tả chi tiết |
| event_date | DATETIME | NO | Ngày sự kiện |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |

---

#### 11.2.5. TRUCKING

**Table: `trucking_assignments`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| shipment_id | BIGINT FK | NO | FK → shipments.id |
| container_id | BIGINT FK | NO | FK → shipment_containers.id |
| trucking_company_id | BIGINT FK | NO | FK → trucking_companies.id |
| driver_name | VARCHAR(100) | NO | Tên tài xế |
| driver_phone | VARCHAR(20) | NO | SĐT tài xế |
| vehicle_plate | VARCHAR(20) | YES | Biển số xe |
| pickup_location | VARCHAR(255) | NO | Điểm lấy hàng |
| pickup_date | DATE | NO | Ngày lấy hàng |
| delivery_location | VARCHAR(255) | YES | Điểm trả hàng |
| delivery_date | DATE | YES | Ngày giao |
| cost | DECIMAL(15,2) | YES | Chi phí trucking |
| cost_currency | VARCHAR(3) | YES | VND / USD |
| status | ENUM | NO | 'pending', 'picking_up', 'in_transit', 'delivered', 'cancelled' |
| note | TEXT | YES | Ghi chú |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

#### 11.2.6. DOCUMENTATION

**Table: `shipment_documents`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| shipment_id | BIGINT FK | NO | FK → shipments.id |
| document_type | ENUM | NO | 'mbl','hbl','invoice','packing_list','co','customs_dec','do','arrival_notice','pre_alert','si','other' |
| document_no | VARCHAR(50) | YES | Số chứng từ |
| issue_date | DATE | YES | Ngày phát hành |
| file_path | VARCHAR(500) | YES | Đường dẫn file upload |
| file_name | VARCHAR(255) | YES | Tên file |
| note | TEXT | YES | Ghi chú |
| status | ENUM | NO | 'pending', 'received', 'issued', 'sent', 'cleared' |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `customs_declarations`** (Chi tiết tờ khai hải quan)

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| shipment_id | BIGINT FK | NO | FK → shipments.id |
| declaration_no | VARCHAR(30) | YES | Số tờ khai |
| declaration_date | DATE | YES | Ngày đăng ký |
| declaration_type | ENUM | NO | 'export', 'import' |
| customs_office | VARCHAR(100) | YES | Chi cục hải quan |
| channel | ENUM | YES | 'green', 'yellow', 'red' |
| tax_amount | DECIMAL(15,2) | YES | Tiền thuế |
| tax_currency | VARCHAR(3) | YES | VND |
| clearance_date | DATE | YES | Ngày thông quan |
| status | ENUM | NO | 'draft', 'registered', 'checking', 'cleared', 'cancelled' |
| note | TEXT | YES | Ghi chú |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

#### 11.2.7. ACCOUNTING

**Table: `debit_notes`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(30) | NO | Mã DN (DN-2026-00089-01) |
| shipment_id | BIGINT FK | NO | FK → shipments.id |
| customer_id | BIGINT FK | NO | FK → customers.id |
| bl_no | VARCHAR(50) | YES | Số B/L |
| issue_date | DATE | NO | Ngày lập |
| due_date | DATE | YES | Ngày đến hạn thanh toán |
| total_usd | DECIMAL(15,2) | YES | Tổng USD |
| total_vnd | DECIMAL(18,0) | YES | Tổng VND |
| exchange_rate | DECIMAL(15,4) | YES | Tỷ giá áp dụng |
| payment_status | ENUM | NO | 'unpaid', 'partial', 'paid' |
| paid_amount_usd | DECIMAL(15,2) | YES | Đã thu USD |
| paid_amount_vnd | DECIMAL(18,0) | YES | Đã thu VND |
| payment_date | DATE | YES | Ngày thu tiền |
| vat_invoice_no | VARCHAR(30) | YES | Số hóa đơn VAT |
| vat_invoice_date | DATE | YES | Ngày xuất VAT |
| bank_account | VARCHAR(50) | YES | TK ngân hàng |
| note | TEXT | YES | Ghi chú |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `debit_note_items`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| debit_note_id | BIGINT FK | NO | FK → debit_notes.id |
| charge_type_id | INT FK | YES | FK → charge_types.id |
| description | VARCHAR(200) | NO | Mô tả chi phí |
| unit_price | DECIMAL(12,2) | NO | Đơn giá |
| unit | VARCHAR(20) | NO | Đơn vị |
| quantity | INT | NO | Số lượng |
| currency | VARCHAR(3) | NO | USD / VND |
| amount | DECIMAL(15,2) | NO | Thành tiền |
| sort_order | INT | YES | Thứ tự |

---

**Table: `credit_notes`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| code | VARCHAR(30) | NO | Mã CN |
| shipment_id | BIGINT FK | NO | FK → shipments.id |
| vendor_type | ENUM | NO | 'carrier', 'trucking', 'agent', 'customs_broker', 'port', 'other' |
| vendor_id | BIGINT | YES | ID nhà cung cấp (tùy type) |
| vendor_name | VARCHAR(200) | NO | Tên nhà cung cấp |
| vendor_invoice_no | VARCHAR(50) | YES | Số HĐ nhà cung cấp |
| issue_date | DATE | NO | Ngày lập |
| total_usd | DECIMAL(15,2) | YES | Tổng USD |
| total_vnd | DECIMAL(18,0) | YES | Tổng VND |
| payment_status | ENUM | NO | 'unpaid', 'partial', 'paid' |
| paid_date | DATE | YES | Ngày thanh toán |
| note | TEXT | YES | Ghi chú |
| created_by | INT FK | NO | FK → users.id |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `credit_note_items`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| credit_note_id | BIGINT FK | NO | FK → credit_notes.id |
| description | VARCHAR(200) | NO | Mô tả chi phí |
| amount | DECIMAL(15,2) | NO | Số tiền |
| currency | VARCHAR(3) | NO | USD / VND |
| sort_order | INT | YES | Thứ tự |

---

#### 11.2.8. USER MANAGEMENT

**Table: `users`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| username | VARCHAR(50) | NO | Tên đăng nhập (unique) |
| email | VARCHAR(100) | NO | Email (unique) |
| password_hash | VARCHAR(255) | NO | Mật khẩu đã hash |
| full_name | VARCHAR(100) | NO | Họ tên |
| phone | VARCHAR(20) | YES | SĐT |
| role_id | INT FK | YES | (Optional) Primary role (tham khao/hien thi); roles thuc te xem `user_roles` |
| department | VARCHAR(50) | YES | Phòng ban |
| status | ENUM | NO | 'active', 'inactive' |
| last_login | TIMESTAMP | YES | Lần đăng nhập cuối |
| created_at | TIMESTAMP | NO | |
| updated_at | TIMESTAMP | YES | |

---

**Table: `roles`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| code | VARCHAR(20) | NO | admin, manager, sales, pricing, cs, docs, accountant |
| name | VARCHAR(50) | NO | Tên vai trò |
| description | TEXT | YES | Mô tả |

---

**Table: `user_roles`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| user_id | INT FK | NO | FK → users.id |
| role_id | INT FK | NO | FK → roles.id |
| assigned_by | INT FK | YES | FK → users.id (Admin gan role) |
| assigned_at | TIMESTAMP | NO | Thoi diem gan role |
| PK | (user_id, role_id) | | Composite PK |

---

**Table: `permissions`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | INT PK | NO | Auto increment |
| module | VARCHAR(50) | NO | master_data, pricing, quotation, shipment, ... |
| action | VARCHAR(20) | NO | create, read, update, delete |
| description | VARCHAR(200) | YES | Mô tả |

---

**Table: `role_permissions`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| role_id | INT FK | NO | FK → roles.id |
| permission_id | INT FK | NO | FK → permissions.id |
| scope | ENUM | YES | 'all', 'own', 'department' |
| PK | (role_id, permission_id) | | Composite PK |

---

**Table: `activity_logs`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| user_id | INT FK | NO | FK → users.id |
| action | VARCHAR(50) | NO | create, update, delete, login, export, ... |
| module | VARCHAR(50) | NO | Module liên quan |
| record_id | BIGINT | YES | ID bản ghi |
| record_type | VARCHAR(50) | YES | Loại bản ghi |
| old_values | JSON | YES | Giá trị cũ |
| new_values | JSON | YES | Giá trị mới |
| ip_address | VARCHAR(45) | YES | IP |
| created_at | TIMESTAMP | NO | |

---

**Table: `notifications`**

| Cột | Kiểu | Null | Mô tả |
|---|---|---|---|
| id | BIGINT PK | NO | Auto increment |
| user_id | INT FK | NO | FK → users.id (người nhận) |
| title | VARCHAR(200) | NO | Tiêu đề |
| message | TEXT | NO | Nội dung |
| type | VARCHAR(30) | YES | pricing_request, shipment_update, payment, ... |
| reference_id | BIGINT | YES | ID liên quan |
| reference_type | VARCHAR(50) | YES | Loại liên quan |
| is_read | BOOLEAN | NO | Đã đọc chưa |
| created_at | TIMESTAMP | NO | |

---

### 11.3. Sơ đồ quan hệ chính (ERD tóm tắt)

```
countries ──(1:N)──▶ ports
          ──(1:N)──▶ customers
          ──(1:N)──▶ carriers
          ──(1:N)──▶ overseas_agents

ports ──(N:1)──▶ rate_cards.pol_id
      ──(N:1)──▶ rate_cards.pod_id
      ──(N:1)──▶ quotations.pol_id / pod_id
      ──(N:1)──▶ shipments.pol_id / pod_id

carriers ──(1:N)──▶ rate_cards
         ──(1:N)──▶ quotations
         ──(1:N)──▶ shipments

container_types ──(1:N)──▶ rate_cards
                ──(1:N)──▶ quotations
                ──(1:N)──▶ shipment_containers

customers ──(1:N)──▶ quotations
          ──(1:N)──▶ shipments (shipper / consignee / customer)
          ──(1:N)──▶ debit_notes

rate_cards ──(1:N)──▶ quotations
           ──(1:1)──▶ pricing_requests.rate_card_id

quotations ──(1:1)──▶ shipments
           ──(1:N)──▶ quotation_charges

shipments ──(1:N)──▶ shipment_containers ──(1:1)──▶ trucking_assignments
          ──(1:N)──▶ shipment_documents
          ──(1:N)──▶ shipment_timeline
          ──(1:N)──▶ customs_declarations
          ──(1:N)──▶ debit_notes ──(1:N)──▶ debit_note_items
          ──(1:N)──▶ credit_notes ──(1:N)──▶ credit_note_items

users ──(N:M)──▶ roles (via user_roles)
roles ──(N:M)──▶ permissions (via role_permissions)
      ──(1:N)──▶ activity_logs
      ──(1:N)──▶ notifications
      ──(1:N)──▶ pricing_requests (requested_by / assigned_to)
      ──(1:N)──▶ quotations (created_by)
      ──(1:N)──▶ shipments (created_by)
```

---

## 12. TIMELINE & BÁO GIÁ DỰ ÁN

### 12.1. Phân chia giai đoạn

| Phase | Giai đoạn | Thời gian | Nội dung |
|---|---|---|---|
| **Phase 0** | Phân tích & Thiết kế | 2 tuần | Hoàn thiện SRS, ERD, UI/UX mockup, duyệt |
| **Phase 1** | Nền tảng | 3 tuần | Auth, User, Role, Master Data, Database setup |
| **Phase 2** | Pricing + Quotation | 3 tuần | Bảng giá, Pricing Request, Tạo QT, xuất PDF |
| **Phase 3** | Shipment + Trucking | 4 tuần | CRUD Shipment, Booking, Container, Trucking, Timeline |
| **Phase 4** | Documentation | 2 tuần | Upload chứng từ, HBL, D/O, Tờ khai HQ, Pre-alert |
| **Phase 5** | Accounting | 3 tuần | Debit/Credit Note, P/L, Công nợ, VAT |
| **Phase 6** | Reports + Dashboard | 2 tuần | Dashboard, các báo cáo, biểu đồ |
| **Phase 7** | Testing & UAT | 2 tuần | Testing toàn bộ, fix bug, UAT với user |
| **Phase 8** | Deploy & Training | 1 tuần | Deploy production, hướng dẫn sử dụng |
| | **TỔNG** | **22 tuần (~5.5 tháng)** | |

### 12.2. Chi tiết effort theo module

| Module | Tính năng | Frontend (ngày) | Backend (ngày) | Test (ngày) | Tổng (ngày) |
|---|---|---|---|---|---|
| **Auth & Users** | UM-01 → UM-06 | 5 | 5 | 2 | 12 |
| **Master Data** | MD-01 → MD-11 | 8 | 6 | 3 | 17 |
| **Pricing** | PR-01 → PR-06 | 6 | 7 | 3 | 16 |
| **Quotation** | QT-01 → QT-08 | 8 | 8 | 3 | 19 |
| **Shipment** | SH-01 → SH-08 | 10 | 12 | 4 | 26 |
| **Trucking** | TR-01 → TR-05 | 4 | 4 | 2 | 10 |
| **Documentation** | DC-01 → DC-08 | 6 | 5 | 2 | 13 |
| **Accounting** | AC-01 → AC-08 | 8 | 10 | 3 | 21 |
| **Reports** | RP-01 → RP-08 | 7 | 5 | 2 | 14 |
| **Infra & DevOps** | Setup, deploy, CI/CD | 3 | 5 | — | 8 |
| | **TỔNG** | **65 ngày** | **67 ngày** | **24 ngày** | **156 ngày** |

### 12.3. Bảng báo giá tổng hợp

#### Phương án 1: Team in-house (tham khảo)

| Hạng mục | Số lượng | Đơn giá/tháng | Thời gian | Thành tiền |
|---|---|---|---|---|
| Project Manager | 1 | 25,000,000 ₫ | 5.5 tháng | 137,500,000 ₫ |
| Business Analyst | 1 | 20,000,000 ₫ | 2 tháng | 40,000,000 ₫ |
| UI/UX Designer | 1 | 18,000,000 ₫ | 2 tháng | 36,000,000 ₫ |
| Frontend Developer | 1 | 25,000,000 ₫ | 5 tháng | 125,000,000 ₫ |
| Backend Developer | 1 | 28,000,000 ₫ | 5 tháng | 140,000,000 ₫ |
| Tester (QA) | 1 | 15,000,000 ₫ | 3 tháng | 45,000,000 ₫ |
| DevOps / Infra | 1 | 25,000,000 ₫ | 1 tháng | 25,000,000 ₫ |
| **Nhân sự** | | | | **548,500,000 ₫** |
| | | | | |
| Server & Hosting (năm 1) | 1 | | 12 tháng | 24,000,000 ₫ |
| Domain & SSL | 1 | | 12 tháng | 2,000,000 ₫ |
| Phần mềm / license | 1 | | | 5,000,000 ₫ |
| **Hạ tầng** | | | | **31,000,000 ₫** |
| | | | | |
| **TỔNG PHƯƠNG ÁN 1** | | | | **579,500,000 ₫** |
| | | | | **~$23,200 USD** |

#### Phương án 2: Outsource trọn gói

| Hạng mục | Mô tả | Thành tiền |
|---|---|---|
| Phân tích & Thiết kế | SRS, ERD, UI/UX | 50,000,000 ₫ |
| Phase 1: Nền tảng | Auth, Master Data | 60,000,000 ₫ |
| Phase 2: Pricing + QT | Bảng giá, Báo giá | 80,000,000 ₫ |
| Phase 3: Shipment + Trucking | Lô hàng, Điều xe | 100,000,000 ₫ |
| Phase 4: Documentation | Chứng từ | 50,000,000 ₫ |
| Phase 5: Accounting | Tài chính | 80,000,000 ₫ |
| Phase 6: Reports | Dashboard, báo cáo | 40,000,000 ₫ |
| Phase 7-8: Test + Deploy | Testing, triển khai | 40,000,000 ₫ |
| Hạ tầng năm 1 | Server, domain | 30,000,000 ₫ |
| **TỔNG PHƯƠNG ÁN 2** | | **530,000,000 ₫** |
| | | **~$21,200 USD** |

#### Phương án 3: MVP (Minimum Viable Product) — Ưu tiên

> Chỉ làm các tính năng cốt lõi trước, bổ sung sau.

| Phase | Nội dung MVP | Thời gian | Thành tiền |
|---|---|---|---|
| MVP-1 | Auth + Master Data + Pricing + Quotation | 6 tuần | 120,000,000 ₫ |
| MVP-2 | Shipment + Trucking + Documents (cơ bản) | 6 tuần | 130,000,000 ₫ |
| MVP-3 | Accounting (Debit/Credit Note) + Dashboard | 4 tuần | 90,000,000 ₫ |
| | **TỔNG MVP** | **16 tuần (4 tháng)** | **340,000,000 ₫** |
| | | | **~$13,600 USD** |

### 12.4. Lộ trình triển khai khuyến nghị

```
┌─────────────────────────────────────────────────────────────────────┐
│                    LỘ TRÌNH TRIỂN KHAI                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  THÁNG 1-2: MVP-1                                                   │
│  ├─ ✅ Auth + Phân quyền                                           │
│  ├─ ✅ Master Data (KH, Hãng tàu, Cảng, Phí, ...)                 │
│  ├─ ✅ Bảng giá cước + Pricing Request                             │
│  └─ ✅ Tạo báo giá + Xuất PDF                                     │
│  → GO LIVE MVP-1 (Sales + Pricing bắt đầu dùng)                   │
│                                                                      │
│  THÁNG 3-4: MVP-2                                                   │
│  ├─ ✅ Shipment (tạo, booking, tracking)                           │
│  ├─ ✅ Trucking                                                     │
│  └─ ✅ Documents (upload, checklist)                                │
│  → GO LIVE MVP-2 (CS + Docs bắt đầu dùng)                        │
│                                                                      │
│  THÁNG 5: MVP-3                                                     │
│  ├─ ✅ Debit Note / Credit Note                                    │
│  ├─ ✅ Profit/Loss                                                  │
│  └─ ✅ Dashboard + Báo cáo cơ bản                                  │
│  → GO LIVE MVP-3 (Kế toán + Manager bắt đầu dùng)                │
│                                                                      │
│  THÁNG 6+: Nâng cấp                                                │
│  ├─ Báo cáo nâng cao                                                │
│  ├─ Tờ khai hải quan chi tiết                                       │
│  ├─ Công nợ nâng cao                                                │
│  ├─ Email notification                                               │
│  └─ Mobile responsive                                                │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 12.5. Tech Stack khuyến nghị

| Hạng mục | Công nghệ | Lý do |
|---|---|---|
| **Frontend** | React + TypeScript + Ant Design | Component phong phú, phù hợp admin |
| **Backend** | Node.js (NestJS) hoặc Python (Django/FastAPI) | Nhanh, dễ bảo trì |
| **Database** | PostgreSQL | Mạnh, hỗ trợ JSON, miễn phí |
| **Cache** | Redis | Session, cache giá cước |
| **File Storage** | S3 / MinIO | Lưu chứng từ upload |
| **PDF Export** | Puppeteer / WeasyPrint | Xuất báo giá PDF |
| **Auth** | JWT + Refresh Token | Bảo mật, stateless |
| **Deploy** | Docker + VPS / Cloud | Dễ triển khai, scale |

---

> **Ghi chú cuối:**  
> - Tài liệu này dựa trên bản mô tả nghiệp vụ và bản mô tả chứng từ đã được duyệt.  
> - Giá báo giá là **ước tính tham khảo**, có thể thay đổi tùy yêu cầu thực tế.  
> - Khuyến nghị triển khai theo **phương án MVP** để sớm đưa vào sử dụng và nhận phản hồi.  
> - Database 30 tables đã cover đầy đủ nghiệp vụ hiện tại, có thể mở rộng thêm.

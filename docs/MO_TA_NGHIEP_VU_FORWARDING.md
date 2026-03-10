# BẢN MÔ TẢ NGHIỆP VỤ CÔNG TY FORWARDING (FWD)

> **Phiên bản:** 1.0  
> **Ngày tạo:** 10/03/2026  
> **Loại hình công ty:** Freight Forwarder (Đại lý giao nhận vận tải quốc tế)

---

## MỤC LỤC

1. [Tổng quan mô hình kinh doanh](#1-tổng-quan-mô-hình-kinh-doanh)
2. [Các đối tượng liên quan (Stakeholders)](#2-các-đối-tượng-liên-quan)
3. [Quy trình nghiệp vụ chính](#3-quy-trình-nghiệp-vụ-chính)
4. [Nghiệp vụ từng phòng ban / bộ phận](#4-nghiệp-vụ-từng-phòng-ban)
5. [Quy trình Trucking & Điều xe](#5-quy-trình-trucking--điều-xe)
6. [Quản lý chứng từ](#6-quản-lý-chứng-từ)
7. [Yêu cầu phần mềm](#7-yêu-cầu-phần-mềm)

---

## 1. TỔNG QUAN MÔ HÌNH KINH DOANH

### 1.1. Công ty là gì?

Công ty hoạt động với vai trò **Freight Forwarder (FWD)** — là đơn vị trung gian tổ chức, điều phối vận chuyển hàng hóa quốc tế cho khách hàng (Shipper / Consignee).

**Công ty KHÔNG sở hữu tàu/máy bay** — mà mua cước vận chuyển từ các hãng tàu (Carrier) rồi bán lại cho khách hàng, đồng thời cung cấp các dịch vụ logistics đi kèm.

### 1.2. Mối quan hệ giữa FWD và các bên liên quan

```
Shipper (Chủ hàng) ──thuê──▶ FWD (Công ty) ──booking──▶ Carrier (Hãng tàu)
                                    │
                                    ├──▶ Trucking (Nhà xe)
                                    ├──▶ Hải quan (Customs Broker)
                                    ├──▶ Kho bãi / Cảng / Depot
                                    └──▶ Đại lý nước ngoài (Overseas Agent)
```

### 1.3. Đơn vị nghiệp vụ cơ bản

| Khái niệm | Giải thích |
|---|---|
| **Shipment (Lô hàng)** | Đơn vị quản lý chính — mỗi lần vận chuyển = 1 Shipment |
| **Quotation (Báo giá)** | Mỗi lần báo giá = gắn với 1 Shipment cụ thể |
| **D/O (Delivery Order)** | Mỗi lô hàng / Shipment = 1 D/O |
| **B/L (Bill of Lading)** | Vận đơn — chứng từ vận tải chính |

> ⚠️ **Lưu ý quan trọng:**  
> - Mỗi lần báo giá (Quotation) = tương ứng 1 Shipment.  
> - Mỗi Shipment = 1 D/O (Delivery Order).  
> - Sales báo giá bằng cách **tải file báo giá về và gửi qua email** cho khách.  
> - Khách hàng **KHÔNG truy cập trực tiếp** vào phần mềm.

---

## 2. CÁC ĐỐI TƯỢNG LIÊN QUAN

### 2.1. Shipper (Chủ hàng / Người xuất khẩu) — KHÁCH HÀNG

| Vai trò | Chi tiết |
|---|---|
| **Quan hệ với FWD** | Khách hàng — thuê FWD tổ chức vận chuyển |
| **Shipper cung cấp** | Thông tin hàng hóa, Invoice, Packing List, thời gian giao hàng, điều kiện Incoterms |
| **FWD làm cho Shipper** | Booking tàu, chuẩn bị chứng từ, khai hải quan, tư vấn tuyến, theo dõi lô hàng |
| **Tương tác phần mềm** | ❌ KHÔNG — mọi trao đổi qua email / điện thoại |

### 2.2. Consignee (Người nhận hàng)

| Vai trò | Chi tiết |
|---|---|
| **Quan hệ với FWD** | Hỗ trợ giao nhận tại đầu nhập |
| **FWD ở đầu nhập** | Thông báo hàng đến (Arrival Notice), làm thủ tục hải quan NK, sắp xếp giao hàng |
| **Áp dụng khi** | Hàng DDP / DAP / Door Delivery — FWD làm việc trực tiếp với Consignee |
| **Tương tác phần mềm** | ❌ KHÔNG |

### 2.3. Carrier (Hãng tàu / Hãng vận tải)

| Vai trò | Chi tiết |
|---|---|
| **Quan hệ với FWD** | Đối tác vận tải |
| **Loại Carrier** | Hãng tàu container, hãng hàng không, vận tải đường bộ / đường sắt |
| **FWD → Carrier** | Booking chỗ, lấy container, thanh toán cước |
| **Carrier → FWD** | Cung cấp chỗ tàu, phát hành B/L (Bill of Lading) |
| **Mô hình giá** | FWD mua cước sỉ → bán lại cho Shipper (ăn chênh lệch) |

### 2.4. Hải quan (Customs)

| Vai trò | Chi tiết |
|---|---|
| **Quan hệ với FWD** | Tuân thủ pháp lý |
| **FWD thực hiện** | Khai báo tờ khai XNK, nộp thuế, kiểm tra chứng từ |
| **Hải quan thực hiện** | Kiểm tra hàng hóa, thông quan |

### 2.5. Kho bãi / Depot / Cảng

| Vai trò | Chi tiết |
|---|---|
| **Quan hệ với FWD** | Điều phối logistics |
| **Kho (Warehouse)** | Lưu hàng, đóng pallet, đóng container |
| **Depot** | Lấy container rỗng, trả container |
| **Cảng / ICD** | Hạ container, làm thủ tục xuất nhập |

> ⚠️ **Lưu ý:** Công ty **KHÔNG phải NVOCC** → không quản lý mượn/trả container. Chỉ cần biết nhà xe nào lấy cont nào, ở đâu, khi nào.

### 2.6. Nhà xe / Trucking (Vận tải nội địa)

| Vai trò | Chi tiết |
|---|---|
| **Quan hệ với FWD** | FWD thuê dịch vụ vận chuyển |
| **Công việc** | Kéo container, giao hàng door, vận chuyển kho → cảng |
| **Thông tin cần quản lý** | Số container, tên nhà xe, SĐT tài xế, điểm lấy hàng, ngày lấy |

### 2.7. Đại lý nước ngoài (Overseas Agent)

| Vai trò | Chi tiết |
|---|---|
| **Quan hệ với FWD** | Hợp tác quốc tế (network đại lý toàn cầu) |
| **FWD Việt Nam gửi** | Pre-alert, chứng từ |
| **Agent nước ngoài** | Xử lý hàng nhập tại nước đến |

---

## 3. QUY TRÌNH NGHIỆP VỤ CHÍNH

### 3.1. Quy trình tổng quan 1 Shipment (Xuất khẩu — FCL)

```
┌─────────────────────────────────────────────────────────────────┐
│                    QUY TRÌNH 1 SHIPMENT                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ① SALES BÁO GIÁ (Quotation)                                  │
│  │  └─ Chọn tuyến trên hệ thống → Hệ thống tra giá           │
│  │  └─ Chưa có giá? → Gửi Pricing Request → Pricing cập nhật │
│  │  └─ Thêm phí Local Services (THC, trucking, customs, ...)  │
│  │  └─ Tạo Quotation → Tải file → Gửi email cho khách        │
│  ▼                                                              │
│  ② KHÁCH ĐỒNG Ý → CHUYỂN CHO CS TẠO SHIPMENT                 │
│  │  └─ Phòng CS nhập thông tin: Shipper, Consignee, hàng hóa, │
│  │     Incoterms, POL, POD, ETD, ETA                           │
│  ▼                                                              │
│  ③ BOOKING TÀU                                                  │
│  │  └─ Gửi Booking Request → Carrier                           │
│  │  └─ Nhận Booking Confirmation                                │
│  ▼                                                              │
│  ④ ĐIỀU XE (TRUCKING)                                           │
│  │  └─ Liên hệ nhà xe                                          │
│  │  └─ Ghi nhận: Số cont, Nhà xe, SĐT tài xế,                │
│  │     Điểm lấy hàng, Ngày lấy hàng                           │
│  ▼                                                              │
│  ⑤ LẤY HÀNG & ĐÓNG CONT                                       │
│  │  └─ Xe đến kho Shipper lấy hàng                             │
│  │  └─ Đóng hàng vào container                                  │
│  ▼                                                              │
│  ⑥ HẠ CONT TẠI CẢNG                                            │
│  │  └─ Xe kéo cont ra cảng                                      │
│  │  └─ Làm thủ tục hạ bãi                                      │
│  ▼                                                              │
│  ⑦ KHAI HẢI QUAN                                                │
│  │  └─ Khai tờ khai xuất khẩu                                  │
│  │  └─ Nộp thuế (nếu có)                                       │
│  │  └─ Thông quan                                               │
│  ▼                                                              │
│  ⑧ TÀU CHẠY (Vessel Departure)                                  │
│  │  └─ Theo dõi ETD / ETA                                      │
│  ▼                                                              │
│  ⑨ GỬI CHỨNG TỪ CHO ĐẠI LÝ NƯỚC NGOÀI                        │
│  │  └─ Pre-alert                                                │
│  │  └─ B/L, Invoice, Packing List                               │
│  ▼                                                              │
│  ⑩ HÀNG ĐẾN — ĐẠI LÝ XỬ LÝ NHẬP KHẨU                        │
│  │  └─ Thông báo Consignee                                     │
│  │  └─ Thủ tục hải quan nhập                                   │
│  │  └─ Giao hàng                                                │
│  ▼                                                              │
│  ⑪ ĐÓNG SHIPMENT                                                │
│     └─ Đối soát chi phí                                         │
│     └─ Xuất hóa đơn                                            │
│     └─ Thu tiền                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2. Quy trình tổng quan 1 Shipment (Nhập khẩu)

```
① Nhận Pre-alert từ Agent nước ngoài
② Tạo Shipment (thông tin hàng, tàu, B/L)
③ Thông báo hàng đến (Arrival Notice) cho Consignee
④ Khai hải quan nhập khẩu
⑤ Thông quan
⑥ Điều xe lấy cont tại cảng
⑦ Giao hàng cho Consignee
⑧ Trả container rỗng tại Depot
⑨ Đối soát chi phí, xuất hóa đơn, thu tiền
```

---

## 4. NGHIỆP VỤ TỪNG PHÒNG BAN

### 4.1. Phòng Sales (Kinh doanh)

| STT | Nghiệp vụ | Chi tiết |
|---|---|---|
| 1 | Tiếp nhận yêu cầu | Nhận yêu cầu báo giá từ khách qua email / điện thoại |
| 2 | Chọn tuyến vận chuyển | Lên hệ thống → chọn tuyến (POL → POD) → hệ thống **tự động tra giá** |
| 3 | Xử lý khi chưa có giá | Nếu tuyến chưa có giá → Sales **gửi yêu cầu báo giá (Pricing Request)** cho bộ phận Pricing nội bộ |
| 4 | Chờ Pricing phản hồi | Bộ phận Pricing cung cấp giá lên hệ thống → hoàn tất yêu cầu → Sales tiếp tục |
| 5 | Thêm phí Local Services | Sales thêm các phí dịch vụ nội địa (local charges) vào báo giá: THC, trucking, customs, D/O fee, ... |
| 6 | Lập báo giá | Tạo Quotation hoàn chỉnh trên hệ thống (cước biển/air + local charges) |
| 7 | Gửi báo giá | **Tải file báo giá (PDF/Excel) → Gửi qua email cho khách** |
| 8 | Theo dõi | Follow up khách hàng, chốt giá |
| 9 | Chuyển giao | Khi khách đồng ý → chuyển thông tin cho bộ phận CS/Docs |

> ⚠️ **Đặc thù:**  
> - Sales **tải file báo giá về rồi gửi email** cho khách.  
> - Khách hàng **KHÔNG có tài khoản** trên phần mềm.  
> - Phần mềm chỉ phục vụ nội bộ công ty.

#### 📌 Quy trình báo giá chi tiết

```
┌─────────────────────────────────────────────────────────────────┐
│              QUY TRÌNH BÁO GIÁ (QUOTATION FLOW)                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ① SALES NHẬN YÊU CẦU TỪ KHÁCH                                │
│  │  └─ Khách gửi email / gọi điện yêu cầu báo giá             │
│  ▼                                                              │
│  ② SALES LÊN HỆ THỐNG CHỌN TUYẾN                              │
│  │  └─ Chọn POL (cảng xếp) → POD (cảng dỡ)                   │
│  │  └─ Chọn loại hàng: FCL / LCL / Air                        │
│  ▼                                                              │
│  ③ HỆ THỐNG TRA GIÁ TỰ ĐỘNG                                   │
│  │  ├─ ✅ CÓ GIÁ → Hiển thị bảng giá cước → Bước ⑤           │
│  │  └─ ❌ CHƯA CÓ GIÁ → Bước ④                               │
│  ▼                                                              │
│  ④ GỬI YÊU CẦU BÁO GIÁ (PRICING REQUEST)                     │
│  │  └─ Sales tạo Pricing Request trên hệ thống                │
│  │  └─ Bộ phận Pricing nhận yêu cầu                           │
│  │  └─ Pricing hỏi giá hãng tàu / Agent                       │
│  │  └─ Pricing cập nhật giá lên hệ thống                      │
│  │  └─ Hoàn tất yêu cầu → Thông báo Sales                     │
│  ▼                                                              │
│  ⑤ SALES THÊM PHÍ LOCAL SERVICES                               │
│  │  └─ THC (Terminal Handling Charge)                           │
│  │  └─ Phí trucking nội địa                                    │
│  │  └─ Phí khai hải quan                                       │
│  │  └─ D/O fee, Bill fee, Seal fee, ...                        │
│  │  └─ Các phụ phí khác                                        │
│  ▼                                                              │
│  ⑥ TẠO QUOTATION HOÀN CHỈNH                                   │
│  │  └─ Giá cước (từ Pricing) + Local charges (Sales thêm)     │
│  │  └─ Tổng giá = Cước biển/air + Phí local                   │
│  ▼                                                              │
│  ⑦ XUẤT FILE & GỬI KHÁCH                                       │
│  │  └─ Tải file PDF / Excel                                    │
│  │  └─ Gửi qua email cho khách                                 │
│  ▼                                                              │
│  ⑧ KHÁCH PHẢN HỒI                                              │
│     ├─ ✅ ĐỒNG Ý → Chuyển sang tạo Shipment (bộ phận CS)      │
│     ├─ 🔄 THƯƠNG LƯỢNG → Sales điều chỉnh giá                 │
│     └─ ❌ TỪ CHỐI → Lưu lịch sử                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.2. Phòng Pricing (Định giá cước)

| STT | Nghiệp vụ | Chi tiết |
|---|---|---|
| 1 | Nhận yêu cầu giá | Nhận Pricing Request từ Sales (khi tuyến chưa có giá trên hệ thống) |
| 2 | Hỏi giá hãng tàu / Agent | Liên hệ hãng tàu, Agent nước ngoài để lấy giá cước |
| 3 | Cập nhật giá lên hệ thống | Nhập giá cước theo tuyến (POL → POD), theo hãng tàu, loại container |
| 4 | Quản lý bảng giá | Duy trì, cập nhật bảng giá cước định kỳ (theo tuần / tháng / hợp đồng) |
| 5 | Hoàn tất yêu cầu | Đánh dấu hoàn tất Pricing Request → Thông báo Sales |
| 6 | Thương lượng giá | Đàm phán giá cước sỉ với Carrier để có giá cạnh tranh |

> ⚠️ **Đặc thù:**  
> - Pricing **chỉ quản lý giá cước vận chuyển chính** (cước biển / cước air).  
> - Các phí local services (THC, trucking, customs, ...) do **Sales tự thêm** khi lập báo giá.  
> - Giá cước được lưu theo: **Tuyến + Hãng tàu + Loại container + Thời hạn hiệu lực**.

### 4.3. Phòng CS (Customer Service / Chăm sóc khách hàng)

| STT | Nghiệp vụ | Chi tiết |
|---|---|---|
| 1 | Tạo Shipment | Nhận thông tin từ Sales khi khách đồng ý → nhập đầy đủ thông tin lô hàng |
| 2 | Booking tàu | Gửi Booking Request cho hãng tàu |
| 3 | Điều xe | Liên hệ nhà xe, ghi nhận thông tin trucking |
| 4 | Theo dõi hàng | Tracking container, cập nhật trạng thái |
| 5 | Phối hợp | Làm việc với cảng, kho, depot |
| 6 | Liên hệ Agent | Gửi Pre-alert, chứng từ cho đại lý nước ngoài |
| 7 | Chăm sóc khách hàng | Cập nhật tiến độ cho khách, xử lý phát sinh |

### 4.4. Phòng Docs (Chứng từ)

| STT | Nghiệp vụ | Chi tiết |
|---|---|---|
| 1 | Chuẩn bị chứng từ | B/L, Invoice, Packing List, C/O, ... |
| 2 | Kiểm tra chứng từ | Đối chiếu thông tin với Booking |
| 3 | Gửi chứng từ | Gửi cho khách, hãng tàu, agent |
| 4 | Khai hải quan | Lập tờ khai xuất/nhập khẩu |
| 5 | Theo dõi thông quan | Cập nhật trạng thái thông quan |

### 4.5. Phòng Kế toán

| STT | Nghiệp vụ | Chi tiết |
|---|---|---|
| 1 | Debit Note | Lập phiếu thu tiền từ khách |
| 2 | Credit Note | Ghi nhận chi phí phải trả (hãng tàu, nhà xe, ...) |
| 3 | Đối soát | So sánh doanh thu – chi phí từng Shipment |
| 4 | Xuất hóa đơn | Xuất VAT invoice cho khách |
| 5 | Thu/Chi tiền | Theo dõi công nợ khách hàng & nhà cung cấp |

---

## 5. QUY TRÌNH TRUCKING & ĐIỀU XE

### 5.1. Tổng quan

Đây là khâu **FWD thuê nhà xe** để vận chuyển container/hàng hóa nội địa.

> ⚠️ **Đặc thù công ty:**
> - **KHÔNG kiểm soát** chính xác xe ra vào (không nhập tay từng lượt xe).
> - Chỉ cần biết **thông tin cơ bản** để các bộ phận liên quan theo dõi.

### 5.2. Thông tin cần quản lý cho mỗi chuyến xe

| Trường thông tin | Mô tả | Bắt buộc |
|---|---|---|
| **Số Container** | Mã container (VD: MSKU1234567) | ✅ Có |
| **Nhà xe** | Tên công ty vận tải / chủ xe | ✅ Có |
| **SĐT tài xế** | Để liên hệ khi cần | ✅ Có |
| **Tên tài xế** | Họ tên người lái | Nên có |
| **Biển số xe** | Biển số đầu kéo / rơ moóc | Nên có |
| **Điểm lấy hàng** | Địa chỉ kho / nhà máy Shipper | ✅ Có |
| **Ngày lấy hàng** | Ngày dự kiến lấy | ✅ Có |
| **Điểm trả hàng** | Cảng / kho Consignee | Nên có |
| **Trạng thái** | Chờ lấy / Đang vận chuyển / Đã giao | ✅ Có |
| **Ghi chú** | Thông tin bổ sung | Tùy chọn |

### 5.3. Mục đích quản lý Trucking

```
┌──────────────────────────────────────────────────────────────┐
│  Bộ phận CS cần biết:                                        │
│  ├─ Lô hàng này đã có xe chưa?                              │
│  ├─ Nhà xe nào đang kéo cont?                               │
│  ├─ Lấy hàng kịp thời gian closing không?                   │
│  └─ Cần liên hệ ai? (SĐT tài xế)                           │
│                                                              │
│  Bộ phận Sales cần biết:                                     │
│  ├─ Hàng đã lấy chưa? (để thông báo khách)                  │
│  └─ Có vấn đề gì không?                                     │
│                                                              │
│  Bộ phận Kế toán cần biết:                                   │
│  ├─ Chi phí trucking mỗi chuyến                              │
│  └─ Nhà xe nào cần thanh toán                                │
└──────────────────────────────────────────────────────────────┘
```

### 5.4. Lưu ý nghiệp vụ Trucking

- **KHÔNG quản lý mượn/trả container** (chỉ dành cho NVOCC, công ty không phải NVOCC).
- **KHÔNG cần kiểm soát xe ra vào** chi tiết từng lượt.
- Chỉ cần ghi nhận **đủ thông tin** để bộ phận liên quan biết:
  - Lô hàng đó lấy hàng kịp không?
  - Cần liên hệ thì có thông tin để liên hệ.

---

## 6. QUẢN LÝ CHỨNG TỪ

### 6.1. Danh sách chứng từ chính

| Chứng từ | Viết tắt | Mô tả | Ai phát hành |
|---|---|---|---|
| Bill of Lading | B/L | Vận đơn đường biển | Hãng tàu |
| House Bill of Lading | HBL | Vận đơn do FWD phát hành | FWD |
| Booking Confirmation | BC | Xác nhận đặt chỗ tàu | Hãng tàu |
| Delivery Order | D/O | Lệnh giao hàng (1 Shipment = 1 D/O) | FWD / Hãng tàu |
| Commercial Invoice | CI | Hóa đơn thương mại | Shipper |
| Packing List | PL | Phiếu đóng gói | Shipper |
| Certificate of Origin | C/O | Giấy chứng nhận xuất xứ | Cơ quan chức năng |
| Tờ khai Hải quan | TKHQ | Tờ khai xuất/nhập khẩu | FWD / Customs Broker |
| Arrival Notice | AN | Thông báo hàng đến | FWD (đầu nhập) |
| Debit Note | DN | Phiếu yêu cầu thanh toán | FWD |
| Pre-alert | PA | Thông báo trước cho Agent | FWD |
| Quotation | QT | Báo giá | FWD (Sales) |

### 6.2. Luồng chứng từ

```
Shipper gửi:  Invoice + Packing List + Booking Info
      │
      ▼
FWD xử lý:   Booking → B/L → Tờ khai HQ → D/O
      │
      ▼
FWD gửi:     Pre-alert + Chứng từ → Agent nước ngoài
      │
      ▼
Agent xử lý: Arrival Notice → Hải quan NK → Giao hàng
```

---

## 7. YÊU CẦU PHẦN MỀM (Tóm tắt)

### 7.1. Nguyên tắc chung

| Nguyên tắc | Giải thích |
|---|---|
| **Phần mềm chỉ dùng nội bộ** | Khách hàng KHÔNG có tài khoản, không truy cập |
| **Đơn vị quản lý chính = Shipment** | Mọi thứ xoay quanh Shipment |
| **1 Quotation = 1 Shipment** | Mỗi báo giá tương ứng 1 lô hàng |
| **1 Shipment = 1 D/O** | Mỗi lô hàng có 1 lệnh giao hàng |
| **Báo giá = xuất file + gửi email** | Sales tải file về gửi email, không gửi qua phần mềm |

### 7.2. Các module cần có

```
┌─────────────────────────────────────────────────────────┐
│                    PHẦN MỀM FWD                          │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  📋 QUẢN LÝ DANH MỤC (Master Data)                      │
│  ├─ Khách hàng (Shipper / Consignee)                    │
│  ├─ Hãng tàu (Carrier)                                  │
│  ├─ Nhà xe (Trucking Company)                           │
│  ├─ Đại lý nước ngoài (Overseas Agent)                  │
│  ├─ Cảng (Port)                                          │
│  ├─ Kho / Depot                                          │
│  ├─ Loại hàng hóa / Container                           │
│  └─ Danh mục phí Local Services                         │
│                                                          │
│  💲 PRICING (Quản lý giá cước)                           │
│  ├─ Bảng giá cước theo tuyến (POL → POD)               │
│  ├─ Giá theo hãng tàu / loại container                  │
│  ├─ Thời hạn hiệu lực giá                               │
│  ├─ Nhận & xử lý Pricing Request từ Sales               │
│  └─ Lịch sử cập nhật giá                                │
│                                                          │
│  💰 BÁO GIÁ (Quotation)                                 │
│  ├─ Chọn tuyến → Hệ thống tra giá tự động              │
│  ├─ Gửi Pricing Request (nếu chưa có giá)              │
│  ├─ Thêm phí Local Services                             │
│  ├─ Tạo Quotation hoàn chỉnh (cước + local)            │
│  ├─ Xuất file báo giá (PDF/Excel)                       │
│  └─ Lịch sử báo giá                                     │
│                                                          │
│  📦 QUẢN LÝ SHIPMENT                                    │
│  ├─ Thông tin lô hàng (CS tạo khi khách đồng ý)        │
│  ├─ Booking tàu                                          │
│  ├─ Trạng thái shipment                                  │
│  ├─ Tracking & Timeline                                  │
│  └─ Chứng từ đính kèm                                   │
│                                                          │
│  🚛 TRUCKING (Điều xe)                                   │
│  ├─ Ghi nhận thông tin xe/tài xế                        │
│  ├─ Số container + Nhà xe + SĐT                        │
│  ├─ Điểm lấy hàng + Ngày lấy                           │
│  └─ Trạng thái vận chuyển                                │
│                                                          │
│  📄 CHỨNG TỪ (Documentation)                             │
│  ├─ B/L, HBL, D/O                                       │
│  ├─ Tờ khai hải quan                                     │
│  ├─ Invoice, Packing List                                │
│  └─ Pre-alert                                            │
│                                                          │
│  💵 TÀI CHÍNH (Accounting)                               │
│  ├─ Debit Note (Thu khách)                               │
│  ├─ Credit Note (Chi nhà cung cấp)                      │
│  ├─ Profit/Loss từng Shipment                            │
│  ├─ Công nợ khách hàng                                   │
│  └─ Công nợ nhà cung cấp                                │
│                                                          │
│  📊 BÁO CÁO (Reports)                                   │
│  ├─ Doanh thu theo tháng / khách hàng                   │
│  ├─ Lợi nhuận theo Shipment                              │
│  ├─ Số lượng Shipment theo tuyến                        │
│  └─ Công nợ tổng hợp                                    │
│                                                          │
│  👤 PHÂN QUYỀN (User Management)                         │
│  ├─ Quản lý tài khoản nhân viên                         │
│  ├─ Phân quyền theo phòng ban                           │
│  └─ Nhật ký hoạt động (Activity Log)                    │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 7.3. Mối liên kết dữ liệu

```
                     Bảng giá (Rate Card)
                         │
              ┌──(N:1)───┘ (tra giá theo tuyến)
              │
Quotation ──(1:1)──▶ Shipment ──(1:1)──▶ D/O
   │                     │
   │                     ├──(1:N)──▶ Container
   │                     │               │
   │                     │               └──(1:1)──▶ Trucking Info
   │                     │
   ├──(1:N)──▶ Local     ├──(1:N)──▶ Chứng từ (Documents)
   │          Charges    │
   │                     ├──(1:N)──▶ Chi phí (Costs)
   │                     │
   └──(N:1)──▶ Pricing   ├──(N:1)──▶ Khách hàng (Customer)
              Request    │
                         ├──(N:1)──▶ Hãng tàu (Carrier)
                         │
                         └──(N:1)──▶ Đại lý (Agent)
```

---

## PHỤ LỤC: BẢNG THUẬT NGỮ

| Thuật ngữ | Tiếng Việt | Giải thích |
|---|---|---|
| FWD / Forwarder | Đại lý giao nhận | Công ty trung gian tổ chức vận chuyển |
| Shipper | Chủ hàng | Người gửi hàng / xuất khẩu |
| Consignee | Người nhận hàng | Bên nhận hàng tại đầu đến |
| Carrier | Hãng vận tải | Hãng tàu, hãng bay |
| NVOCC | - | Non-Vessel Operating Common Carrier (hãng tàu không tàu) |
| B/L | Vận đơn | Bill of Lading — chứng từ vận tải chính |
| HBL | Vận đơn nhà | House B/L — do FWD phát hành |
| D/O | Lệnh giao hàng | Delivery Order |
| ETD | Ngày tàu chạy | Estimated Time of Departure |
| ETA | Ngày tàu đến | Estimated Time of Arrival |
| POL | Cảng xếp hàng | Port of Loading |
| POD | Cảng dỡ hàng | Port of Discharge |
| FCL | Hàng nguyên cont | Full Container Load |
| LCL | Hàng lẻ | Less than Container Load |
| Incoterms | Điều kiện giao hàng | FOB, CIF, DDP, DAP, ... |
| Pre-alert | Thông báo trước | Gửi cho Agent trước khi hàng đến |
| Depot | Bãi container | Nơi lấy/trả container rỗng |
| ICD | Cảng cạn | Inland Container Depot |
| Customs Broker | Đại lý hải quan | Người khai báo hải quan |
| Debit Note | Phiếu ghi nợ | Yêu cầu khách thanh toán |
| Credit Note | Phiếu ghi có | Ghi nhận chi phí phải trả |
| Pricing Request | Yêu cầu báo giá nội bộ | Sales gửi cho Pricing khi tuyến chưa có giá |
| Rate Card | Bảng giá cước | Bảng giá cước theo tuyến do Pricing quản lý |
| Local Charges | Phí dịch vụ nội địa | THC, trucking, customs fee, D/O fee, ... |
| THC | Phí xếp dỡ | Terminal Handling Charge |
| CS | Chăm sóc khách hàng | Customer Service (phòng điều hành shipment) |

---

> **Ghi chú cuối:**  
> Bản mô tả này được xây dựng dựa trên thực tế nghiệp vụ đã trao đổi.  
> Các phần về Trucking đã được điều chỉnh theo yêu cầu: **chỉ ghi nhận thông tin cơ bản** (số cont, nhà xe, SĐT, điểm lấy hàng, ngày) — **KHÔNG kiểm soát xe ra vào** chi tiết.  
> Module mượn/trả container **KHÔNG áp dụng** vì công ty là FWD, không phải NVOCC.

# MÔ TẢ CÁC LOẠI CHỨNG TỪ TRONG NGHIỆP VỤ FORWARDING

> **Phiên bản:** 1.0  
> **Ngày tạo:** 10/03/2026  
> **Tham chiếu:** Bản mô tả nghiệp vụ công ty Forwarding (FWD)

---

## MỤC LỤC

1. [Tổng quan hệ thống chứng từ](#1-tổng-quan-hệ-thống-chứng-từ)
2. [Chứng từ giai đoạn Báo giá](#2-chứng-từ-giai-đoạn-báo-giá)
3. [Chứng từ giai đoạn Booking](#3-chứng-từ-giai-đoạn-booking)
4. [Chứng từ vận tải](#4-chứng-từ-vận-tải)
5. [Chứng từ hải quan](#5-chứng-từ-hải-quan)
6. [Chứng từ thương mại (từ Shipper)](#6-chứng-từ-thương-mại)
7. [Chứng từ tài chính](#7-chứng-từ-tài-chính)
8. [Chứng từ giao nhận & trucking](#8-chứng-từ-giao-nhận--trucking)
9. [Chứng từ liên lạc nghiệp vụ](#9-chứng-từ-liên-lạc-nghiệp-vụ)
10. [Ma trận chứng từ theo giai đoạn Shipment](#10-ma-trận-chứng-từ-theo-giai-đoạn)

---

## 1. TỔNG QUAN HỆ THỐNG CHỨNG TỪ

### 1.1. Phân loại chứng từ

| Nhóm | Chứng từ | Viết tắt |
|---|---|---|
| **Báo giá** | Quotation | QT |
| **Booking** | Booking Request, Booking Confirmation | BR, BC |
| **Vận tải** | Master Bill of Lading, House Bill of Lading, Sea Waybill, Air Waybill | MBL, HBL, SWB, AWB |
| **Hải quan** | Tờ khai Hải quan, C/O, Phytosanitary Certificate, Fumigation Certificate | TKHQ, C/O, Phyto, FC |
| **Thương mại** | Commercial Invoice, Packing List | CI, PL |
| **Tài chính** | Debit Note, Credit Note, VAT Invoice | DN, CN, VAT |
| **Giao nhận** | Delivery Order, Arrival Notice, Container Load Plan | D/O, AN, CLP |
| **Liên lạc** | Pre-alert, Shipping Instruction | PA, SI |

### 1.2. Luồng chứng từ theo Shipment

```
┌────────────────────────────────────────────────────────────────────┐
│                  LUỒNG CHỨNG TỪ 1 SHIPMENT (XUẤT)                │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  BÁO GIÁ        Quotation (QT)                                   │
│       ▼                                                            │
│  BOOKING         Booking Request (BR) → Booking Confirmation (BC) │
│       ▼                                                            │
│  SHIPPER GỬI     Commercial Invoice (CI) + Packing List (PL)     │
│       ▼                                                            │
│  VẬN TẢI         Shipping Instruction (SI) → B/L (MBL + HBL)    │
│       ▼                                                            │
│  HẢI QUAN        Tờ khai HQ + C/O (nếu có)                       │
│       ▼                                                            │
│  GIAO NHẬN       D/O + Container Load Plan (CLP)                  │
│       ▼                                                            │
│  LIÊN LẠC        Pre-alert → Agent nước ngoài                    │
│       ▼                                                            │
│  TÀI CHÍNH       Debit Note → VAT Invoice                        │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## 2. CHỨNG TỪ GIAI ĐOẠN BÁO GIÁ

### 2.1. Quotation — Báo giá (QT)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | Sales |
| **Gửi cho** | Khách hàng (Shipper / Consignee) qua email |
| **Mục đích** | Báo giá vận chuyển cho khách, bao gồm cước + phí local |
| **Định dạng xuất** | PDF / Excel |

#### Các trường thông tin trên Quotation

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Số Quotation** | Mã báo giá (tự sinh theo quy tắc) | ✅ |
| 2 | **Ngày báo giá** | Ngày lập báo giá | ✅ |
| 3 | **Ngày hiệu lực** | Ngày hết hạn báo giá (validity) | ✅ |
| 4 | **Thông tin công ty FWD** | Tên, địa chỉ, MST, SĐT, email | ✅ |
| 5 | **Thông tin khách hàng** | Tên công ty, người liên hệ, SĐT, email | ✅ |
| 6 | **Tuyến vận chuyển** | POL → POD (cảng xếp → cảng dỡ) | ✅ |
| 7 | **Loại hàng** | FCL / LCL / Air | ✅ |
| 8 | **Loại container** | 20'DC, 40'DC, 40'HC, 20'RF, ... | ✅ (FCL) |
| 9 | **Hãng tàu / Airline** | Tên carrier dự kiến | Nên có |
| 10 | **Commodity** | Mô tả hàng hóa tổng quát | Nên có |
| 11 | **Incoterms** | FOB, CIF, DDP, DAP, EXW, ... | ✅ |
| 12 | **Transit time** | Thời gian vận chuyển dự kiến (ngày) | Nên có |
| | | | |
| | **— BẢNG GIÁ CƯỚC —** | | |
| 13 | **Ocean / Air Freight** | Cước vận chuyển chính (từ Pricing) | ✅ |
| 14 | **Đơn vị tính cước** | Per container / Per CBM / Per KG | ✅ |
| 15 | **Đồng tiền cước** | USD / VND / EUR | ✅ |
| | | | |
| | **— PHÍ LOCAL SERVICES —** | | |
| 16 | **THC** | Terminal Handling Charge (phí xếp dỡ tại cảng) | Tùy |
| 17 | **Phí Bill (B/L fee)** | Phí phát hành vận đơn | Tùy |
| 18 | **Phí Seal** | Phí seal container | Tùy |
| 19 | **D/O fee** | Phí lệnh giao hàng | Tùy |
| 20 | **Phí khai Hải quan** | Customs clearance fee | Tùy |
| 21 | **Phí Trucking** | Phí vận chuyển nội địa | Tùy |
| 22 | **CFS fee** | Phí kho CFS (hàng lẻ LCL) | Tùy |
| 23 | **AMS / ENS / AFR** | Phí khai báo trước (tùy thị trường đến) | Tùy |
| 24 | **Fumigation fee** | Phí hun trùng | Tùy |
| 25 | **Phí khác** | Các phụ phí khác | Tùy |
| | | | |
| 26 | **Tổng giá** | Cước + Tất cả phí local | ✅ |
| 27 | **Điều khoản thanh toán** | Prepaid / Collect / Thời hạn thanh toán | Nên có |
| 28 | **Ghi chú** | Điều kiện, lưu ý, free time, ... | Tùy |
| 29 | **Người lập** | Tên Sales phụ trách | ✅ |

> ⚠️ **Lưu ý:**  
> - Cước vận chuyển chính (Ocean/Air Freight) lấy từ **bảng giá Pricing**.  
> - Phí Local Services do **Sales tự thêm** từ danh mục phí.  
> - Quotation **không gửi trực tiếp** từ phần mềm — Sales tải file về gửi email.

---

## 3. CHỨNG TỪ GIAI ĐOẠN BOOKING

### 3.1. Booking Request — Yêu cầu đặt chỗ (BR)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | CS (Customer Service) |
| **Gửi cho** | Hãng tàu (Carrier) / Agent |
| **Mục đích** | Yêu cầu đặt chỗ trên tàu cho lô hàng |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Shipper** | Tên người gửi hàng | ✅ |
| 2 | **Consignee** | Tên người nhận hàng | ✅ |
| 3 | **Notify Party** | Bên được thông báo | Nên có |
| 4 | **POL** | Cảng xếp hàng (Port of Loading) | ✅ |
| 5 | **POD** | Cảng dỡ hàng (Port of Discharge) | ✅ |
| 6 | **Place of Delivery** | Nơi giao hàng cuối cùng | Tùy |
| 7 | **Commodity** | Mô tả hàng hóa | ✅ |
| 8 | **HS Code** | Mã HS hàng hóa | Nên có |
| 9 | **Gross Weight** | Trọng lượng tổng (KGS) | ✅ |
| 10 | **Volume / CBM** | Thể tích hàng (m³) | ✅ (LCL) |
| 11 | **Số lượng & loại container** | VD: 2x40'HC | ✅ (FCL) |
| 12 | **Hãng tàu yêu cầu** | Carrier mong muốn | ✅ |
| 13 | **Vessel / Voyage** | Tên tàu / chuyến (nếu biết) | Tùy |
| 14 | **ETD mong muốn** | Ngày tàu chạy mong muốn | ✅ |
| 15 | **Cargo closing date** | Ngày đóng hàng | Nên có |
| 16 | **Hàng nguy hiểm (DG)** | Có / Không — nếu có: UN No., Class, Packing Group | ✅ |
| 17 | **Nhiệt độ (RF)** | Nếu hàng lạnh: nhiệt độ yêu cầu | Tùy |
| 18 | **Ghi chú** | Yêu cầu đặc biệt | Tùy |

### 3.2. Booking Confirmation — Xác nhận đặt chỗ (BC)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | Hãng tàu (Carrier) |
| **Gửi cho** | FWD (CS) |
| **Mục đích** | Xác nhận đã có chỗ trên tàu |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Booking Number** | Mã booking do hãng tàu cấp | ✅ |
| 2 | **Vessel / Voyage** | Tên tàu / số chuyến | ✅ |
| 3 | **ETD** | Ngày tàu chạy dự kiến | ✅ |
| 4 | **ETA** | Ngày tàu đến dự kiến | ✅ |
| 5 | **POL / POD** | Cảng xếp / cảng dỡ | ✅ |
| 6 | **Terminal** | Cảng / bến cụ thể để hạ cont | ✅ |
| 7 | **Số lượng & loại container** | VD: 2x40'HC | ✅ |
| 8 | **SI Cut-off** | Hạn gửi Shipping Instruction | ✅ |
| 9 | **VGM Cut-off** | Hạn gửi VGM (Verified Gross Mass) | ✅ |
| 10 | **Cargo Closing Time** | Hạn đóng hàng / hạ cont tại cảng | ✅ |
| 11 | **Container Pick-up Location** | Depot lấy container rỗng | ✅ |
| 12 | **Ghi chú** | Điều kiện đặc biệt từ hãng tàu | Tùy |

---

## 4. CHỨNG TỪ VẬN TẢI

### 4.1. Master Bill of Lading — Vận đơn chủ (MBL)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai phát hành** | Hãng tàu (Carrier) |
| **Gửi cho** | FWD |
| **Mục đích** | Chứng từ vận tải chính, bằng chứng hợp đồng vận chuyển |
| **Tính pháp lý** | Chứng từ sở hữu hàng hóa (nếu Original B/L) |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **B/L Number** | Mã vận đơn do hãng tàu cấp | ✅ |
| 2 | **Booking Number** | Mã booking tham chiếu | ✅ |
| 3 | **Shipper** | Tên & địa chỉ người gửi (thường là FWD) | ✅ |
| 4 | **Consignee** | Tên & địa chỉ người nhận (thường là Agent đầu nhập) | ✅ |
| 5 | **Notify Party** | Bên được thông báo khi hàng đến | ✅ |
| 6 | **Vessel / Voyage** | Tên tàu / số chuyến | ✅ |
| 7 | **Port of Loading (POL)** | Cảng xếp hàng | ✅ |
| 8 | **Port of Discharge (POD)** | Cảng dỡ hàng | ✅ |
| 9 | **Place of Receipt** | Nơi nhận hàng để vận chuyển | Tùy |
| 10 | **Place of Delivery** | Nơi giao hàng cuối cùng | Tùy |
| 11 | **Container Number(s)** | Mã container | ✅ |
| 12 | **Seal Number(s)** | Mã seal | ✅ |
| 13 | **Number of Packages** | Số kiện hàng | ✅ |
| 14 | **Kind of Packages** | Loại kiện (Cartons, Pallets, Drums, ...) | ✅ |
| 15 | **Description of Goods** | Mô tả hàng hóa | ✅ |
| 16 | **Gross Weight (KGS)** | Trọng lượng tổng | ✅ |
| 17 | **Measurement (CBM)** | Thể tích | ✅ |
| 18 | **Freight** | Prepaid / Collect | ✅ |
| 19 | **Number of Original B/L** | Số bản gốc (thường 3 bản) | ✅ |
| 20 | **Place & Date of Issue** | Nơi và ngày phát hành | ✅ |
| 21 | **Shipped on Board Date** | Ngày hàng lên tàu | ✅ |

### 4.2. House Bill of Lading — Vận đơn nhà (HBL)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai phát hành** | FWD (công ty) |
| **Gửi cho** | Shipper (bản gốc) / Agent nước ngoài |
| **Mục đích** | Vận đơn do FWD phát hành cho khách hàng trực tiếp |

#### Các trường thông tin

> Cấu trúc tương tự MBL nhưng khác ở:

| STT | Trường | Khác biệt so với MBL |
|---|---|---|
| 1 | **HBL Number** | Mã do FWD tự cấp (theo quy tắc đánh số nội bộ) |
| 2 | **Shipper** | Shipper thực tế (chủ hàng) — không phải FWD |
| 3 | **Consignee** | Consignee thực tế (người nhận hàng cuối) |
| 4 | **Notify Party** | Bên thông báo do Shipper chỉ định |
| 5 | **Logo & thông tin FWD** | Header là thông tin công ty FWD |

> Các trường còn lại (Vessel, POL, POD, Container, Goods, Weight, ...) **giống MBL**.

### 4.3. Sea Waybill — Vận đơn không chuyển nhượng (SWB)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai phát hành** | Hãng tàu hoặc FWD |
| **Khác B/L** | Không phải chứng từ sở hữu, không chuyển nhượng được |
| **Khi nào dùng** | Hàng nội bộ công ty, hàng không cần L/C, giao hàng nhanh |

> Các trường thông tin **tương tự B/L** nhưng không có bản gốc (Original).

### 4.4. Air Waybill — Vận đơn hàng không (AWB)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai phát hành** | Hãng hàng không / FWD (House AWB) |
| **Mục đích** | Chứng từ vận chuyển đường hàng không |

#### Các trường thông tin đặc thù (khác B/L)

| STT | Trường | Mô tả |
|---|---|---|
| 1 | **MAWB Number** | Mã vận đơn chủ hàng không (11 số) |
| 2 | **HAWB Number** | Mã vận đơn nhà hàng không (do FWD cấp) |
| 3 | **Airport of Departure** | Sân bay đi |
| 4 | **Airport of Destination** | Sân bay đến |
| 5 | **Flight No. / Date** | Số hiệu chuyến bay / ngày bay |
| 6 | **Chargeable Weight** | Trọng lượng tính cước (so sánh Gross vs Volume weight) |
| 7 | **Rate / Charge** | Đơn giá cước / kg |
| 8 | **Nature of Goods** | Tính chất hàng hóa |
| 9 | **Dimensions** | Kích thước kiện hàng (L x W x H) |
| 10 | **Number of Pieces** | Số kiện |

---

## 5. CHỨNG TỪ HẢI QUAN

### 5.1. Tờ khai Hải quan (TKHQ)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | FWD / Đại lý khai hải quan (Customs Broker) |
| **Nộp cho** | Cơ quan Hải quan |
| **Hệ thống** | VNACCS/VCIS (Việt Nam) |
| **Mục đích** | Khai báo hàng hóa xuất / nhập khẩu |

#### Các trường thông tin chính

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Số tờ khai** | Mã tờ khai do hệ thống Hải quan cấp | ✅ |
| 2 | **Ngày đăng ký** | Ngày tờ khai được đăng ký | ✅ |
| 3 | **Loại hình** | Xuất khẩu / Nhập khẩu kinh doanh / Tạm nhập tái xuất / ... | ✅ |
| 4 | **Chi cục Hải quan** | Nơi đăng ký tờ khai | ✅ |
| 5 | **Người xuất khẩu** | Tên, MST, địa chỉ | ✅ |
| 6 | **Người nhập khẩu** | Tên, MST, địa chỉ | ✅ |
| 7 | **Người ủy thác** | Nếu khai hộ | Tùy |
| 8 | **Hợp đồng thương mại** | Số hợp đồng mua bán | Nên có |
| 9 | **Hóa đơn thương mại** | Số Invoice | ✅ |
| 10 | **Vận đơn (B/L)** | Số B/L | ✅ |
| 11 | **Tên tàu / Số chuyến** | Vessel / Voyage | ✅ |
| 12 | **Cảng xếp / dỡ** | POL / POD | ✅ |
| 13 | **Điều kiện giao hàng** | Incoterms | ✅ |
| 14 | **Phương thức thanh toán** | L/C, T/T, D/P, D/A | ✅ |
| 15 | **Đồng tiền thanh toán** | USD, VND, EUR, ... | ✅ |
| | | | |
| | **— CHI TIẾT HÀNG HÓA (từng dòng) —** | | |
| 16 | **Mã HS** | Mã hàng hóa theo biểu thuế | ✅ |
| 17 | **Tên hàng** | Mô tả hàng hóa chi tiết | ✅ |
| 18 | **Xuất xứ (C/O)** | Nước xuất xứ | ✅ |
| 19 | **Đơn vị tính** | KGS, PCS, SET, ... | ✅ |
| 20 | **Số lượng** | Số lượng hàng | ✅ |
| 21 | **Đơn giá** | Đơn giá khai báo | ✅ |
| 22 | **Trị giá** | Tổng trị giá dòng hàng | ✅ |
| 23 | **Thuế suất** | Thuế NK, thuế TTĐB, thuế VAT | ✅ |
| 24 | **Tiền thuế** | Số tiền thuế phải nộp | ✅ |
| | | | |
| 25 | **Số container** | Danh sách container | ✅ (FCL) |
| 26 | **Tổng trọng lượng** | Gross Weight | ✅ |
| 27 | **Kết quả phân luồng** | Xanh / Vàng / Đỏ | ✅ |
| 28 | **Trạng thái** | Chờ / Đã thông quan / Đang kiểm tra | ✅ |

### 5.2. Certificate of Origin — Giấy chứng nhận xuất xứ (C/O)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai phát hành** | Phòng Thương mại (VCCI) / Cơ quan có thẩm quyền |
| **Mục đích** | Chứng nhận hàng hóa có xuất xứ từ nước nào → hưởng ưu đãi thuế |

#### Các trường thông tin

| STT | Trường | Mô tả |
|---|---|---|
| 1 | **Form C/O** | Form loại gì: Form D (ASEAN), Form E (ACFTA), Form AK (Hàn Quốc), Form B (thông thường), EUR.1, ... |
| 2 | **Reference No.** | Số tham chiếu C/O |
| 3 | **Exporter** | Tên, địa chỉ người xuất khẩu |
| 4 | **Consignee** | Tên, địa chỉ người nhận hàng |
| 5 | **Transport Details** | Tàu, cảng xếp, cảng dỡ, ngày khởi hành |
| 6 | **Item Description** | Mô tả hàng hóa |
| 7 | **HS Code** | Mã HS |
| 8 | **Quantity** | Số lượng |
| 9 | **Origin Criteria** | Tiêu chí xuất xứ (WO, PE, CTH, RVC, ...) |
| 10 | **Invoice No. & Date** | Số hóa đơn thương mại |
| 11 | **FOB Value** | Trị giá FOB |
| 12 | **Declaration by Exporter** | Cam kết của người xuất khẩu |
| 13 | **Certification** | Xác nhận của cơ quan cấp |

### 5.3. Các chứng từ kiểm tra chuyên ngành

| Chứng từ | Viết tắt | Khi nào cần | Thông tin chính |
|---|---|---|---|
| **Phytosanitary Certificate** | Phyto | Hàng nông sản, gỗ, thực phẩm | Tên hàng, nước xuất xứ, kết quả kiểm dịch |
| **Fumigation Certificate** | FC | Hàng đóng pallet gỗ, xuất đi EU/US/AU | Phương pháp xử lý, ngày xử lý, hóa chất, thời gian |
| **Health Certificate** | HC | Thực phẩm, dược phẩm | Kết quả kiểm tra vệ sinh an toàn |
| **Certificate of Analysis** | COA | Hóa chất, nguyên liệu | Thành phần, chỉ tiêu phân tích |
| **Certificate of Quality** | COQ | Hàng công nghiệp | Tiêu chuẩn chất lượng, kết quả kiểm tra |

---

## 6. CHỨNG TỪ THƯƠNG MẠI

### 6.1. Commercial Invoice — Hóa đơn thương mại (CI)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | Shipper (Người xuất khẩu) |
| **Gửi cho** | FWD, Consignee, Hải quan |
| **Mục đích** | Chứng từ mua bán hàng hóa, cơ sở khai báo hải quan |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Invoice Number** | Số hóa đơn | ✅ |
| 2 | **Invoice Date** | Ngày lập | ✅ |
| 3 | **Seller (Exporter)** | Tên, địa chỉ, MST người bán | ✅ |
| 4 | **Buyer (Importer)** | Tên, địa chỉ, MST người mua | ✅ |
| 5 | **Contract No.** | Số hợp đồng mua bán | Nên có |
| 6 | **L/C No.** | Số thư tín dụng (nếu có) | Tùy |
| 7 | **Terms of Payment** | Điều kiện thanh toán | ✅ |
| 8 | **Terms of Delivery** | Incoterms (FOB, CIF, ...) | ✅ |
| 9 | **Port of Loading** | Cảng xếp | ✅ |
| 10 | **Port of Discharge** | Cảng dỡ | ✅ |
| | | | |
| | **— CHI TIẾT HÀNG HÓA (từng dòng) —** | | |
| 11 | **Description of Goods** | Mô tả hàng hóa | ✅ |
| 12 | **HS Code** | Mã HS | Nên có |
| 13 | **Quantity** | Số lượng | ✅ |
| 14 | **Unit** | Đơn vị tính | ✅ |
| 15 | **Unit Price** | Đơn giá | ✅ |
| 16 | **Amount** | Thành tiền | ✅ |
| | | | |
| 17 | **Total Amount** | Tổng trị giá hóa đơn | ✅ |
| 18 | **Currency** | Đồng tiền (USD, VND, ...) | ✅ |
| 19 | **Country of Origin** | Nước xuất xứ hàng hóa | ✅ |

### 6.2. Packing List — Phiếu đóng gói (PL)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | Shipper |
| **Gửi cho** | FWD, Consignee, Hải quan |
| **Mục đích** | Chi tiết cách đóng gói hàng hóa |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Packing List No.** | Số phiếu | ✅ |
| 2 | **Date** | Ngày lập | ✅ |
| 3 | **Invoice Reference** | Tham chiếu đến Invoice tương ứng | ✅ |
| 4 | **Seller / Buyer** | Thông tin bên bán / mua | ✅ |
| | | | |
| | **— CHI TIẾT ĐÓNG GÓI (từng dòng) —** | | |
| 5 | **Carton / Case No.** | Số thùng / kiện (từ ... đến ...) | ✅ |
| 6 | **Description** | Mô tả hàng trong kiện | ✅ |
| 7 | **Quantity** | Số lượng hàng trong kiện | ✅ |
| 8 | **Net Weight (KGS)** | Trọng lượng tịnh | ✅ |
| 9 | **Gross Weight (KGS)** | Trọng lượng tổng (hàng + bao bì) | ✅ |
| 10 | **Dimensions (cm)** | Kích thước kiện (L x W x H) | Nên có |
| 11 | **CBM** | Thể tích (m³) | Nên có |
| | | | |
| 12 | **Total Packages** | Tổng số kiện | ✅ |
| 13 | **Total Net Weight** | Tổng trọng lượng tịnh | ✅ |
| 14 | **Total Gross Weight** | Tổng trọng lượng tổng | ✅ |
| 15 | **Total CBM** | Tổng thể tích | ✅ |
| 16 | **Container No.** | Hàng đóng trong container nào | ✅ (FCL) |

---

## 7. CHỨNG TỪ TÀI CHÍNH

### 7.1. Debit Note — Phiếu ghi nợ / Yêu cầu thanh toán (DN)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | FWD (Kế toán / CS) |
| **Gửi cho** | Khách hàng (Shipper / Consignee) |
| **Mục đích** | Yêu cầu khách thanh toán các chi phí liên quan đến Shipment |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Debit Note No.** | Mã phiếu (tự sinh) | ✅ |
| 2 | **Date** | Ngày lập | ✅ |
| 3 | **Shipment Ref.** | Mã Shipment tham chiếu | ✅ |
| 4 | **B/L Number** | Số vận đơn | ✅ |
| 5 | **Customer** | Tên khách hàng, địa chỉ, MST | ✅ |
| 6 | **Vessel / Voyage** | Tên tàu / chuyến | Nên có |
| 7 | **POL / POD** | Cảng xếp / dỡ | Nên có |
| 8 | **Container No.** | Số container | Nên có |
| | | | |
| | **— CHI TIẾT CHI PHÍ (từng dòng) —** | | |
| 9 | **Mô tả chi phí** | Ocean Freight, THC, Trucking, Customs, B/L fee, ... | ✅ |
| 10 | **Đơn vị tính** | Per cont, Per shipment, Per CBM, ... | ✅ |
| 11 | **Số lượng** | Số container / CBM / ... | ✅ |
| 12 | **Đơn giá** | Đơn giá phí | ✅ |
| 13 | **Đồng tiền** | USD / VND | ✅ |
| 14 | **Tỷ giá** | Tỷ giá quy đổi (nếu USD → VND) | Tùy |
| 15 | **Thành tiền** | = Số lượng × Đơn giá | ✅ |
| | | | |
| 16 | **Tổng cộng (USD)** | Tổng phí bằng USD | ✅ |
| 17 | **Tổng cộng (VND)** | Tổng phí bằng VND | ✅ |
| 18 | **Điều kiện thanh toán** | Thời hạn thanh toán (VD: 30 ngày) | ✅ |
| 19 | **Tài khoản ngân hàng** | Thông tin tài khoản nhận tiền | ✅ |

### 7.2. Credit Note — Phiếu ghi có / Chi phí phải trả (CN)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | FWD (Kế toán) |
| **Mục đích** | Ghi nhận chi phí FWD phải trả cho nhà cung cấp (hãng tàu, nhà xe, ...) |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Credit Note No.** | Mã phiếu | ✅ |
| 2 | **Date** | Ngày lập | ✅ |
| 3 | **Shipment Ref.** | Mã Shipment tham chiếu | ✅ |
| 4 | **Vendor (Nhà cung cấp)** | Hãng tàu / Nhà xe / Agent / Cảng | ✅ |
| 5 | **Invoice from Vendor** | Số hóa đơn / DN của nhà cung cấp | Nên có |
| | | | |
| | **— CHI TIẾT CHI PHÍ —** | | |
| 6 | **Mô tả chi phí** | Ocean Freight (gốc), THC, Trucking cost, ... | ✅ |
| 7 | **Số tiền** | Số tiền phải trả | ✅ |
| 8 | **Đồng tiền** | USD / VND | ✅ |
| | | | |
| 9 | **Tổng cộng** | Tổng chi phí phải trả | ✅ |
| 10 | **Trạng thái** | Chưa thanh toán / Đã thanh toán | ✅ |

### 7.3. Bảng đối soát Profit / Loss theo Shipment

| STT | Trường | Mô tả |
|---|---|---|
| 1 | **Shipment Ref.** | Mã Shipment |
| 2 | **Tổng Debit Note (Revenue)** | Tổng doanh thu từ khách |
| 3 | **Tổng Credit Note (Cost)** | Tổng chi phí phải trả nhà cung cấp |
| 4 | **Profit / Loss** | = Revenue − Cost |
| 5 | **Profit Margin (%)** | = Profit / Revenue × 100 |
| 6 | **Trạng thái thu tiền** | Đã thu / Chưa thu / Thu một phần |
| 7 | **Trạng thái chi tiền** | Đã chi / Chưa chi |

---

## 8. CHỨNG TỪ GIAO NHẬN & TRUCKING

### 8.1. Delivery Order — Lệnh giao hàng (D/O)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai phát hành** | Hãng tàu (cho MBL) / FWD (cho HBL) |
| **Gửi cho** | Consignee / FWD đầu nhập |
| **Mục đích** | Cho phép lấy hàng tại cảng / kho |
| **Lưu ý** | 1 Shipment = 1 D/O |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **D/O Number** | Mã lệnh giao hàng | ✅ |
| 2 | **Date of Issue** | Ngày phát hành | ✅ |
| 3 | **B/L Number** | Số vận đơn tham chiếu | ✅ |
| 4 | **Consignee** | Tên người nhận hàng | ✅ |
| 5 | **Vessel / Voyage** | Tên tàu / chuyến | ✅ |
| 6 | **POL / POD** | Cảng xếp / dỡ | ✅ |
| 7 | **Container No.** | Số container | ✅ |
| 8 | **Seal No.** | Số seal | ✅ |
| 9 | **Description of Goods** | Mô tả hàng hóa | ✅ |
| 10 | **Number of Packages** | Số kiện | ✅ |
| 11 | **Gross Weight** | Trọng lượng tổng | ✅ |
| 12 | **Delivery Location** | Nơi giao hàng / lấy hàng | ✅ |
| 13 | **Free Time** | Thời gian miễn phí lưu bãi / demurrage | Nên có |
| 14 | **Ghi chú** | Điều kiện đặc biệt | Tùy |

### 8.2. Arrival Notice — Thông báo hàng đến (AN)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | FWD đầu nhập / Agent nước ngoài |
| **Gửi cho** | Consignee |
| **Mục đích** | Thông báo cho người nhận biết hàng sắp đến |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **B/L Number** | Số vận đơn | ✅ |
| 2 | **Vessel / Voyage** | Tên tàu / chuyến | ✅ |
| 3 | **ETA** | Ngày tàu đến dự kiến | ✅ |
| 4 | **POD** | Cảng dỡ hàng | ✅ |
| 5 | **Container No.** | Số container | ✅ |
| 6 | **Description of Goods** | Mô tả hàng hóa | ✅ |
| 7 | **Gross Weight** | Trọng lượng | ✅ |
| 8 | **Packages** | Số kiện | ✅ |
| 9 | **Consignee** | Thông tin người nhận | ✅ |
| 10 | **Shipper** | Thông tin người gửi | ✅ |
| 11 | **Charges** | Chi phí phải thanh toán để nhận hàng | ✅ |
| 12 | **Free Time** | Hạn miễn phí demurrage / detention | Nên có |
| 13 | **Hướng dẫn** | Hướng dẫn consignee liên hệ lấy D/O | ✅ |

### 8.3. Container Load Plan — Sơ đồ xếp hàng (CLP)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | Shipper / FWD / Kho |
| **Mục đích** | Ghi lại cách xếp hàng trong container |

#### Các trường thông tin

| STT | Trường | Mô tả |
|---|---|---|
| 1 | **Container No.** | Mã container |
| 2 | **Seal No.** | Mã seal |
| 3 | **Container Type** | 20'DC, 40'HC, ... |
| 4 | **Tare Weight** | Trọng lượng vỏ container |
| 5 | **Cargo Weight** | Trọng lượng hàng |
| 6 | **VGM (Verified Gross Mass)** | = Tare + Cargo (bắt buộc theo SOLAS) |
| 7 | **Loading Diagram** | Sơ đồ xếp hàng trong container |
| 8 | **Packages per Container** | Số kiện trong container |
| 9 | **Loading Date** | Ngày đóng hàng |
| 10 | **Loading Location** | Nơi đóng hàng |

---

## 9. CHỨNG TỪ LIÊN LẠC NGHIỆP VỤ

### 9.1. Shipping Instruction — Chỉ thị vận chuyển (SI)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | Shipper gửi cho FWD / FWD gửi cho hãng tàu |
| **Mục đích** | Cung cấp đầy đủ thông tin để hãng tàu phát hành B/L |
| **Hạn gửi** | Trước SI Cut-off (thường 2-3 ngày trước tàu chạy) |

#### Các trường thông tin

| STT | Trường | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **Booking Number** | Mã booking | ✅ |
| 2 | **Shipper** | Tên & địa chỉ đầy đủ (như muốn in trên B/L) | ✅ |
| 3 | **Consignee** | Tên & địa chỉ (hoặc "To Order") | ✅ |
| 4 | **Notify Party** | Thông tin bên thông báo | ✅ |
| 5 | **POL / POD** | Cảng xếp / dỡ | ✅ |
| 6 | **Place of Delivery** | Nơi giao hàng | Tùy |
| 7 | **Marks & Numbers** | Nhãn mác, ký hiệu trên hàng | ✅ |
| 8 | **Description of Goods** | Mô tả hàng hóa (như muốn in trên B/L) | ✅ |
| 9 | **Number of Packages** | Số kiện | ✅ |
| 10 | **Gross Weight** | Trọng lượng tổng | ✅ |
| 11 | **Measurement** | Thể tích (CBM) | ✅ |
| 12 | **Container No. / Seal No.** | Mã container / seal | ✅ |
| 13 | **HS Code** | Mã HS | Nên có |
| 14 | **Freight Terms** | Prepaid / Collect | ✅ |
| 15 | **B/L Type yêu cầu** | Original / Surrendered / Sea Waybill | ✅ |
| 16 | **Số bản gốc** | VD: 3/3 Original | ✅ |

### 9.2. Pre-alert — Thông báo trước cho Agent (PA)

| Thuộc tính | Chi tiết |
|---|---|
| **Ai tạo** | FWD (Việt Nam) |
| **Gửi cho** | Agent nước ngoài (đầu nhập) |
| **Mục đích** | Thông báo trước để Agent chuẩn bị nhận hàng, làm hải quan NK |
| **Gửi khi** | Sau khi tàu chạy (hoặc trước ETD) |

#### Các trường thông tin / tài liệu đính kèm

| STT | Nội dung | Mô tả | Bắt buộc |
|---|---|---|---|
| 1 | **HBL Number** | Số vận đơn nhà | ✅ |
| 2 | **MBL Number** | Số vận đơn chủ | ✅ |
| 3 | **Vessel / Voyage** | Tên tàu / chuyến | ✅ |
| 4 | **ETD / ETA** | Ngày đi / đến | ✅ |
| 5 | **POL / POD** | Cảng xếp / dỡ | ✅ |
| 6 | **Shipper** | Thông tin người gửi | ✅ |
| 7 | **Consignee** | Thông tin người nhận | ✅ |
| 8 | **Container / Seal** | Mã container / seal | ✅ |
| 9 | **Cargo Details** | Mô tả hàng, trọng lượng, số kiện | ✅ |
| 10 | **Freight Terms** | Prepaid / Collect | ✅ |
| | | | |
| | **— TÀI LIỆU ĐÍNH KÈM —** | | |
| 11 | **Bản copy HBL** | File PDF vận đơn nhà | ✅ |
| 12 | **Bản copy MBL** | File PDF vận đơn chủ | Nên có |
| 13 | **Commercial Invoice** | Hóa đơn thương mại | Nên có |
| 14 | **Packing List** | Phiếu đóng gói | Nên có |
| 15 | **C/O** | Giấy chứng nhận xuất xứ (nếu có) | Tùy |
| 16 | **Chứng từ khác** | Phyto, Fumigation, COA, ... | Tùy |

---

## 10. MA TRẬN CHỨNG TỪ THEO GIAI ĐOẠN

### 10.1. Shipment xuất khẩu (FCL)

| Giai đoạn | Chứng từ | Ai tạo | Ai nhận | Trạng thái trên hệ thống |
|---|---|---|---|---|
| ① Báo giá | Quotation | Sales | Khách hàng (email) | Đang báo giá / Đã chốt / Từ chối |
| ② Booking | Booking Request | CS | Hãng tàu | Đã gửi / Đã xác nhận |
| ② Booking | Booking Confirmation | Hãng tàu | CS | Đã nhận |
| ③ Shipper gửi | Commercial Invoice | Shipper | FWD | Đã nhận |
| ③ Shipper gửi | Packing List | Shipper | FWD | Đã nhận |
| ④ Chỉ thị | Shipping Instruction (SI) | Shipper/FWD | Hãng tàu | Đã gửi |
| ⑤ Đóng hàng | Container Load Plan | Kho/Shipper | FWD | Đã nhận |
| ⑥ Hải quan | Tờ khai Hải quan | FWD/Broker | Hải quan | Luồng xanh/vàng/đỏ / Đã thông quan |
| ⑥ Hải quan | C/O (nếu có) | VCCI | FWD/Shipper | Đã có |
| ⑦ Vận tải | Master B/L (MBL) | Hãng tàu | FWD | Đã phát hành |
| ⑦ Vận tải | House B/L (HBL) | FWD | Shipper | Đã phát hành |
| ⑧ Liên lạc | Pre-alert | FWD (VN) | Agent nước ngoài | Đã gửi |
| ⑨ Tài chính | Debit Note | FWD | Khách hàng | Đã gửi / Đã thanh toán |
| ⑨ Tài chính | Credit Note | FWD | (Nội bộ) | Đã ghi nhận / Đã thanh toán |

### 10.2. Shipment nhập khẩu (FCL)

| Giai đoạn | Chứng từ | Ai tạo | Ai nhận |
|---|---|---|---|
| ① Nhận hàng | Pre-alert | Agent nước ngoài | FWD (VN) |
| ② Thông báo | Arrival Notice | FWD (VN) | Consignee |
| ③ Nhận D/O | Delivery Order | Hãng tàu / FWD | Consignee |
| ④ Hải quan | Tờ khai NK | FWD/Broker | Hải quan |
| ⑤ Giao hàng | Phiếu giao hàng | FWD / Nhà xe | Consignee |
| ⑥ Tài chính | Debit Note | FWD | Consignee |

---

## PHỤ LỤC: TỔNG HỢP CÁC TRƯỜNG THÔNG TIN CHUNG

### Các trường thông tin xuất hiện trên nhiều chứng từ

| Trường | Xuất hiện trên |
|---|---|
| **Shipper** | B/L, HBL, SI, CI, PL, C/O, Booking, Tờ khai HQ, Pre-alert |
| **Consignee** | B/L, HBL, SI, CI, PL, C/O, Booking, D/O, AN |
| **POL / POD** | B/L, Booking, SI, Quotation, Tờ khai HQ, DN, Pre-alert |
| **Vessel / Voyage** | B/L, BC, SI, Tờ khai HQ, D/O, AN, DN, Pre-alert |
| **Container No.** | B/L, BC, SI, CLP, D/O, AN, PL, Tờ khai HQ, DN |
| **Seal No.** | B/L, SI, CLP, D/O |
| **Gross Weight** | B/L, SI, CI, PL, CLP, AN, Tờ khai HQ |
| **Description of Goods** | B/L, SI, CI, PL, D/O, AN, Tờ khai HQ |
| **HS Code** | Tờ khai HQ, CI, SI, C/O, Booking |
| **Number of Packages** | B/L, SI, PL, D/O, AN |
| **B/L Number** | B/L, D/O, AN, DN, Tờ khai HQ, Pre-alert |
| **Booking Number** | BC, BR, SI, B/L |

> ⚠️ **Ghi chú:**  
> Nhiều trường thông tin được **nhập 1 lần** tại Shipment và **tự động điền** vào các chứng từ liên quan.  
> Điều này giúp giảm sai sót và tiết kiệm thời gian nhập liệu.

---

> **Ghi chú cuối:**  
> Tài liệu này mô tả chi tiết từng loại chứng từ trong nghiệp vụ Forwarding.  
> Các trường thông tin được liệt kê theo thực tế ngành vận tải biển / hàng không quốc tế.  
> Một số chứng từ kiểm tra chuyên ngành (Phyto, Fumigation, Health Certificate) chỉ áp dụng cho nhóm hàng cụ thể.

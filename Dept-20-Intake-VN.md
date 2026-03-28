<div align="center">

# 🗄️ Dept 20: Nghiền Dữ Liệu

> **Phân Loại Tài Liệu: Vận Hành Cấp 2 (Level-2 Operations)**
> 
> Trang này phác thảo trách nhiệm của Dept 20, đơn vị xử lý dữ liệu nặng của **Tập đoàn OmniClaw**, được xây dựng để nuốt, bóc tách và lập chỉ mục các tệp cục bộ khổng lồ mà không làm treo RAM.

</div>

---

## 1. Nhiệm Vụ Hoạt Động

Bất cứ khi nào Master Router đụng phải một tệp cục bộ lớn, phi cấu trúc (PDF, Hình ảnh, Âm thanh hoặc CSV khổng lồ), nó sẽ gọi Dept 20. Phòng ban này chuyên chuyển đổi các định dạng dữ liệu nhị phân hoặc đặc mục thành Markdown sạch, có cấu trúc để lõi AI có thể hiểu, hoặc bơm thẳng vào Trí Nhớ Đồ Thị (Graph RAG).

## 2. Kho Vũ Khí Hạng Nặng (Plugin Tier-2)

Dept 20 sử dụng những công cụ nặng nhất trong hệ sinh thái. Do đó, quy trình hủy diệt (teardown) được áp dụng cực kỳ khắt khe.

| Loại Tệp | Plugin Ưu Tiên | Yêu Cầu Hộp Cát |
| :--- | :--- | :--- |
| **PDF / Docs** | `PyMuPDF` / `Marker` | Cao. Xóa ngay sau khi bóc tách xong văn bản. |
| **Hình Ảnh (OCR)**| `EasyOCR` / `Tesseract` | Rất Cao. Giết tiến trình ngốn VRAM sau khi quét. |
| **Âm Thanh** | `Whisper (Local)` | Cực Hạn. Chạy trong tiến trình phụ độc lập để tránh lag UI lõi. |

## 3. Đường Ống Xử Lý Dữ Liệu

```mermaid
flowchart TD
    ROUTER{"Master Router"} -->|"Phân tích file.pdf"| D20["Dept 20 (Nghiền Dữ Liệu)"]
    D20 -->|"Gọi Plugin"| PLUG["PyMuPDF (Tier-2)"]
    PLUG -->|"Đọc tệp"| FILE[("Ổ cứng Cục bộ")]
    FILE -->|"Dữ liệu Nhị phân"| PLUG
    PLUG -->|"Bóc tách Văn bản"| TEMP[("/.omniclaw_temp/parsed.md")]
    TEMP -->|"Bơm vào Trí nhớ"| RAG[("Graph RAG (Trí nhớ)")]
    RAG -->|"Xác nhận hoàn thành"| D20
    D20 -->|"Tiêu diệt Plugin & Báo cáo"| ROUTER
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
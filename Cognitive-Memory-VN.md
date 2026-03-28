<div align="center">

# 🧠 Hệ Thống Trí Nhớ (Cognitive Memory)

> **Phân Loại Tài Liệu: Lõi Cấp 1 (Level-1 Core)**
> 
> Trang này phác thảo kiến trúc bộ nhớ dùng chung của **Tập đoàn OmniClaw**, sử dụng công nghệ Graph RAG (Truy xuất Tăng cường bằng Đồ thị) để duy trì ngữ cảnh giữa các Phòng ban bị cô lập nghiêm ngặt.

</div>

---

## 1. Triết Lý Thiết Kế: Ngữ Cảnh Quan Hệ

Các đặc vụ AI thông thường chỉ dùng lịch sử chat tuyến tính hoặc Vector DB đơn giản. OmniClaw nâng cấp lên hệ thống **Graph RAG** (được trợ lực bởi kiến trúc LightRAG).

*   **Lập Bản Đồ Thực Thể:** Nó không chỉ lưu văn bản; nó trích xuất các Thực thể (Người, Công cụ, Khái niệm) và vẽ sơ đồ mối quan hệ giữa chúng.
*   **Hợp Tác Trong Im Lặng:** Vì các Phòng ban bị cấm nói chuyện trực tiếp với nhau (Quy tắc Zero-Trust), chúng sẽ để lại "ghi chú" trong Cơ sở dữ liệu Đồ thị. Các Phòng ban đi sau có thể truy vấn các ghi chú này để nắm bắt ngữ cảnh ngay lập tức mà không phá vỡ sự cô lập.

---

## 2. Luồng Chia Sẻ Tri Thức Liên Phòng Ban

```mermaid
graph LR
    D13[Dept 13: Cào Dữ Liệu Web] -->|Trích xuất Sự kiện| GRAPH[(Database Đồ Thị)]
    D20[Dept 20: Bóc Tách PDF] -->|Trích xuất Khái niệm| GRAPH
    GRAPH -.->|Cung cấp Ngữ cảnh| ROUTER{Master Router}
    ROUTER -->|Bơm Ngữ cảnh| D22[Dept 22: Vận Hành]
```

---

## 3. Tính Biến Động Của Bộ Nhớ

Để đảm bảo an ninh, trí nhớ được chia thành các vòng đời lưu trữ riêng biệt:

| Loại Trí Nhớ | Phương Tiện Lưu Trữ | Vòng Đời | Mục Đích |
| :--- | :--- | :--- | :--- |
| **Ngắn Hạn** | RAM | Phù du (Chỉ trong phiên làm việc) | Lưu ngữ cảnh thực thi hiện tại. Xóa sạch hoàn toàn khi tắt Terminal. |
| **Dài Hạn** | Ổ cứng (`/.omniclaw_graph`) | Lưu Trữ Mềm | Lưu kiến thức cấu trúc. Có thể bị Dept 10 ra lệnh xóa sạch thủ công bất cứ lúc nào. |

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
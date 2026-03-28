<div align="center">

# ⚙️ Dept 22: Điều Phối & Vận Hành

> **Phân Loại Tài Liệu: Vận Hành Cấp 2 (Level-2 Operations)**
> 
> Tài liệu này định nghĩa phạm vi hoạt động của Dept 22, "đôi bàn tay" của **Tập đoàn OmniClaw**. Phòng ban này thực thi các thay đổi vật lý trên máy tính của bạn, dưới sự giám sát nghiêm ngặt của Dept 10.

</div>

---

## 1. Nhiệm Vụ Hoạt Động

Trong khi Dept 13 đi thu thập tình báo và Dept 20 nghiền dữ liệu, **Dept 22 là kẻ thực sự làm việc**. Khi Master Router quyết định cần phải viết một script Python, tạo một cấu trúc thư mục, hoặc lưu một báo cáo Markdown, dữ liệu sẽ được giao cho Dept 22 để thực hiện các thao tác I/O vật lý trên ổ cứng.

## 2. Nguyên Tắc Đồng Thuận Kép

Để duy trì kiến trúc Zero-Trust, Dept 22 có khả năng thay đổi hệ thống tệp của bạn nhưng không có quyền tự ý làm điều đó. **Mọi hành động do Dept 22 đề xuất bắt buộc phải được kiểm toán bởi Dept 10 (An Ninh Strix).**

*   **Hành động Cho phép:** Viết file code, tạo thư mục mới, di chuyển các file đã được duyệt trong không gian làm việc.
*   **Hành động Bị Hạn chế (Cần CEO con người phê duyệt):** Xóa toàn bộ thư mục, chạy các shell script tự do, sửa đổi biến hệ thống.

## 3. Luồng Thực Thi & Kiểm Toán

```mermaid
sequenceDiagram
    participant ROUTER as Master Router
    participant D22 as Dept 22 (Vận Hành)
    participant D10 as Dept 10 (An Ninh Strix)
    participant FS as Hệ Thống Tệp

    ROUTER->>D22: "Tạo một server Express.js trong /app"
    D22-->>D22: "Đang nháp code & cấu trúc thư mục..."
    D22->>D10: "Đề xuất Ghi File: server.js"
    D10-->>D10: "Đang kiểm toán... Không có mã độc."
    D10->>FS: "CẤP QUYỀN. Đã thực thi ghi file."
    FS-->>D22: "Xác nhận Thành công"
    D22->>ROUTER: "Nhiệm vụ Hoàn thành."
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
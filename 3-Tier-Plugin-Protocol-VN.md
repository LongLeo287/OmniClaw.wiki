<div align="center">

# 🧩 Giao Thức Plugin 3 Lớp (3-Tier Protocol)

> **Phân Loại Tài Liệu: Lõi Cấp 2 (Level-2 Core)**
> 
> Tài liệu quy định cơ chế nạp (Load) và hủy (Teardown) các công cụ ngoại vi vào hệ thống AI OS, đảm bảo tối ưu hóa RAM và tuân thủ bảo mật Zero-Trust.

</div>

---

## 1. Tại Sao Lại Phân Lớp?

AI OS sở hữu hàng trăm công cụ (Scrape web, đọc PDF, tạo ảnh, mã hóa v.v.). Nếu nạp tất cả vào RAM cùng lúc, máy tính Local của Sếp sẽ bị quá tải. Giao thức 3 Lớp giải quyết bài toán này bằng cơ chế **Lazy-Load (Triệu hồi theo yêu cầu)**.

---

## 2. Đặc Tả 3 Lớp (The 3 Tiers)

### 🟢 Tier 1: Hạ Tầng Lõi (Always-On)
* **Trạng thái:** Chạy ngầm liên tục cùng hệ điều hành.
* **Nhiệm vụ:** Duy trì các chức năng sống còn của hệ thống. Không bao giờ tắt trong suốt Session.
* **Ví dụ:** `LightRAG` (Quản lý trí nhớ), `aios_router` (Điều phối luồng), cầu nối MCP.

### 🟡 Tier 2: Triệu Hồi Tạm Thời (Lazy-Load & Ephemeral)
* **Trạng thái:** Ngủ đông (Bị giam lỏng ngoài bộ nhớ).
* **Cơ chế hoạt động:**
    1. Master AI phân tích prompt và yêu cầu dùng Tool.
    2. OS cấp phát RAM và tạo môi trường giả lập (Sandbox) để Spin-up công cụ.
    3. Công cụ hoàn thành nhiệm vụ và xuất ra kết quả (Text/Markdown).
    4. **Teardown (Tự Sát):** OS ngay lập tức thu hồi RAM, xóa file tạm và ép công cụ trở lại giấc ngủ đông.
* **Ví dụ:** Code sinh ảnh AI, Tool quét mã độc của một tệp PDF nặng.

### 🔴 Tier 3: Danh Sách Đen (Blacklisted)
* **Trạng thái:** Bị từ chối nạp vĩnh viễn.
* **Lý do:** Mã nguồn lỗi thời, gây tràn RAM, hoặc chứa các API gọi lén ra ngoài Internet vi phạm nguyên tắc an ninh nội bộ.

---

## 3. Sơ Đồ Triệu Hồi Tier 2

```mermaid
sequenceDiagram
    participant Agent as Đặc Vụ (Worker)
    participant OS as AI OS Kernel
    participant Tool as Plugin Tier 2
    
    Agent->>OS: Yêu cầu trích xuất file PDF nặng 500MB
    OS->>Tool: (Spin Up) Cấp phát 2GB RAM & Khởi động
    Tool-->>Agent: Trả về nội dung Markdown tinh khiết
    OS->>Tool: (Teardown) Bắn lệnh KILL, thu hồi 2GB RAM
    OS->>OS: Dọn dẹp rác trong /.aios_temp
```

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
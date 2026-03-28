<div align="center">

# 🔌 Giao Thức Plugin 3 Lớp

> **Phân Loại Tài Liệu: Lõi Cấp 1 (Level-1 Core)**
> 
> Trang này quy định kiến trúc plugin của **Tập đoàn OmniClaw**, định nghĩa cách các công cụ và thư viện được nạp vào môi trường cục bộ để duy trì an ninh Zero-Trust và tối ưu hóa bộ nhớ RAM.

</div>

---

## 1. Triết Lý Thiết Kế: Tải Lười (Lazy Loading) & Hộp Cát

Để duy trì thời gian khởi động siêu tốc, OmniClaw không thể tải mọi thư viện nặng (như Puppeteer, Torch, OpenCV) ngay khi bật. Hệ thống áp dụng nghiêm ngặt **Giao Thức 3 Lớp**:

*   **⚡ Tốc độ & Hiệu suất:** Chỉ các hệ thống lõi mới chạy liên tục. Các plugin nặng được "tải lười" (chỉ bật khi cần thiết).
*   **🛡️ Cô lập tuyệt đối:** Công cụ bên ngoài chạy trong hộp cát (sandbox) nghiêm ngặt. Chúng không thể truy cập vào bộ nhớ lõi của Master AI hay hệ thống tệp gốc của bạn.
*   **🧹 Tự động Dọn dẹp:** Ngay khi một công cụ hoàn thành nhiệm vụ, nó lập tức bị tiêu diệt và xóa sạch khỏi RAM.

---

## 2. Phân Loại 3 Lớp (3-Tier Classification)

Mọi công cụ, gói python và script tùy chỉnh bắt buộc phải được phân loại vào một trong các cấp sau:

| Cấp độ | Phân Loại | Cấp Độ Thực Thi | Mô Tả & Ví Dụ |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Hạ Tầng Lõi** | Toàn Cục (Luôn Bật) | Động cơ thiết yếu của HĐH, nạp khi gõ lệnh `omniclaw`. *Vd: Master Router, class BaseAgent, lõi Graph RAG.* |
| **Tier 2** | **Plugin Tải Lười** | Hộp Cát (Sandboxed) | Công cụ nặng, CHỈ được gọi lên khi một Phòng ban yêu cầu. *Vd: Playwright cho Dept 13, bộ đọc PDF cho Dept 20.* |
| **Tier 3** | **Danh Sách Đen** | Bị Chặn | Các gói phần mềm vi phạm Zero-Trust. *Vd: Các script tự ý thực hiện gọi API ra ngoài mạng mà không xin phép.* |

---

## 3. Vòng Đời Thực Thi Plugin Tier-2

Khi một Phòng ban (vd: Dept 13) cần dùng một công cụ nặng, Hệ điều hành sẽ điều phối một vòng đời cách ly, phù du như sau:

```mermaid
sequenceDiagram
    participant Dept as Dept 13 (Nghiên Cứu)
    participant Router as OmniClaw Router
    participant Sandbox as Tier-2 Sandbox (Playwright)

    Dept->>Router: Yêu cầu Cào Web (URL)
    Router->>Sandbox: Khởi động Container & Nạp thư viện
    Sandbox-->>Sandbox: Thực thi Cào dữ liệu (vào /.omniclaw_temp)
    Sandbox-->>Router: Trả về Dữ liệu thô (Markdown)
    Router->>Sandbox: Chạy lệnh teardown() - Xóa sạch RAM!
    Router-->>Dept: Cung cấp Dữ liệu đã làm sạch
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
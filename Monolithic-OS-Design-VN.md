<div align="center">

# 🏗️ Kiến Trúc Nguyên Khối (Monolithic OS Design)

> **Phân Loại Tài Liệu: Lõi Cấp 1 (Level-1 Core)**
> 
> Trang này đặc tả kiến trúc cốt lõi của **AI OS CORP**, định hình phương thức hệ thống kết nối các Master AI (LLMs) với tài nguyên vật lý trên máy tính (Local Environment).

</div>

---

## 1. Triết Lý Thiết Kế: Nguyên Khối (Monolithic)

Trái ngược với xu hướng Microservices phân mảnh phức tạp, AI OS theo đuổi kiến trúc **Nguyên khối cục bộ (Local Monolithic)**. Tại sao?

*   **🎯 Tập trung quản trị (Single Source of Truth):** Toàn bộ Core (Lõi), Plugins (Công cụ), và Agents (Phòng ban) được đóng gói trong một kho lưu trữ duy nhất. Sếp không cần clone hàng tá repo khác nhau để chạy hệ thống.
*   **⚡ Zero-Latency (Độ trễ bằng 0):** Master AI giao tiếp trực tiếp với các phòng ban qua lời gọi hàm (Function Calls) trên cùng một File System, loại bỏ hoàn toàn độ trễ của API mạng (Network I/O).
*   **🚀 Cỗ Máy Khởi Động (Universal Bootstrapper):** Kiến trúc nguyên khối cho phép trình khởi động `aios` kích hoạt toàn bộ hệ sinh thái, tự động tiêm extension và nạp model chỉ trong 1 thao tác duy nhất.

---

## 2. Giao Thức Định Tuyến (Master AI Routing)

AI OS không phải là một LLM đơn thuần. Nó là một **Hệ Điều Hành (Middleware)** làm cầu nối giữa con người và mạng lưới Đặc vụ AI.

```mermaid
graph TD
    CEO[Giám Đốc / CEO] -->|Ra lệnh văn bản/Giọng nói| UI(Lớp Frontend: Claude CLI / Cursor / Gemini)
    UI --> KERNEL{Lớp Router: AI OS Kernel}
    KERNEL -->|Phân tích & Phân luồng| D10[Phòng 10: Strix Security]
    KERNEL -->|Phân tích & Phân luồng| D13[Phòng 13: Nova Research]
    KERNEL -->|Phân tích & Phân luồng| D20[Phòng 20: Content Intake]
    D10 -.->|Trả kết quả| KERNEL
    D13 -.->|Trả kết quả| KERNEL
    D20 -.->|Trả kết quả| KERNEL
    KERNEL -->|Tổng hợp & Báo cáo| UI
```

**Diễn giải luồng thực thi:**

1.  **Lớp Frontend (Bề mặt giao tiếp):** Môi trường Sếp trực tiếp gõ lệnh.
2.  **Lớp Router (Định tuyến trung tâm):** Hệ điều hành tiếp nhận, phân tích rã nhánh ý định (Intent Analysis) và quyết định giao việc cho phòng ban chuyên trách.
3.  **Lớp Worker (Đặc vụ thực thi):** Các sub-agents chạy ngầm (CrewAI, Python daemon), cày cuốc dữ liệu thực tế và ném kết quả về cho hệ thống lõi.

---

## 3. Quản Trị Vòng Đời Phiên (Session Lifecycle)

Hệ thống được thiết kế theo nguyên tắc **Bóng Ma (Ephemeral)** — đến không ai hay, đi không để lại dấu vết, nhằm bảo vệ tuyệt đối an ninh nội bộ (Zero-Trust).

| Giai Đoạn | Nguồn Kích Hoạt | Hoạt Động Cốt Lõi |
| :--- | :--- | :--- |
| **1. Khởi Động (Spin Up)** | Lệnh `aios` | Nạp Graph RAG (Trí nhớ), xác thực API Keys (chỉ lưu tạm trên RAM), thiết lập cầu nối MCP. |
| **2. Thực Thi (Execution)** | Xử lý Task | Master AI gọi các phòng ban. Sinh ra các file dữ liệu trung gian và lưu tạm vào hộp cát `/.aios_temp`. |
| **3. Hủy Diệt (Teardown)** | Đóng Terminal | Daemon tử thần `aios_deep_cleaner.py` trỗi dậy. Xóa sổ `/.aios_temp`, dọn dẹp biến môi trường, quét lại Git Commit để chặn API Key lọt ra Internet. |

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
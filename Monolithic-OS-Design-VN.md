<div align="center">

# 🏗️ Kiến Trúc Nguyên Khối (Monolithic)

> **Phân Loại Tài Liệu: Lõi Cấp 1 (Level-1 Core)**
> 
> Trang này quy định kiến trúc lõi của **Tập đoàn OmniClaw**, định nghĩa cách hệ thống kết nối các AI Chủ (Master AIs - LLMs) với các tài nguyên vật lý cục bộ (Local Environment).

</div>

---

## 1. Triết Lý Thiết Kế: Nguyên Khối Cục Bộ (Local Monolithic)

Trái ngược với xu hướng Microservices phân mảnh cao, OmniClaw tuân thủ nghiêm ngặt kiến trúc **Nguyên Khối Cục Bộ**. Tại sao?

*   **🎯 Nguồn Chân Lý Duy Nhất (Single Source of Truth):** Lõi hệ thống, các Plugin, và Đặc vụ (Phòng ban) được đóng gói hoàn toàn trong một repository duy nhất. Bạn không cần phải clone hàng tá repo để chạy hệ thống.
*   **⚡ Độ Trễ Bằng Không (Zero-Latency):** Master AI giao tiếp trực tiếp với các đặc vụ phụ (sub-agents) thông qua Function Calls trên cùng một Hệ thống tệp (File System), loại bỏ hoàn toàn độ trễ I/O của mạng.
*   **🚀 Cỗ Máy Khởi Động Đa Năng (Universal Bootstrapper):** Thiết kế nguyên khối cho phép lệnh `omniclaw` khởi động toàn bộ hệ sinh thái, tiêm các tiện ích mở rộng và tải mô hình chỉ trong một lần thực thi duy nhất.

---

## 2. Giao Thức Định Tuyến Master AI

OmniClaw không chỉ đơn thuần là một LLM. Nó hoạt động như một **Hệ điều hành Trung gian (Middleware OS)** làm cầu nối giữa con người và mạng lưới Đặc vụ AI.

```mermaid
graph TD
    CEO[CEO / Giám Đốc] -->|Lệnh Văn Bản/Giọng Nói| UI(Tầng Giao Diện: Claude CLI / Cursor / Gemini)
    UI --> KERNEL{Tầng Định Tuyến: Kernel OmniClaw}
    KERNEL -->|Phân Tích & Phân Công| D10[Dept 10: An Ninh Strix]
    KERNEL -->|Phân Tích & Phân Công| D13[Dept 13: Nghiên Cứu Nova]
    KERNEL -->|Phân Tích & Phân Công| D20[Dept 20: Nghiền Dữ Liệu]
    D10 -.->|Trả Kết Quả| KERNEL
    D13 -.->|Trả Kết Quả| KERNEL
    D20 -.->|Trả Kết Quả| KERNEL
    KERNEL -->|Tổng Hợp & Báo Cáo| UI
```

**Luồng Thực Thi:**

1.  **Tầng Giao Diện (Frontend Layer):** Môi trường trực tiếp nơi bạn nhập các chỉ thị.
2.  **Tầng Định Tuyến (Router Layer):** Hệ điều hành đánh chặn prompt, thực hiện Phân tích Ý định (Intent Analysis), và giao phó nhiệm vụ cho các phòng ban chuyên trách.
3.  **Tầng Nhân Công (Worker Layer):** Các đặc vụ phụ (CrewAI, tiến trình Python chạy ngầm) hoạt động trong nền, xử lý dữ liệu cục bộ và trả kết quả về cho hệ thống lõi.

---

## 3. Quản Lý Vòng Đời Phiên Làm Việc (Session Lifecycle)

Hệ thống vận hành dựa trên nguyên tắc **Phù Du (Ghost)** — không để lại bất kỳ dấu vết nào nhằm đảm bảo an ninh nội bộ Zero-Trust tuyệt đối.

| Giai Đoạn | Nguồn Kích Hoạt | Hoạt Động Lõi |
| :--- | :--- | :--- |
| **1. Khởi Động (Spin Up)** | Lệnh `omniclaw` | Tải Graph RAG (Trí nhớ), xác thực API Keys (chỉ lưu trên RAM), thiết lập cầu nối MCP. |
| **2. Thực Thi (Execution)** | Xử lý Nhiệm vụ | Master AI triệu hồi các phòng ban. Dữ liệu trung gian được tạo ra và nhốt trong hộp cát `/.omniclaw_temp`. |
| **3. Hủy Diệt (Teardown)** | Tắt Terminal | Tiến trình ngầm `omniclaw_cleaner.py` thức tỉnh. Xóa sạch `/.omniclaw_temp`, xóa biến môi trường, và làm sạch Git Commits để chống rò rỉ API Key. |

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
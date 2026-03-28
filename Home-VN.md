<div align="center">

# 🌌 AI OS CORP: Trung Tâm Tri Thức

> **Phân Loại Tài Liệu: Trang Chủ Trạm Tri Thức (Wiki Home - VN)**
> 
> Chào mừng đến với hệ thống tài liệu kỹ thuật chính thức của **AI OS CORP**. 
> Wiki này lưu trữ toàn bộ đặc tả kiến trúc, luồng thực thi, tiêu chuẩn bảo mật và hướng dẫn tích hợp dành cho các kỹ sư phát triển (Developer) và quản trị viên hệ thống của nền tảng Autonomous Multi-Agent OS.

</div>

---

## 🏛️ 1. Kiến Trúc Lõi (Core Architecture)

Khối tài liệu phân tích hệ thống lõi và nguyên lý vận hành đa đặc vụ.

*   **[Kiến Trúc Nguyên Khối (Monolithic OS Design)](Monolithic-OS-Design-VN)**: Tổng quan về cách AI OS kết nối các Master AI (Claude, Gemini, OpenAI) với tài nguyên Local.
*   **[Giao Thức Plugin 3 Lớp (3-Tier Plugin Protocol)](3-Tier-Plugin-Protocol-VN)**: Tiêu chuẩn phân rã và nạp công cụ:
    *   *Tier 1:* Core Infrastructure (LightRAG, Firecrawl).
    *   *Tier 2:* Lazy-Load & Sandboxed Plugins.
    *   *Tier 3:* Blacklisted Modules.
*   **[Hệ Thống Trí Nhớ (Cognitive Memory)](Cognitive-Memory-VN)**: Cấu trúc lưu trữ và truy xuất dữ liệu ngữ cảnh dài hạn sử dụng Graph RAG.
*   **[Cỗ Máy Khởi Động (Universal Bootstrapper)](Universal-Bootstrapper-VN)**: Cơ chế khởi chạy đa môi trường qua lệnh `aios` và tự động tiêm (inject) VSCode Extension.

---

## 🏢 2. Tiêu Chuẩn Vận Hành Phòng Ban (Department SOPs)

Tài liệu đặc tả chức năng và tham số đầu vào/đầu ra (I/O) của hệ thống Worker Threads (Đặc vụ con).

*   **[Dept 10 - Strix Security](Dept-10-Strix-Security-VN)**: Quy trình kiểm duyệt mã nguồn, quét lỗ hổng và rà soát các open-source clones trước khi nạp vào hệ điều hành.
*   **[Dept 13 - Nova Research](Dept-13-Nova-Research-VN)**: Thuật toán cào dữ liệu Deep Web và cấu trúc tệp Trí tuệ đúc kết (Knowledge Items - KIs).
*   **[Dept 20 - Content Intake (CIV)](Dept-20-Content-Intake-VN)**: Pipeline chuyển đổi hàng loạt định dạng (Massive URLs, PDFs) sang chuẩn Markdown tinh khiết.
*   **[Dept 22 - Operations](Dept-22-Operations-VN)**: Giao thức quản trị Git Force-Push, bảo trì gốc thư mục và xử lý dọn dẹp bộ nhớ.

---

## 🛡️ 3. An Ninh Hệ Thống (Security & Privacy)

Các quy tắc sống còn để duy trì tính toàn vẹn và bảo mật của AI OS.

*   **[Lá Chắn Không Gian (Zero-Trust Model)](Zero-Trust-Model-VN)**: Quy định nội bộ về việc cách ly dữ liệu Local với môi trường Internet.
*   **[Quy Trình Hủy Diệt (Deep Cleaning)](Deep-Cleaning-VN)**: Đặc tả luồng hoạt động của Daemon `aios_deep_cleaner.py` (Quét cache, xóa `.sqlite`/`.db` tạm, cắt xén Git commit sau mỗi phiên).

---

## 🛠️ 4. Hướng Dẫn Tích Hợp (Developer Integration)

Tài liệu dành cho kỹ sư muốn mở rộng hệ sinh thái AI OS.

*   **[Tích Hợp IDE Đa Nền Tảng](Cross-Platform-IDE-VN)**: Hướng dẫn đồng bộ luồng thực thi giữa Claude Code CLI, Cursor, và OpenCode.
*   **[Xây Dựng Đặc Vụ Mới (Custom Agent)](Custom-Agent-Framework-VN)**: Khung tiêu chuẩn (Framework) để tạo một Đặc vụ mới bằng CrewAI và ghép nối vào hệ thống phân luồng của Master AI.
*   **[Phát Triển Tier-2 Plugin](Tier-2-Plugin-Dev-VN)**: Hướng dẫn đóng gói Python/Node script thành plugin Lazy-Load tự động giải phóng RAM (Teardown) sau khi xuất kết quả.
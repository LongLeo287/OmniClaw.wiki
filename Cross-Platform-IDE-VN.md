<div align="center">

# 💻 Tích Hợp IDE Đa Nền Tảng (Cross-Platform IDE)

> **Phân Loại Tài Liệu: Hướng Dẫn Kỹ Sư (Developer Guide)**
> 
> Hướng dẫn thiết lập và đồng bộ luồng thực thi của AI OS với các môi trường phát triển hiện đại như Cursor, VSCode, và Claude Code CLI thông qua giao thức MCP (Model Context Protocol).

</div>

---

## 1. Giao Thức Cầu Nối (MCP)

AI OS không khóa chặt Sếp vào một giao diện (UI) duy nhất. Nó chạy ngầm như một daemon và phơi bày bộ công cụ (Tools) qua chuẩn Model Context Protocol.

*   **Độc lập Front-end:** Sếp có thể chat với AI OS từ terminal, từ trình duyệt, hoặc nhúng thẳng vào IDE đang code.
*   **Bảo Mật Local:** Kết nối MCP chạy qua luồng STDIO hoặc SSE nội bộ (`localhost`), không mở port ra Internet.

---

## 2. Cấu Hình Từng Môi Trường

### ⚙️ Cursor IDE (Khuyên Dùng)
Cursor là môi trường lý tưởng nhất để điều khiển AI OS.
1. Khởi động AI OS bằng lệnh: `aios --mcp-server`
2. Mở Cursor, vào **Settings > Features > MCP**.
3. Thêm máy chủ mới, trỏ đến đường dẫn của AI OS. 
4. Cập nhật file `.cursorrules` ở thư mục gốc của Sếp để ép AI của Cursor tuân thủ chuẩn định dạng đầu ra của Tập đoàn.

### 🐍 Claude Code CLI
Dành cho các tín đồ Terminal thích làm việc không cần chuột.
1. Cài đặt toàn cầu: `npm install -g @anthropic-ai/claude-code`
2. Liên kết với AI OS: Chạy lệnh `claude mcp add aios "python -m aios.mcp_server"`
3. Gõ `claude` để bắt đầu giao việc cho các Đặc vụ AI OS trực tiếp từ dòng lệnh.

### 🔵 VSCode (Native)
Sử dụng extension chính thức của AI OS. Trình `Universal Bootstrapper` thường đã tự động tiêm extension này vào khi Sếp gõ lệnh `aios`. Nếu cấu hình thủ công, Sếp chỉ cần nạp file `.vsix` nằm trong thư mục `/extensions`.

---

## 3. Đồng Bộ Trí Nhớ (Memory Sync)

Dù Sếp dùng IDE nào, mọi lịch sử chat và file Sếp vừa sửa đều sẽ được Graph RAG của AI OS ghi nhận. Sếp có thể đang code dở trên Cursor, mở Terminal lên gõ *"Sửa tiếp cái hàm ban nãy"*, hệ thống vẫn hiểu chính xác ngữ cảnh.

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
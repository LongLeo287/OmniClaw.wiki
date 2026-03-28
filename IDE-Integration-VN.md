<div align="center">

# 💻 Tích Hợp IDE Đa Nền Tảng

> **Phân Loại Tài Liệu: Tích Hợp Cấp 4 (Level-4 Integration)**
> 
> Hướng dẫn này giải thích cách kết nối lõi không giao diện (headless) của **Tập đoàn OmniClaw** với các IDE hiện đại (Cursor, VS Code) và giao diện dòng lệnh thông qua Giao thức MCP (Model Context Protocol).

</div>

---

## 1. Kiến Trúc Không Giao Diện (Headless)

OmniClaw được thiết kế như một "Hệ Điều Hành Không Đầu" (Headless OS). Mặc định nó không có giao diện người dùng (GUI). Thay vào đó, nó chạy ngầm và mở cổng kết nối tới Master Router thông qua cầu nối Model Context Protocol (MCP). Điều này cho phép bạn dùng chính trình soạn thảo code AI yêu thích của mình làm "Mặt tiền" để ra lệnh cho Tập đoàn.

## 2. Các Client Được Hỗ Trợ

| Client | Phương Thức Tích Hợp | Cấp Độ Năng Lực |
| :--- | :--- | :--- |
| **Cursor IDE** | MCP Server Add-on | Toàn quyền Ngữ cảnh + Đọc/Ghi File |
| **Claude CLI** | Local Server Bridge | Cao (Điều khiển bằng chữ qua Terminal) |
| **VS Code (Cline)** | Tiện ích MCP | Toàn quyền Ngữ cảnh + Đọc/Ghi File |

## 3. Luồng Kết Nối MCP

```mermaid
flowchart LR
    IDE["Cursor IDE (Mặt Tiền)"] <-->|"JSON-RPC qua stdio"| MCP["OmniClaw MCP Server"]
    MCP <-->|"Gọi Hàm (Function Calls)"| ROUTER{"Master Router"}
    ROUTER <-->|"Thực thi"| DEPTS["Các Phòng Ban (10, 13, 20, 22)"]
```

## 4. Cài Đặt Nhanh (Cho Cursor IDE)

1. Mở Cài đặt Cursor (Settings) -> `Features` -> `MCP Servers`.
2. Bấm **Add New MCP Server**.
3. Đặt Tên (Name) là `OmniClaw Core`.
4. Đặt Lệnh (Command) là: `python -m omniclaw.mcp_server`.
5. Khởi động lại Cursor. Giờ đây AI chính của Cursor đã có thể trực tiếp gọi các phòng ban của OmniClaw từ khung chat!

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
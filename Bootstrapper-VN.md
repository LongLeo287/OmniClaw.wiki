<div align="center">

# 🚀 Cỗ Máy Khởi Động (Bootstrapper)

> **Phân Loại Tài Liệu: Lõi Cấp 1 (Level-1 Core)**
> 
> Tài liệu này giải thích trình tự khởi tạo của **Tập đoàn OmniClaw**, chi tiết cách một lệnh duy nhất có thể kích hoạt an toàn toàn bộ hệ sinh thái cục bộ.

</div>

---

## 1. Điểm Kích Hoạt Duy Nhất

Bạn không cần phải tự tay bật từng đặc vụ hay quản lý nhiều cửa sổ terminal. Cỗ máy Khởi động Đa năng hoạt động như trình nạp nhân hệ điều hành (kernel loader). Chỉ cần gõ lệnh `omniclaw`, một chuỗi khởi động tự động và cực kỳ bảo mật sẽ được kích hoạt.

---

## 2. Trình Tự Khởi Động (Boot Sequence)

```mermaid
flowchart TD
    START(["Người dùng gõ: omniclaw"]) --> ENV["1. Xác minh Môi trường"]
    ENV --> SECURE{"2. Kiểm tra API Key (RAM)"}
    SECURE -- Thiếu/Sai --> HALT["Dừng Hệ Thống - Dept 10 Cảnh báo"]
    SECURE -- Hợp lệ --> MEM["3. Gắn Trí nhớ Đồ thị (Mount)"]
    MEM --> PLUG["4. Đăng ký Plugin Tier-1"]
    PLUG --> AWAKE((("5. Master Router Trực tuyến")))
    AWAKE --> READY["Sẵn sàng nhận Chỉ thị"]
```

---

## 3. Tham Số Khởi Động (Arguments)

Bạn có thể thay đổi hành vi khởi động của HĐH bằng các cờ (flags):

| Lệnh | Hành Động | Cấp Độ Bảo Mật |
| :--- | :--- | :--- |
| `omniclaw` | Khởi tạo tiêu chuẩn. Tiến vào giao diện terminal chính. | Bình thường |
| `omniclaw --wipe` | Khởi động và lập tức lệnh cho Dept 10 xóa sạch Trí nhớ Đồ thị và các file `/.omniclaw_temp`. | Cao (Khử trùng) |
| `omniclaw --dev` | Khởi động Chế độ Nhà phát triển. Hiển thị log chi tiết để xây dựng Đặc vụ tùy chỉnh. | Thấp (Gỡ lỗi) |

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
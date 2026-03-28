<div align="center">

# 🧬 Xây Dựng Đặc Vụ Tùy Chỉnh

> **Phân Loại Tài Liệu: Tích Hợp Cấp 4 (Level-4 Integration)**
> 
> Giao thức này quy định các bước chuẩn xác để chế tạo một Đặc vụ (Phòng ban) chuyên biệt mới và đăng ký nó vào bộ định tuyến lõi của **Tập đoàn OmniClaw**.

</div>

---

## 1. Cấu Phẫu Của Một Phòng Ban

Để duy trì sự ổn định của Hệ Điều Hành Nguyên Khối, bạn không thể cứ ném bừa các file script python vào hệ thống. Mọi Đặc vụ mới bắt buộc phải kế thừa (inherit) từ class lõi `BaseAgent`. Điều này ép Đặc vụ phải tuân thủ ranh giới Zero-Trust và tự động kết nối nó với Trí Nhớ Đồ Thị.

## 2. Yêu Cầu Cốt Lõi

Khi chế tạo một Đặc vụ mới (vd: Dept 42 chuyên lo Mạng Xã Hội), bạn phải định nghĩa:
1.  **System Prompt (Chỉ thị hệ thống):** Tính cách nhân vật và giới hạn quyền hạn nghiêm ngặt của Đặc vụ.
2.  **Công cụ được phép (Allowed Tools):** Một danh sách trắng (whitelist) chứa các hàm mà Đặc vụ được phép gọi.
3.  **Giao thức Bàn giao (Handoff):** Cách nó trả dữ liệu về cho Master Router.

## 3. Luồng Đăng Ký Đặc Vụ

```mermaid
flowchart TD
    DEV["Lập trình viên (CEO)"] -->|"1. Tạo Class"| CODE["/agents/dept_42_social.py"]
    CODE -->|"2. Kế thừa"| BASE["BaseAgent (Core)"]
    CODE -->|"3. Đăng ký"| REG["/core/router_config.json"]
    REG -->|"4. Chạy lại Bootstrapper"| OS{"HĐH OmniClaw"}
    OS -->|"Dept 42 Trực tuyến"| READY["Sẵn sàng nhận lệnh"]
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
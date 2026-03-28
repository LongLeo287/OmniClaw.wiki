<div align="center">

# 🛡️ Lá Chắn Không Gian (Zero-Trust)

> **Phân Loại Tài Liệu: An Ninh Cấp 3 (Level-3 Security)**
> 
> Tài liệu này thiết lập học thuyết bảo mật nền tảng của **Tập đoàn OmniClaw**. Nó quy định rằng không có bất kỳ Đặc vụ, Plugin hay khối dữ liệu nào được mặc định tin tưởng trong môi trường cục bộ.

</div>

---

## 1. Mối Đe Dọa Của AI Tự Trị

Khi trao cho AI khả năng chạy lệnh shell và ghi file trên máy tính cá nhân, rủi ro xảy ra thảm họa (vô tình xóa file, rò rỉ API key lên GitHub, hoặc chạy nhầm mã độc vừa cào trên mạng) là cực kỳ lớn.

OmniClaw vô hiệu hóa rủi ro này thông qua **Kiến trúc Zero-Trust (Không tin tưởng ai)**: "Không bao giờ tin tưởng, luôn luôn xác minh."

## 2. Ba Trụ Cột An Ninh Cục Bộ

1.  **Cách Ly Phòng Ban (Air-Gapped):** Các Phòng ban không thể giao tiếp trực tiếp. Nếu Dept 13 cào nhầm một script chứa mã độc, nó không thể tự ý chuyển cho Dept 22 để chạy. Mọi dữ liệu phải đi qua Master AI để khử trùng.
2.  **Tính Bay Hơi Của API Key:** File `.env` bị khóa ở chế độ "Chỉ đọc" khi khởi động. Các Key được nạp thẳng vào RAM, mã hóa và không bao giờ được ghi ra các file tạm hay xuất hiện trong log.
3.  **Trạm Kiểm Soát "CEO Override":** Các hành động phá hủy (xóa file, sửa hệ thống) bắt buộc phải có sự xác nhận của con người (Y/N) trên terminal trước khi Dept 22 được phép hành động.

## 3. Ranh Giới Hộp Cát (Sandbox)

```mermaid
flowchart TD
    subgraph "Vùng Không Đáng Tin (Bên Ngoài)"
        WEB["Internet / URLs"]
        USER["Tệp Lạ"]
    end

    subgraph "Hộp Cát OmniClaw (Cách Ly)"
        D13["Dept 13 (Nghiên Cứu)"]
        D20["Dept 20 (Nghiền Dữ Liệu)"]
        TEMP["/.omniclaw_temp"]
    end

    subgraph "Lõi Bọc Thép (Tin Cậy)"
        ROUTER{"Master Router"}
        D10["Dept 10 (An Ninh)"]
        CORE[("Trí Nhớ Đồ Thị")]
    end

    WEB -->|"Cào Dữ liệu"| D13
    USER -->|"Đọc File"| D20
    D13 -->|"Nhốt vào Sandbox"| TEMP
    D20 -->|"Nhốt vào Sandbox"| TEMP
    TEMP -->|"Dept 10 Kiểm toán"| ROUTER
    ROUTER -->|"Dữ liệu Đã Khử Trùng"| CORE
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
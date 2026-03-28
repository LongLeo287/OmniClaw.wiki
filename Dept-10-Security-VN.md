<div align="center">

# 🛡️ Dept 10: An Ninh Strix

> **Phân Loại Tài Liệu: Vận Hành Cấp 2 (Level-2 Operations)**
> 
> Trang này trình bày chi tiết quy trình hoạt động của Dept 10, lực lượng cảnh sát nội bộ của **Tập đoàn OmniClaw**, chịu trách nhiệm thực thi Zero-Trust và khử trùng dữ liệu.

</div>

---

## 1. Nhiệm Vụ Hoạt Động

Dept 10 không tạo ra nội dung hay thực thi nhiệm vụ của người dùng. Mục đích duy nhất của nó là giám sát các Phòng ban khác, kiểm duyệt mã nguồn đầu ra, và bảo vệ ranh giới vật lý của hộp cát (sandbox) cục bộ. Nếu một Đặc vụ cố gắng hành động vượt quá thẩm quyền, Dept 10 sẽ tiêu diệt tiến trình đó.

## 2. Năng Lực Cốt Lõi

*   **Kiểm Toán API Key:** Quét toàn bộ mã nguồn được tạo ra và các commit git trước khi thực thi để đảm bảo không có biến `.env` hoặc API key nào bị rò rỉ.
*   **Đánh Chặn Lệnh Shell:** Đánh giá mọi lệnh Terminal mà các Phòng ban khác yêu cầu. Các lệnh nguy hiểm (vd: `rm -rf /`, `sudo`) sẽ bị chặn đứng lập tức.
*   **Dọn Dẹp Chuyên Sâu:** Kích hoạt giao thức `teardown()` để xóa sạch thư mục `/.omniclaw_temp` sau khi nhiệm vụ hoàn thành.

## 3. Luồng Kiểm Toán An Ninh

```mermaid
sequenceDiagram
    participant D22 as Dept 22 (Vận Hành)
    participant D10 as Dept 10 (An Ninh Strix)
    participant OS as Hệ Thống Tệp Cục Bộ

    D22->>D10: "Yêu cầu ghi file Python vào ổ cứng"
    D10-->>D10: "Đang quét payload tìm OPENAI_API_KEY..."
    alt Chứa Key
        D10--xD22: "TỪ CHỐI: Phát hiện Dữ liệu Nhạy cảm. Xóa ngay."
    else Code Sạch
        D10->>OS: "CHẤP THUẬN: Cho phép ghi vào ổ cứng."
    end
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
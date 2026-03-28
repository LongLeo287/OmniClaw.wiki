<div align="center">

# 🧩 Phát Triển Tier-2 Plugin

> **Phân Loại Tài Liệu: Tích Hợp Cấp 4 (Level-4 Integration)**
> 
> Hướng dẫn kỹ thuật này quy định giao thức để chế tạo các công cụ tích hợp bên ngoài (Plugin Tier-2) vào **Tập đoàn OmniClaw** mà không vi phạm kiến trúc bộ nhớ Zero-Trust.

</div>

---

## 1. Chỉ Thị Hộp Cát (Sandbox Mandate)

Các Plugin Tier-2 (như trình duyệt ẩn, động cơ OCR hạng nặng, hay công cụ render video cục bộ) có tính biến động rất cao. Chúng ngốn lượng lớn RAM và gây rủi ro an ninh nếu bị treo (hang). Do đó, bất kỳ plugin tùy chỉnh nào bạn viết ra cũng phải tuân thủ nghiêm ngặt vòng đời "Tải Lười & Tiêu Diệt".

## 2. Ba Nguyên Tắc Vàng Của Tier-2

Nếu bạn đang viết một script Python mới để làm công cụ cho một Phòng ban, bạn bắt buộc phải áp dụng 3 quy tắc kiến trúc sau:

1.  **Tải Lười (Lazy Imports):** Không bao giờ đặt `import playwright` hoặc `import torch` ở đầu file. Chỉ import các thư viện nặng *bên trong* hàm thực thi cụ thể.
2.  **I/O Cách Ly:** Plugin không bao giờ được đọc/ghi trực tiếp ra Desktop của bạn. Mọi thao tác file phải bị nhốt trong thư mục `/.omniclaw_temp`.
3.  **Hủy Diệt Bắt Buộc:** Class plugin của bạn bắt buộc phải có hàm `def teardown(self):` để tường minh giải phóng bộ nhớ, đóng cổng mạng và tiêu diệt các tiến trình phụ.

## 3. Vòng Đời Thực Thi Plugin

```mermaid
flowchart TD
    START(["Dept gọi Công cụ"]) --> LOAD["1. Nạp Thư viện Nặng (Lazy)"]
    LOAD --> EXEC{"2. Thực thi Tải trọng"}
    EXEC -- "Thành công" --> SAVE["3. Ghi vào /.omniclaw_temp"]
    EXEC -- "Lỗi / Quá giờ" --> FAIL["Dừng & Ghi Log Lỗi"]
    SAVE --> KILL["4. Kích hoạt hàm teardown()"]
    FAIL --> KILL
    KILL --> END(["Trả Dữ liệu Sạch về cho Dept"])
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
<div align="center">

# 🧹 Quy Trình Hủy Diệt (Deep Cleaning)

> **Phân Loại Tài Liệu: An Ninh Cấp 3 (Level-3 Security)**
> 
> Trang này định nghĩa cơ chế "Hủy Diệt" (Teardown) của **Tập đoàn OmniClaw**, đảm bảo hệ thống không để lại bất kỳ dấu vết nào (ghosting) sau khi thực thi xong một chỉ thị.

</div>

---

## 1. Nguyên Tắc "Bóng Ma" (Ghost)

OmniClaw được thiết kế mang tính phù du. Việc chạy các công cụ AI nặng ở máy tính cục bộ thường để lại hàng GB bộ nhớ đệm (cache), ảnh rác, và các tiến trình chạy ngầm vô dụng (zombie). OmniClaw hoạt động như một "Bóng ma": Nó hiện hình để làm việc, và hoàn toàn bốc hơi khi xong việc.

## 2. Ba Điều Luật Dọn Dẹp

Tiến trình ngầm `omniclaw_cleaner.py` thực thi ba điều luật khắt khe vào cuối mỗi phiên làm việc hoặc khi tắt terminal:

1.  **Giải Phóng RAM:** Định vị và cưỡng chế tiêu diệt bất kỳ tiến trình Tier-2 chạy ngầm nào còn sót lại (vd: trình duyệt Chrome ẩn của Dept 13 chưa tắt hẳn).
2.  **Xóa Sổ Thư Mục:** Xóa vĩnh viễn thư mục `/.omniclaw_temp`, tiêu hủy toàn bộ dữ liệu cào thô, PDF đã bóc tách và các bản nháp code trung gian.
3.  **Thanh Trừng Biến:** Gỡ bỏ toàn bộ các biến môi trường (Environment Variables) đã được nạp trong phiên shell hiện tại.

## 3. Luồng Thực Thi Hủy Diệt

```mermaid
sequenceDiagram
    participant DIR as Chỉ Thị
    participant OS as HĐH OmniClaw
    participant CLEAN as omniclaw_cleaner.py
    participant SYS as Hệ Thống Cục Bộ

    DIR->>OS: "Nhiệm vụ Hoàn thành. Đóng Phiên."
    OS->>CLEAN: "Kích hoạt Hủy Diệt Toàn Cầu"
    CLEAN->>SYS: "Lệnh SIGKILL mọi tiến trình phụ mồ côi"
    CLEAN->>SYS: "Xóa sạch rác: rm -rf /.omniclaw_temp"
    CLEAN->>SYS: "Gỡ bỏ các biến ENV hệ thống"
    SYS-->>CLEAN: "Hệ thống đã được làm sạch."
    CLEAN-->>OS: "Xác nhận Không để lại dấu vết."
    OS->>DIR: "Tắt máy Thành công."
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
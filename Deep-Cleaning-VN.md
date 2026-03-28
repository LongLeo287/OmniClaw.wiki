<div align="center">

# 🧹 Quy Trình Hủy Diệt (Deep Cleaning Protocol)

> **Phân Loại Tài Liệu: Tiêu Chuẩn Bảo Mật (Security Standard)**
> 
> Đặc tả luồng hoạt động của Daemon tử thần `aios_deep_cleaner.py`. Cỗ máy dọn dẹp không để lại bất kỳ dấu vết nào sau mỗi phiên làm việc.

</div>

---

## 1. Nguyên Lý "Bóng Ma" (Ephemeral Principle)

Hệ thống AI OS sinh ra hàng tá file tạm, cache, và biến môi trường trong quá trình chạy. Nếu Sếp tắt máy đột ngột, những dữ liệu này có thể trở thành lỗ hổng bảo mật. 
Quy trình Hủy Diệt đảm bảo rằng: **Khi phiên làm việc kết thúc, mọi thứ quay về hư vô.**

---

## 2. Các Mục Tiêu Tiêu Hủy

Daemon `aios_deep_cleaner.py` sẽ tự động kích hoạt khi nhận được tín hiệu đóng Terminal hoặc lệnh `aios --clean`:

*   **Hộp Cát Tạm Thời (`/.aios_temp`):** Xóa trắng (rm -rf) toàn bộ ảnh tạo dở, file PDF đang cào, hoặc code đang chạy thử nghiệm.
*   **Trí Nhớ Ngắn Hạn:** Xóa sổ file `working_memory.db` (chỉ giữ lại Trí nhớ dài hạn Graph RAG).
*   **Giải Phóng RAM:** Ép hệ điều hành thu hồi (Teardown) toàn bộ RAM của các Tier-2 Plugins đang ngủ đông.

---

## 3. Cắt Xén Lịch Sử Git (Sanitize Commits)

Đây là tính năng tàn nhẫn nhất của Dept 22 phối hợp với Cleaner:
Nếu hệ thống phát hiện trong phiên làm việc vừa rồi, AI vô tình `git commit` một file có chứa thông tin nhạy cảm, Cleaner sẽ chạy kịch bản:

```bash
git filter-repo --path-match <file_lộ_mật> --invert-paths --force
```
Lịch sử Git cục bộ sẽ bị viết lại hoàn toàn, băm nát bằng chứng trước khi Sếp kịp Push lên GitHub.

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
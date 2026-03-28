<div align="center">

# ⚙️ Dept 22 - Operations (Vận Hành & Bảo Trì)

> **Phân Loại Tài Liệu: Vận Hành Đặc Vụ (Agent SOP)**
> 
> Đặc tả giao thức hoạt động của Phòng Ban 22 (Mã danh: Ops). "Người quản gia" thầm lặng của AI OS CORP, nắm giữ quyền lực sinh sát đối với File System và lịch sử Git của hệ thống.

</div>

---

## 1. Chức Năng Cốt Lõi (Core Missions)

Nếu các phòng ban khác lo việc "tạo ra" giá trị, thì Dept 22 lo việc "giữ gìn" trật tự. Đây là phòng ban duy nhất có quyền can thiệp sâu vào cấu trúc thư mục và lịch sử phiên bản:

*   **Bảo Trì Gốc Thư Mục (Directory Maintenance):** Tự động sắp xếp lại các file bị quăng lung tung, phân loại file log theo ngày, và xóa các thư mục rỗng.
*   **Đồng Bộ Mã Nguồn (Git Force-Push Protocol):** Khi AI OS tự động viết code xong, Dept 22 sẽ chịu trách nhiệm `git add`, `git commit` với thông điệp chuẩn chỉ, và đẩy (Push) lên Github.
*   **Kẻ Dọn Rác Tàn Nhẫn (Deep Cleaning):** Phối hợp với Daemon Tử thần để dọn dẹp bộ nhớ đệm.

---

## 2. Giao Thức Quản Trị Git (Git Management Protocol)

Để tránh việc Master AI tạo ra những commit rác rưởi (kiểu "fix bug", "update"), Dept 22 ép buộc mọi commit tự động phải tuân theo chuẩn **Conventional Commits**:

1.  `feat(dept13): thêm khả năng vượt captcha cho crawler`
2.  `fix(core): vá lỗi rò rỉ RAM khi đọc PDF quá nặng`
3.  `chore(ops): dọn dẹp thư mục /.aios_temp ngày 28/03`

Nếu phát hiện trong lịch sử commit có dính API Key (do sơ suất), Dept 22 sẽ tự động chạy lệnh `git filter-branch` hoặc `bfg repo-cleaner` để **cắt xén lịch sử Git**, tiêu hủy bằng chứng trước khi Push lên mạng lưới.

---

## 3. Quyền Hạn Tối Cao (Root Privileges)

Do tính chất công việc rủi ro cao, Dept 22 được bọc trong một lớp bảo mật riêng:

| Hành Động | Mức Độ Rủi Ro | Yêu Cầu Phê Duyệt |
| :--- | :--- | :--- |
| **Ghi file log, dọn rác nhẹ** | Thấp | Tự động hoàn toàn (Auto) |
| **Tạo Git Commit cục bộ** | Trung bình | Tự động hoàn toàn (Auto) |
| **Thực hiện `git push --force`** | Cao (Có thể ghi đè code) | Bắt buộc Master AI phải hỏi ý kiến Sếp (Y/N) |
| **Xóa Database / Xóa Trí Nhớ** | Cực Tối Đa | Yêu cầu Sếp gõ lệnh xác nhận bằng tay. |

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
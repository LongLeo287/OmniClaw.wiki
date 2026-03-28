<div align="center">

# 🚀 Cỗ Máy Khởi Động (Universal Bootstrapper)

> **Phân Loại Tài Liệu: Tiện Ích Lõi (Core Utility)**
> 
> Trình tự tự động hóa tối cao của Tập đoàn. Một thao tác duy nhất để biến bất kỳ chiếc máy tính "trắng" nào thành một trạm điều khiển AI OS hoàn chỉnh.

</div>

---

## 1. Vấn Đề Của Các Dự Án Nguồn Mở

Thông thường, để chạy một dự án AI Agent phức tạp, người dùng phải tự cài đặt Python, cấu hình Virtual Environment, cài NodeJS, `npm install`, thiết lập biến môi trường `.env`... Quá trình này rất dễ sinh lỗi và gây nản lòng.

AI OS CORP giải quyết triệt để bằng **Universal Bootstrapper**.

---

## 2. Thiết Quân Luật `aios`

Sếp chỉ cần gõ đúng một từ khóa vạn năng trên Terminal (hoặc click đúp vào file `aios.bat` trên Windows):

```bash
aios
```

Ngay lập tức, Hệ thống sẽ thực hiện Chuỗi phản ứng dây chuyền (Chain Reaction) mà không cần Sếp can thiệp:

| Trình Tự | Hành Động Của Bootstrapper | Mục Đích Thực Thi |
| :--- | :--- | :--- |
| **01. Rà Soát (Health Check)** | Quét máy tính Local | Kiểm tra xem đã có Python, Node.js, Git chưa. Nếu thiếu, tự động tải và cài đặt (Silently). |
| **02. Xây Tổ (Environment)** | Kích hoạt `.venv` | Tạo môi trường ảo cục bộ, cài đặt mớ thư viện khổng lồ (`requirements.txt`, `package.json`) trong im lặng. |
| **03. Bơm Tiêm (IDE Injection)** | Quét thư mục VSCode / Cursor | Tự động cài cắm (Inject) các Extensions cần thiết và file `.vscode/settings.json` để ép IDE tuân theo luật của AI OS. |
| **04. Đánh Thức (Wake Up)** | Nạp Model & MCP | Khởi động máy chủ cục bộ, gọi các Đặc vụ (Agents) dậy và hiển thị Bảng điều khiển (Dashboard) đón lệnh của Sếp. |

---

## 3. Khôi Phục Cài Đặt Gốc (Factory Reset)

Nếu hệ thống bị xung đột do Sếp cài nhầm thư viện hoặc file tạm quá lớn, Bootstrapper cung cấp một cỗ máy dọn dẹp cấp độ sâu:

```bash
aios --clean
```

Lệnh này sẽ **xóa sạch mọi tệp tin Cache, hủy môi trường ảo cũ, và xây lại toàn bộ AI OS từ đống tro tàn** chỉ trong 30 giây, trả lại một hệ thống nguyên thủy và sạch sẽ 100%.

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
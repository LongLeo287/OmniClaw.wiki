<div align="center">

# 🔭 Dept 13 - Nova Research (Tình Báo & Nghiên Cứu)

> **Phân Loại Tài Liệu: Vận Hành Đặc Vụ (Agent SOP)**
> 
> Đặc tả giao thức hoạt động của Phòng Ban 13 (Mã danh: Nova). Đây là "Con mắt" của AI OS CORP, chuyên trách việc săn lùng dữ liệu web, đọc tài liệu chuyên sâu và đúc kết tri thức.

</div>

---

## 1. Chức Năng Cốt Lõi (Core Missions)

Dept 13 không chỉ đơn thuần là tìm kiếm Google. Nó là một cỗ máy cào dữ liệu (Web Scraper) và phân tích ngữ nghĩa bậc cao:

*   **Cào Dữ Liệu Đa Lớp (Deep Scraping):** Truy cập và trích xuất nội dung từ các trang web phức tạp (vượt qua Captcha cơ bản, xử lý trang web render bằng JavaScript).
*   **Nghiên Cứu Chéo (Cross-Referencing):** Tự động đối chiếu thông tin từ nhiều nguồn khác nhau (Reddit, GitHub Issues, Documentations) để xác minh tính chính xác của một vấn đề kỹ thuật.
*   **Đúc Kết Tri Tuệ (Knowledge Distillation):** Biến một mớ hỗn độn hàng chục trang web thành một báo cáo ngắn gọn, chuẩn Markdown, chỉ giữ lại "thịt" và loại bỏ "rác".

---

## 2. Chuẩn Đầu Ra KIs (Knowledge Items)

Mục tiêu tối thượng của Dept 13 không phải là trả về đường link, mà là tạo ra các **KIs (Knowledge Items)** để bơm thẳng vào Hệ thống Trí nhớ (Graph RAG).

Một file KI tiêu chuẩn do Dept 13 xuất ra phải có cấu trúc khắt khe như sau:

1.  **Siêu Dữ Liệu (Metadata):** Ngày cào, Nguồn gốc URL, Độ tin cậy của nguồn.
2.  **Tóm Tắt Khái Niệm (TL;DR):** Giải thích vấn đề trong 3 câu.
3.  **Dữ Liệu Thô Đã Tinh Chế (Cleaned Payload):** Các đoạn Code Snippets, bảng biểu, hoặc thông số kỹ thuật đã được lọc sạch thẻ HTML.
4.  **Mối Liên Hệ (Relations):** Liên kết tri thức này với các dự án hiện có của Sếp.

---

## 3. Tham Số I/O (Đầu Vào / Đầu Ra)

| Giao Thức | Tham Số Kỹ Thuật | Phụ Thuộc (Dependencies) |
| :--- | :--- | :--- |
| **Input (Nhận)** | Từ khóa (Query), Danh sách URL mục tiêu, hoặc Chủ đề nghiên cứu tổng quát. | N/A |
| **Output (Trả)** | Báo cáo Markdown tổng hợp, hoặc tệp `.json` chứa các KIs đã đóng gói. | N/A |
| **Công Cụ (Tools)** | Sử dụng `Firecrawl` (Tier-1) để cào Web, `Serper API` để tìm kiếm tốc độ cao. | Cần cấp phát Internet Access tạm thời. |

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
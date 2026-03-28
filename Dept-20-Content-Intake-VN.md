<div align="center">

# 🗜️ Dept 20 - Content Intake (Nhồi & Ép Dữ Liệu)

> **Phân Loại Tài Liệu: Vận Hành Đặc Vụ (Agent SOP)**
> 
> Đặc tả giao thức hoạt động của Phòng Ban 20 (Mã danh: CIV - Content Intake Valve). Cỗ máy nghiền dữ liệu khổng lồ của AI OS, chuyên biến mọi định dạng file thô kệch thành chuẩn Markdown tinh khiết cho Master AI đọc hiểu.

</div>

---

## 1. Chức Năng Cốt Lõi (Core Missions)

Master AI (Claude, Gemini) rất thông minh, nhưng chúng "tiêu hóa" tốt nhất là văn bản thuần túy (Plain Text/Markdown). Dept 20 đóng vai trò là "Hệ tiêu hóa" của toàn bộ Tập đoàn:

*   **Nghiền Nát PDF (PDF Parsing):** Trích xuất text từ các báo cáo khoa học, sách hướng dẫn (Manuals) hàng ngàn trang, bóc tách bảng biểu và loại bỏ header/footer thừa.
*   **Chuyển Đổi Hàng Loạt (Batch Conversion):** Nhận một thư mục chứa hỗn lốn file `.docx`, `.xlsx`, `.csv`, `.html` và đồng loạt ép chúng sang định dạng `.md`.
*   **Tiêu Chuẩn Hóa Mã Nguồn (Code Normalization):** Đọc các file code, tự động gắn tag ngôn ngữ (ví dụ: \`\`\`python) và loại bỏ các khoảng trắng thừa để tiết kiệm Token cho Sếp.

---

## 2. Pipeline Chuyển Đổi (The Intake Pipeline)

Khi Sếp ném một mớ tài liệu vào hệ thống, Dept 20 sẽ chạy qua dây chuyền 3 bước khép kín:

```mermaid
graph LR
    A["Dữ Liệu Thô (PDF, Word, HTML)"] -->|Bước 1| B("Bộ Trích Xuất - Extractor")
    B -->|Bước 2| C("Bộ Lọc Nhiễu - Noise Filter")
    C -->|Bước 3| D["Markdown Tinh Khiết"]
    D -.->|Lưu trữ| E[("Graph RAG Memory")]
```

*   **Bước 1:** Dùng các thư viện chuyên dụng (PyMuPDF, BeautifulSoup) để bóc tách text thô.
*   **Bước 2:** Chạy thuật toán Heuristic để vứt bỏ các menu điều hướng web, quảng cáo, số trang, và các ký tự rác (Mojibake).
*   **Bước 3:** Format lại chuẩn Markdown (tạo heading `#`, tạo bảng `|---|`, tạo list `*`) và xuất xưởng.

---

## 3. Tham Số I/O (Đầu Vào / Đầu Ra)

| Giao Thức | Tham Số Kỹ Thuật | Định Dạng Dữ Liệu |
| :--- | :--- | :--- |
| **Input (Nhận)** | Đường dẫn File đơn lẻ (File Path) hoặc Đường dẫn Thư mục (Directory Path). | Đa định dạng (Mixed) |
| **Output (Trả)** | Chuỗi Markdown siêu sạch, đã được tối ưu hóa Token. | `.md` / `String` |
| **Giới Hạn** | Tối đa 500MB/file để tránh nghẽn RAM Local. Nếu lớn hơn, tự động chia nhỏ (Chunking). | Báo cáo lỗi nếu vượt rào. |

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
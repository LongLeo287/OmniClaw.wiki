<div align="center">

# 🧠 Hệ Thống Trí Nhớ (Cognitive Memory)

> **Phân Loại Tài Liệu: Lõi Cấp 2 (Level-2 Core)**
> 
> Đặc tả hệ thống lưu trữ và truy xuất ngữ cảnh dài hạn (Long-term Memory) của AI OS, ứng dụng công nghệ Graph RAG để giúp các Đặc vụ (Agents) ghi nhớ các phiên làm việc trong quá khứ mà không vi phạm nguyên tắc Zero-Trust.

</div>

---

## 1. Cơ Chế Graph RAG (Đồ Thị Tri Thức)

Thay vì chỉ dùng Vector Database thông thường (dễ bị trôi ngữ cảnh), AI OS CORP sử dụng cấu trúc **Graph RAG** (được hậu thuẫn bởi kiến trúc `LightRAG`).

* **Thực Thể & Mối Quan Hệ (Entities & Relations):** Mọi dữ liệu Sếp nạp vào (Code, tài liệu, lịch sử chat) đều được AI OS bóc tách thành các "Thực thể" (Ví dụ: `Sếp`, `Dự án X`, `API Key Y`) và nối chúng lại bằng các "Mũi tên quan hệ".
* **Truy Xuất Phi Tuyến Tính:** Khi Sếp hỏi *"Tuần trước tôi đã dặn cấu hình cái gì cho Dự án X?"*, hệ thống không tìm kiếm theo từ khóa, mà nó sẽ dò dọc theo mạng lưới đồ thị để lôi ra chính xác chuỗi sự kiện liên quan.

---

## 2. Phân Cấp Trí Nhớ (Memory Tiers)

Để tối ưu hóa tốc độ và bảo mật, Trí nhớ của AI OS được chia làm 2 tầng:

1.  **Trí Nhớ Ngắn Hạn (Working Memory):** Lưu trực tiếp trên RAM trong một Phiên làm việc (Session). Chứa các ngữ cảnh giao tiếp hiện tại, API Keys tạm thời. Sẽ bị xóa sổ hoàn toàn (Flush) khi tắt Terminal.
2.  **Trí Nhớ Dài Hạn (Cold Storage):** Lưu trữ dưới dạng các tệp `.graphml` và SQLite cục bộ. Chỉ chứa **Trí tuệ đúc kết (Knowledge Items)**, tuyệt đối không lưu thông tin nhạy cảm (Passwords, Keys).

---

## 3. Luồng Ghi/Đọc Trí Nhớ

```mermaid
graph LR
    A[Lệnh của Sếp] --> B{AI OS Router}
    B -->|Bước 1: Quét Đồ Thị| C[(Cơ sở dữ liệu Graph RAG)]
    C -.->|Bước 2: Bơm Ngữ Cảnh Dài Hạn| B
    B -->|Bước 3: Gửi Lệnh + Ngữ Cảnh| D[Master AI / LLM]
    D -.->|Bước 4: Cập Nhật Trí Nhớ Mới| C
```

---

## 4. Bảo Mật Cục Bộ (Local Privacy)

* Toàn bộ Đồ thị Trí nhớ được mã hóa và khóa cứng trong thư mục gốc của ổ cứng Local.
* Các Đặc vụ không được phép mang khối dữ liệu này gọi ra bất kỳ API bên ngoài nào (như OpenAI hay Anthropic) mà chỉ trích xuất các Node (điểm nối) thực sự cần thiết để tiết kiệm Token và tránh rò rỉ.

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
<div align="center">

# 🛡️ Lá Chắn Không Gian (Zero-Trust Model)

> **Phân Loại Tài Liệu: Tiêu Chuẩn Bảo Mật (Security Standard)**
> 
> Quy định sống còn của AI OS CORP về việc cách ly dữ liệu cục bộ (Local Data) khỏi môi trường Internet, đảm bảo tuyệt đối không có dữ liệu nhạy cảm nào bị tuồn ra ngoài.

</div>

---

## 1. Triết Lý Không Tin Tưởng (Zero-Trust Philosophy)

AI OS vận hành dựa trên nguyên tắc: **Không tin tưởng bất kỳ API bên ngoài nào, kể cả OpenAI, Anthropic hay Google.** 

Các Master AI (LLMs) chỉ được xem là "Bộ não suy luận" mù lòa. Chúng chỉ được phép nhận chính xác những đoạn text đã được gạn lọc để xử lý, chứ không bao giờ được cấp quyền đọc toàn bộ ổ cứng Local của Sếp.

---

## 2. Giao Thức Cách Ly (Isolation Protocol)

Để hiện thực hóa Lá Chắn Không Gian, mọi Đặc vụ (Agent) phải tuân thủ 3 lớp rào cản:

1.  **Dữ liệu Mật mã hóa tĩnh:** Các file nhạy cảm (như file `.env` chứa API Key, file mật khẩu) không bao giờ được đưa vào vector database để RAG đọc.
2.  **Cấm Gửi Nguyên Tệp (No-Payload-Upload):** Khi Sếp yêu cầu AI "Tóm tắt file Excel tài chính này", hệ thống sẽ chạy Python cục bộ để đọc các con số, biến nó thành đoạn text rút gọn, rồi mới gửi đoạn text đó cho Master AI tóm tắt. Khung dữ liệu gốc không bao giờ rời khỏi máy.
3.  **Tường Lửa Đặc Vụ (Agent Firewall):** Bất kỳ lệnh `requests.post()` hoặc `curl` nào từ các Đặc vụ trỏ ra ngoài Internet đều bị Dept 10 (Strix Security) giám sát. Nếu phát hiện payload có chứa chuỗi mã giống API Key, quá trình bị `KILL` ngay lập tức.

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
<div align="center">

# 🛡️ Dept 10 - Strix Security (An Ninh & Kiểm Duyệt)

> **Phân Loại Tài Liệu: Vận Hành Đặc Vụ (Agent SOP)**
> 
> Đặc tả giao thức hoạt động của Phòng Ban 10 (Mã danh: Strix). Đây là "Lá chắn thép" của AI OS CORP, chịu trách nhiệm rà soát mọi dòng code từ bên ngoài trước khi cho phép nạp vào hệ điều hành lõi.

</div>

---

## 1. Chức Năng Cốt Lõi (Core Missions)

Trong một hệ thống tự trị, các Đặc vụ khác có thể tự động tải về các đoạn script hoặc thư viện từ Internet. Dept 10 sinh ra để giám sát hành vi này:

*   **Kiểm Duyệt Mã Độc (Static Analysis):** Quét tĩnh mọi file `.py`, `.js`, `.sh` được tải về để tìm các hàm nguy hiểm (như `os.system('rm -rf')` hoặc các lệnh gọi lén ra mạng bên ngoài).
*   **Cách Ly Hộp Cát (Sandboxing):** Ép các đoạn code khả nghi chạy thử trong một môi trường cách ly (Docker container hoặc restricted subprocess) để quan sát hành vi trước khi duyệt.
*   **Bảo Vệ Khóa Bí Mật (Secret Sweeping):** Rà soát liên tục để đảm bảo không một Agent nào lỡ ghi API Keys (OpenAI, Anthropic) vào log file hoặc Git commit.

---

## 2. Luồng Thực Thi SOP (Standard Operating Procedure)

Khi một Đặc vụ (ví dụ Dept 13) yêu cầu nạp một Repo Github lạ vào hệ thống, luồng kiểm duyệt diễn ra như sau:

```mermaid
sequenceDiagram
    participant D13 as Dept 13 (Research)
    participant D10 as Dept 10 (Strix)
    participant Core as AI OS Kernel
    
    D13->>D10: Gửi yêu cầu nạp thư viện "X" từ Github
    D10->>D10: Chạy quét tĩnh (AST Parsing) tìm mã độc
    alt Phát hiện rủi ro (Malicious)
        D10-->>D13: 🚫 TỪ CHỐI (Cảnh báo đỏ)
        D10->>Core: Ghi log vi phạm bảo mật
    else An toàn (Clean)
        D10->>D10: Chạy Sandbox Test thử nghiệm
        D10-->>D13: ✅ CẤP PHÉP NẠP
        D10->>Core: Mở khóa quyền truy cập File System cho thư viện "X"
    end
```

---

## 3. Tham Số I/O (Đầu Vào / Đầu Ra)

| Giao Thức | Tham Số Kỹ Thuật | Định Dạng Dữ Liệu |
| :--- | :--- | :--- |
| **Input (Nhận)** | Đường dẫn thư mục, URL Repo, hoặc Chuỗi Code Raw | `String` / `Path` |
| **Output (Trả)** | Trạng thái (PASS/FAIL), Danh sách cảnh báo (Warnings), Điểm tin cậy (Trust Score 1-100) | `JSON` |
| **Quyền Trượng** | Có quyền `KILL_PROCESS` (Tắt ngang Đặc vụ khác nếu phát hiện vi phạm Zero-Trust). | `Root Level` |

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
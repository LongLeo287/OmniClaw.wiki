<div align="center">

# 🤖 Xây Dựng Đặc Vụ Mới (Custom Agent Framework)

> **Phân Loại Tài Liệu: Hướng Dẫn Kỹ Sư (Developer Guide)**
> 
> Khung tiêu chuẩn (Framework) để tạo ra một Phòng ban (Agent) hoàn toàn mới, trang bị công cụ riêng và cấy ghép nó vào mạng lưới định tuyến của Master AI.

</div>

---

## 1. Nguyên Tắc Thiết Kế Đặc Vụ

Mọi Đặc vụ trong Tập đoàn AI OS CORP đều phải tuân thủ nghiêm ngặt 3 quy tắc:
1.  **Single Responsibility:** Mỗi phòng ban chỉ làm một việc duy nhất (Ví dụ: Chỉ vẽ hình, chỉ dịch thuật).
2.  **Stateless:** Không lưu trữ dữ liệu rác trong biến toàn cục (Global Variables). Xong việc là phải xóa.
3.  **Kế Thừa BaseAgent:** Phải bọc trong Class tiêu chuẩn của hệ thống để Router có thể gọi hàm thống nhất.

---

## 2. Khởi Tạo Cấu Trúc Thư Mục

Để lập một phòng ban mới (ví dụ: `Dept 99 - Image Generation`), Sếp tạo thư mục theo chuẩn sau:

```text
aios-local/
└── agents/
    └── dept_99_image/
        ├── __init__.py
        ├── agent.py        # Class kế thừa BaseAgent
        ├── tools.py        # Các hàm gọi API/Local Models
        └── prompt.md       # System Prompt định hình tính cách
```

---

## 3. Mẫu Code Tiêu Chuẩn (Boilerplate)

Sếp mở file `agent.py` và triển khai bộ khung dưới đây:

```python
from core.base_agent import BaseAgent
from .tools import generate_image_tool

class ImageAgent(BaseAgent):
    def __init__(self):
        super().__init__(
            name="Dept 99 - Image Generation",
            role="Chuyên gia tạo ảnh Studio",
            goal="Biến prompt văn bản thành hình ảnh cực nét",
            tools=[generate_image_tool] # Gọi tool từ Tier-2
        )
    
    def execute(self, task_input: str) -> str:
        # 1. Gọi đồ nghề (Tools)
        result_path = self.run_tool(task_input)
        
        # 2. Xóa rác, giải phóng RAM
        self.teardown()
        
        # 3. Trả kết quả chuẩn Markdown cho Master AI
        return f"![Ảnh Sếp Yêu Cầu]({result_path})"
```

---

## 4. Đăng Ký Vào Router Trung Tâm

Sau khi viết xong Đặc vụ, Sếp phải khai báo nó để Hệ Điều Hành biết đến sự tồn tại của phòng ban này. 
Mở file `core/router.py`, thêm từ khóa của Đặc vụ vào hàm phân luồng:

```json
{
  "intent": "generate_image",
  "trigger_keywords": ["vẽ", "tạo ảnh", "render"],
  "route_to": "Dept_99"
}
```
Khởi động lại bằng lệnh `aios` là Sếp đã có thêm một nhân viên đắc lực!

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
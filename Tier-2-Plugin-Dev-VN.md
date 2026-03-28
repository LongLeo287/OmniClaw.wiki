<div align="center">

# 🔌 Phát Triển Tier-2 Plugin (Lazy-Load)

> **Phân Loại Tài Liệu: Hướng Dẫn Kỹ Sư (Developer Guide)**
> 
> Hướng dẫn đóng gói một đoạn mã (Python/NodeJS) thành công cụ ngoại vi Tier-2, tuân thủ nguyên tắc "Gọi thì lên, Xong thì biến" để tiết kiệm RAM tối đa.

</div>

---

## 1. Tại Sao Không Code Thẳng Vào Core?

Nếu Sếp nhét hàng trăm thư viện (như `OpenCV`, `TensorFlow`, `Puppeteer`) vào lõi hệ thống, máy tính sẽ tràn RAM ngay khi khởi động. 
Giải pháp là bọc chúng lại thành các **Tier-2 Plugins**. AI OS chỉ tải chúng vào RAM khi Sếp thực sự ra lệnh dùng đến.

---

## 2. Cấu Trúc File Tiêu Chuẩn

Mỗi Plugin Tier-2 là một thư mục độc lập nằm trong `/plugins/tier2/`. Ví dụ, một plugin nén ảnh:

```text
aios-local/
└── plugins/
    └── tier2/
        └── image_compressor/
            ├── reqs.txt          # Chứa thư viện siêu nhẹ cần thiết
            ├── main.py           # Logic chính
            └── aios_manifest.json # Thẻ căn cước khai báo với AI OS
```

---

## 3. Quy Tắc Giải Phóng RAM (Teardown Rules)

Khi Sếp code file `main.py` cho Plugin, bắt buộc phải có hàm `cleanup()` ở cuối luồng thực thi:

```python
import sys
import gc

def process_image(img_path):
    # Logic xử lý nặng nề ở đây...
    pass

if __name__ == "__main__":
    result = process_image(sys.argv[1])
    
    # ⚠️ BẮT BUỘC: Xóa biến và ép gom rác trước khi thoát
    del result
    gc.collect() 
    sys.exit(0) # Trả lại quyền điều khiển và RAM cho Hệ điều hành
```

Khi Process này kết thúc (`exit 0`), AI OS Kernel sẽ hiểu là nhiệm vụ đã xong và tự động "rút phích cắm", giải phóng hoàn toàn lượng RAM mà plugin vừa chiếm dụng.

<br>

**[⬅️ Quay Lại Trang Chủ Tiếng Việt (Home VN)](Home-VN)**
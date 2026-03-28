<div align="center">

# 🌐 Dept 13: Nghiên Cứu Nova

> **Phân Loại Tài Liệu: Vận Hành Cấp 2 (Level-2 Operations)**
> 
> Trang này định nghĩa các thông số của Dept 13, đơn vị thu thập tình báo chính của **Tập đoàn OmniClaw**, chịu trách nhiệm giao tiếp với mạng internet bên ngoài.

</div>

---

## 1. Nhiệm Vụ Hoạt Động

Dept 13 là cầu nối duy nhất được phép tiếp xúc với thế giới bên ngoài của Tập đoàn. Khi Master Router cần thông tin theo thời gian thực, dữ liệu thị trường hoặc tài liệu từ một URL, nó sẽ triển khai Dept 13. Để duy trì Zero-Trust, Dept 13 bị nhốt trong hộp cát (sandbox) nghiêm ngặt và cách ly khỏi trí nhớ đồ thị lõi.

## 2. Kho Vũ Khí Plugin Tier-2

Dept 13 dựa vào các plugin Tier-2 chuyên dụng được "tải lười" (chỉ bật khi gọi):

| Tên Plugin | Mục Đích | Yêu Cầu Hủy Diệt |
| :--- | :--- | :--- |
| `Playwright_Headless` | Vượt captcha cơ bản, kết xuất các trang web nặng JavaScript. | Bắt buộc Xóa RAM |
| `BeautifulSoup_Extract` | Cào nhanh HTML tĩnh chuyển đổi thành Markdown thuần. | Không (Rất nhẹ) |
| `Firecrawl_API` | Cào sâu đa trang phức tạp và lập bản đồ trang web (Sitemap). | Giới hạn Rate Limit |

## 3. Luồng Khai Thác Dữ Liệu

```mermaid
flowchart LR
    ROUTER{"Master Router"} -->|"Cung cấp URL"| D13["Dept 13 (Nghiên Cứu)"]
    D13 -->|"Khởi động"| PLUG["Playwright (Tier-2)"]
    PLUG -->|"Cào dữ liệu"| WEB(("Internet Bên Ngoài"))
    WEB -->|"HTML Thô"| PLUG
    PLUG -->|"Làm sạch thành Markdown"| TEMP[("/.omniclaw_temp/scrape.md")]
    TEMP -->|"Đọc & Nén"| D13
    D13 -->|"Trả Ngữ cảnh"| ROUTER
```

<br>

**[⬅️ Quay lại Trang Chủ Tiếng Việt](Home-VN)**
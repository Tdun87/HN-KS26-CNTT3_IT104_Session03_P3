| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
| --- | --- | --- | --- | --- |
| A | 0, vì toàn `div` | 0 vùng | 0 lỗi, 0 cảnh báo | Giống bản B |
| B | 5 vùng (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) | 5 vùng: `banner`, `navigation`, `main`, `complementary`, `contentinfo` | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 4 vùng (mất `contentinfo`) | 4 vùng: `banner`, `navigation`, `main`, `complementary` | 0 lỗi, 0 cảnh báo | Giống bản B |

### Câu 3
- Bản C đặt `<footer>` lồng trong `<main>` (và `<aside>` trong `<article>`) nên `<footer>` mất vai trò chân trang (`contentinfo`), làm hụt 1 vùng so với bản B.
- Trình kiểm W3C chỉ soát lỗi cú pháp viết thẻ đúng hay sai (cả 3 bản đều không lỗi cú pháp), chứ không chấm cấu trúc vùng trong cây trợ năng.

### Câu 4
- **Bản giữ lại:** Chọn **bản B** vì đặt các thẻ ngữ nghĩa đúng vị trí con trực tiếp của `<body>`, cây trợ năng nhận đủ 5 vùng giúp người dùng trình đọc màn hình dễ điều hướng.
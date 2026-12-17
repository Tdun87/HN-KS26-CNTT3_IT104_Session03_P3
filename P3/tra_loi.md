| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
| --- | --- | --- | --- | --- |
| A | 0, vì toàn `div` | 0 vùng | 0 lỗi, 0 cảnh báo | Giống bản B |
| B | 5 vùng (`banner`, `navigation`, `main`, `complementary`, `contentinfo`) | 5 vùng: `banner`, `navigation`, `main`, `complementary`, `contentinfo` | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3 vùng (mất `complementary`, `contentinfo`) | 3 vùng: `banner`, `navigation`, `main` | 0 lỗi, 0 cảnh báo | Giống bản B |

### Câu 3
- Bản C đặt `<aside>` nằm trong `<article>` nên mất vai trò `complementary`, và đặt `<footer>` nằm trong `<main>` nên mất vai trò `contentinfo`, khiến bản C chỉ còn 3 vùng so với 5 vùng của bản B.
- Trình kiểm W3C chỉ soát lỗi cú pháp viết thẻ đúng hay sai (cả 3 bản đều không lỗi cú pháp), chứ không chấm cấu trúc vùng trong cây trợ năng.

### Câu 4
- **Bản giữ lại:** Chọn **bản B** vì đặt các thẻ ngữ nghĩa đúng vị trí con trực tiếp của `<body>`, cây trợ năng nhận đủ 5 vùng giúp người dùng trình đọc màn hình dễ điều hướng.
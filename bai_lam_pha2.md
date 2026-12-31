# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 07
- **Họ tên:VU DINH BINH**
- **Lớp:CNTT2**
- **Link repository:https://github.com/binhbanhbao2008/HN-K26-CNTT2-GDWEB-H01**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):GEMINI**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:https://gemini.google.com/app/7910ba0e46742b6e**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tochanh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | img { width: 100%; height: 300px; }|Mọi bề rộng (320px–1400px): ảnh bị ép cứng chiều cao 300px, dễ méo/bóp tỷ lệ thay vì giữ tỷ lệ tự nhiên theo khung chứa. |Đổi thành max-width: 100%; height: auto;. |
| 2 |@media (min-width: 1024px) đặt trước @media (min-width: 768px) |Từ 1024px trở lên (1024px–1400px): nhánh 768px nằm sau có cùng độ ưu tiên nên ghi đè quy tắc của 1024px. |Đưa @media (min-width: 768px) lên trước, @media (min-width: 1024px) xuống sau. |
| 3 |@media (min-width: 1024px) { .card { flex-basis: 33.33%; } } | Từ 1024px trở lên (1024px–1400px): không khớp giá trị 31% yêu cầu của đề; nếu kết hợp ghi đè ở trên còn thấy thẻ bị ép về 48% (2 thẻ/hàng thay vì 3 thẻ/hàng).| Đổi thành flex-basis: 31%;.|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)

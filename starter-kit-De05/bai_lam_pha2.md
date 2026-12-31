# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:Đỗ Duy Thành**
- **Lớp:CNTT2**
- **Link repository:https://github.com/ZaxDontCare/CNTT2_GDWeb_H01**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1. Ảnh sai tỉ lệ | Dòng 3–4, `width: 100%; height: 300px;` | Ở 390px hoặc 1280px, chiều rộng thay đổi nhưng chiều cao luôn là 300px. Ảnh có thể bị kéo méo và ảnh nhỏ có thể bị phóng to. | Thay cả hai dòng bằng `max-width: 100%; height: auto;` để ảnh co theo khung và giữ tỉ lệ gốc. |
| 2. Sai điểm ngắt | Dòng 15, `@media (min-width: 768)` thiếu đơn vị. | Từ 768px, kể cả ở 1280px, quy tắc 48% không có hiệu lực. Nếu thẻ gốc rộng 100%, mỗi hàng vẫn chỉ có 1 thẻ thay vì 2. | Sửa thành `@media (min-width: 768px)` và giữ `.card { flex-basis: 48%; }` bên trong. |
| 3. Bố cục cột bên bị đảo | Dòng 8, 12 và 23, mặc định dùng `row` và `width: auto`, từ 1024px lại dùng `column`. | Ở 390px và 768px, sidebar nằm cạnh nội dung, có thể gây tràn ngang. Ở 1280px, sidebar rộng 280px nhưng lại nằm dưới nội dung. | Mặc định dùng `.layout { flex-direction: column; }` và `.sidebar { width: 100%; }`. Trong khối từ 1024px, đổi sang `flex-direction: row;` và giữ `width: 280px;` ở dòng 27. |

## 4.9. Kiểm chứng bằng DevTools

### Đối chiếu với thiết kế Pha 2

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351 | Dự kiến không |
| 768px | 2 | 331,77 | Dự kiến không |
| 1280px | 2 | 403,19 | Dự kiến không |

Số thẻ trong thiết kế khớp yêu cầu 1 / 2 / 2 của mục 4.7. Chiều rộng thẻ lấy từ bản thiết kế, còn tình trạng cuộn ngang là dự kiến và chưa được xác nhận bằng DevTools.

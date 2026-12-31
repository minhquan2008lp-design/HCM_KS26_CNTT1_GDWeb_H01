# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:** HUỳnh Kế Minh Quân
- **Lớp:** HCM_KS26_CNTT1 
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Chat GPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b35c280-97d8-83ec-b81d-d318223cfcbc

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

4.8. Phản biện CSS do AI viết
Copy bảng này vào bài:
Lỗi	Dòng mã gây lỗi	Hậu quả (ở bề rộng nào, thấy gì)	Cách sửa
1	Dòng 4: height: 300px;	Ảnh có thể bị kéo méo do chiều cao cố định, đặc biệt khi ảnh có tỷ lệ khác nhau.	Đổi thành height: auto;
2	Dòng 12: @media (min-width: 1024px)	Ở 768px đến 1023px, thẻ vẫn chỉ có 2 thẻ mỗi hàng thay vì 3.	Đổi thành @media (min-width: 768px)
3	Dòng 17: @media (min-width: 768)	Thiếu đơn vị px, khiến trình duyệt bỏ qua media query. Header không chuyển sang nằm ngang ở màn hình từ 768px.	Đổi thành @media (min-width: 768px)

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

4.9. Kiểm chứng bằng DevTools
Bề rộng	Số thẻ trên hàng đầu	Chiều rộng thẻ đầu tiên (px)	Trang có cuộn ngang không
390px	1	358px (ước tính)	Không (dự kiến)
768px	3	235px (ước tính)	Không (dự kiến)
1280px	3	345px (ước tính)	Không (dự kiến)
Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Bố cục Responsive được thiết kế theo hướng Mobile-first. Ở màn hình 390px hiển thị 1 thẻ mỗi hàng, từ 768px trở lên hiển thị 3 thẻ mỗi hàng và Header chuyển sang nằm ngang.

Bố cục được thiết kế theo hướng Mobile-first. Ở màn hình nhỏ hiển thị 1 thẻ mỗi hàng, màn hình từ 768px hiển thị 3 thẻ mỗi hàng và header chuyển sang nằm ngang.

Lưu ý: Các chiều rộng trên là số ước tính từ CSS đã viết, chưa phải số đo DevTools thực tế. Mình không thể trực tiếp truy cập trang web đang chạy trên máy bạn để xác nhận thanh cuộn ngang.


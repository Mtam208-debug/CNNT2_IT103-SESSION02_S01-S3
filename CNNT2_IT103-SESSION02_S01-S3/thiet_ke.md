# Thiết kế bảng chi tiêu quỹ chung

## 1. Dữ liệu (hư cấu, tháng 11/2026)

| Ngày | Khoản chi | Người ứng | Số tiền |
|---|---|---|---|
| 05/11 | Tiền điện | A | 420.000 |
| 08/11 | Tiền nước | A | 90.000 |
| 12/11 | Mạng | B | 220.000 |
| 18/11 | Gạo | C | 150.000 |
| 25/11 | Gas | C | 170.000 |

Tổng: 420.000 + 90.000 + 220.000 + 150.000 + 170.000 = 1.050.000. Chia ba: 350.000 mỗi người.

## 2. Lý do gộp ô

- Người A ứng hai khoản liền nhau (điện 05/11, nước 08/11), nên ô "Người A" gộp 2 hàng (`rowspan="2"`).
- Người C ứng hai khoản liền nhau (gạo 18/11, gas 25/11), nên ô "Người C" gộp 2 hàng.
- Người B chỉ ứng một khoản, không gộp.
- Ở chân bảng, nhãn "Tổng..." và "Mỗi người góp..." chiếm 3 cột (`colspan="3"`) vì nhãn dài hơn một cột, số tiền nằm ở cột 4.

## 3. Lưới ô (4 cột: C1 Ngày, C2 Khoản chi, C3 Người ứng, C4 Số tiền)

Dấu `^` nghĩa là ô ở hàng trên trải xuống, hàng này không viết thẻ cho cột đó.

| Phần | Hàng | C1 | C2 | C3 | C4 | Số thẻ viết | Số cột chiếm |
|---|---|---|---|---|---|---|---|
| thead | 1 | th Ngày | th Khoản chi | th Người ứng | th Số tiền | 4 | 4 |
| tbody | 1 | 05/11 | Tiền điện | **Người A (rowspan 2)** | 420.000 | 4 | 4 |
| tbody | 2 | 08/11 | Tiền nước | ^ | 90.000 | 3 | 3 + 1 = 4 |
| tbody | 3 | 12/11 | Mạng | Người B | 220.000 | 4 | 4 |
| tbody | 4 | 18/11 | Gạo | **Người C (rowspan 2)** | 150.000 | 4 | 4 |
| tbody | 5 | 25/11 | Gas | ^ | 170.000 | 3 | 3 + 1 = 4 |
| tfoot | 1 | **th colspan 3: Tổng chi tháng 11** | (gộp) | (gộp) | 1.050.000 | 2 | 3 + 1 = 4 |
| tfoot | 2 | **th colspan 3: Mỗi người góp** | (gộp) | (gộp) | 350.000 | 2 | 3 + 1 = 4 |

Mọi hàng đều chiếm đúng 4 cột.

## 4. Bảng tự kiểm

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Đếm số cột mỗi hàng (thẻ viết + ô trải từ hàng trên + colspan) | Tự đếm bằng script Python nhỏ | Cả 8 hàng đều đủ 4 cột |
| Cố ý thêm thừa một ô ở hàng "Tiền nước" (hàng bị ô gộp trải xuống) | Trình kiểm W3C | *Điền sau khi tự chạy: dự kiến 1 cảnh báo về số cột; xóa ô thừa rồi kiểm lại* |
| Kiểm tệp cuối cùng | Trình kiểm W3C (file upload) | *Điền sau khi tự chạy: mục tiêu 0 lỗi, 0 cảnh báo* |
| Xem trang ở bề rộng 390 px | Trình duyệt, F12, chế độ thiết bị | *Điền sau khi tự xem: kiểm không có thanh cuộn ngang, 4 cột đọc được* |
| Cộng lại chân bảng | Tính tay | 420 + 90 + 220 + 150 + 170 = 1.050 nghìn; 1.050 chia 3 = 350 nghìn (đúng) |

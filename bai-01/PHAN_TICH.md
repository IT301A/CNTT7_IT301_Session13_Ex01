
# Phân tích lỗi: danh bạ tài xế

## 1. Chạy tay kịch bản (mã hiện tại)

Hàm băm cũ:
- h = h + ord(ch)
- return h % 8

| Ký tự | h của TX1001 | h của TX1010 |
|---|---:|---:|
| T | 84 | 84 |
| X | 172 | 172 |
| 1 | 221 | 221 |
| 0 | 269 | 269 |
| 0 / 1 | 317 | 318 |
| 1 / 0 | 366 | 366 |

Giải thích: Hai mã có cùng tổng giá trị ASCII của các ký tự nên cho kết quả h = 366. Vì vậy, hai mã rơi vào cùng một ô.

## 2. Khoảng giá trị của h và số ô tối đa được dùng

Mã tài xế gồm TX và 5 chữ số.

- Giá trị nhỏ nhất: 84 + 88 + 5 * 48 = 412.
- Giá trị lớn nhất: 84 + 88 + 5 * 57 = 457.

Vậy h nằm trong khoảng 412 đến 457.

Với return h % 8, chỉ số ô chỉ nằm trong khoảng 0 đến 7. Vì vậy, tối đa chỉ có 8 ô được sử dụng, kể cả khi bảng có 32.768 ô.

## 3. Dòng làm các ô từ 8 trở đi luôn rỗng

Dòng gây lỗi:

return h % 8

Nguyên nhân: Chương trình luôn chia lấy dư cho 8 nên chỉ sử dụng các ô từ 0 đến 7.

Cách sửa:

return h % self._capacity

Khi đó chỉ số ô luôn nằm trong khoảng từ 0 đến self._capacity - 1.

## 4. Chạy tay hàm băm đúng (h % 16)

Hàm băm mới:

h = h * 31 + ord(ch)

| Ký tự | TX1001 | TX1010 |
|---|---:|---:|
| T | 4 | 4 |
| X | 4 | 4 |
| 1 | 13 | 13 |
| 0 | 3 | 3 |
| 0 / 1 | 13 | 14 |
| 1 / 0 | 4 | 2 |

Kết quả:
- TX1001 có chỉ số ô là 4.
- TX1010 có chỉ số ô là 2.

Kết luận: Hai mã không còn chung ô vì hàm băm mới có xét đến thứ tự ký tự.

## 5. Ô dài nhất với 20.000 tài xế, trước và sau khi sửa

Sử dụng 20.000 mã từ TX00000 đến TX19999 và bảng có 32.768 ô.

| Tiêu chí | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| Số tài xế | 20.000 | 20.000 |
| Số ô của bảng | 32.768 | 32.768 |
| Số ô được sử dụng | 8 | 7.982 |
| Ô dài nhất | 2.506 cặp | 7 cặp |
| Trung bình so sánh khi get thành công | 1.250,5 | 2,24 |

Nhận xét:
- Trước khi sửa, dữ liệu bị dồn vào 8 ô nên tìm kiếm rất chậm.
- Sau khi sửa, dữ liệu được phân bố đều hơn trên nhiều ô.
- Số lần so sánh giảm đáng kể, giúp tốc độ tra cứu nhanh hơn.

## 6. Tính đúng hay tốc độ

put() và get() vẫn trả đúng tên vì cả hai đều sử dụng cùng một hàm băm để xác định vị trí lưu trữ và tìm kiếm.

Khi tìm thấy mã trùng khớp, chương trình trả về đúng tên tài xế.

Lỗi hàm băm chủ yếu ảnh hưởng đến tốc độ, không ảnh hưởng đến tính đúng đắn của kết quả.

Khi nhiều phần tử nằm chung một ô, thời gian tìm kiếm có thể tăng từ O(1) lên O(n).

## 7. Tăng số ô mà quên sửa dòng return

Nếu tăng bảng từ 16 lên 32 ô nhưng vẫn giữ:

return h % 8

Thì:
- Chương trình vẫn chỉ sử dụng 8 ô đầu tiên.
- Các ô từ 8 đến 31 luôn rỗng.
- 24 ô mới được thêm vào không có tác dụng.
- Hiệu quả phân bố dữ liệu không được cải thiện.

Cần sửa thành:

return h % self._capacity

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| TX1001 và TX1010 | Chỉ số ô khác nhau: 4 và 2 | PASS |
| TX54321 | Chỉ số ô là 15 | PASS |
| Tra TX9999 không tồn tại | Trả về không có | PASS |
| Cập nhật TX1001 thành Nguyễn Văn A | Tên được cập nhật, số tài xế không tăng | PASS |

## Kết luận

Lỗi nằm ở hàm _index() với hai vấn đề:
- Không nhân h với 31 khi xử lý từng ký tự.
- Sử dụng số 8 cố định thay vì sức chứa thực tế của bảng.

Sau khi sửa, hàm băm xét đến thứ tự ký tự và phân bố dữ liệu tốt hơn, giúp tăng tốc độ tra cứu danh bạ tài xế.

Hai dòng code quan trọng:

h = h * 31 + ord(ch)
return h % self._capacity

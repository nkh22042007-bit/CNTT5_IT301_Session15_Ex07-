# Phân tích lỗi: bảng Flash Sale

## 1. Chạy tay thêm 89

Bảng ban đầu `[49, 79, 99, 99, 149]`; sau `append(89)` là `[49, 79, 99, 99, 149, 89]`. `j = 4`.

| j | So sánh trong code cũ | Dịch | Bảng sau thao tác |
|---:|---|---|---|
| 4 | `149 >= 89` đúng | 149 từ ô 4 sang ô 5 | `[49,79,99,99,149,149]` |
| 3 | `99 >= 89` đúng | 99 từ ô 3 sang ô 4 | `[49,79,99,99,99,149]` |
| 2 | `99 >= 89` đúng | 99 từ ô 2 sang ô 3 | `[49,79,99,99,99,149]` |
| 1 | `79 >= 89` sai | Dừng | `[49,79,99,99,99,149]` |

Ô trống là `j + 1 = 2`, đặt 89 vào ô 2: `[49,79,89,99,99,149]`. Code cũ trả `j = 1`, lệch một ô so với vị trí thực tế 2. Lưu ý: với dữ liệu này bảng vẫn tăng dần; lỗi ở đây là giá trị trả về.

## 2. Thêm 29

Từ bảng ban đầu, sau `append(29)` là `[49,79,99,99,149,29]`, `j = 4`. Code cũ lần lượt dịch 149 (j=4), 99 (j=3), 99 (j=2), 79 (j=1). Khi j giảm về 0, điều kiện `j > 0` sai nên vòng lặp dừng mà không so sánh/dịch 49 ở ô 0. Giá 29 được đặt vào ô `j+1 = 1`, tạo `[49,29,79,99,99,149]`, không còn tăng dần. Phải cho phép `j == 0` được xét bằng điều kiện `j >= 0`.

## 3. Thêm 99 khi đã có hai món 99

Với bảng `[49,79,99,99,149]`, code cũ dịch 149 và cả hai món 99 do điều kiện `board[j] >= price`. Món mới được chèn ở ô 2, trước hai món 99 cũ. Theo quy tắc shop đăng trước được đứng trước, món mới phải ở ô 4, sau cả hai món 99. Đổi điều kiện dịch từ `>=` thành `>` để chỉ dịch món đắt hơn.

## 4. Lỗi vị trí trả về

Dòng `return j` trả về vị trí phần tử cuối cùng đã xét, không phải ô đặt món mới. Ô đặt món mới là `j + 1`, vì vậy phải trả `j + 1`. Khi bảng rỗng, sau append `j = -1`, vòng lặp không chạy; món được đặt ở ô `j+1 = 0`, nhưng `return j` trả -1.

## 5. Danh sách lỗi và dữ liệu làm lộ

Có 3 lỗi logic độc lập:

| Lỗi | Dòng/điều kiện cũ | Dữ liệu nhỏ nhất làm lộ |
|---|---|---|
| Không xét ô 0, làm chèn giá nhỏ nhất sai thứ tự | `j > 0` | `board=[2]`, `price=1` tạo `[2,1]` |
| Dịch cả món cùng giá, làm món mới đứng trước món cũ | `board[j] >= price` | `board=[1,1]`, `price=1`; món mới chen vào giữa thay vì đứng sau cả hai |
| Trả về chỉ số sai, lệch một ô; bảng rỗng trả -1 | `return j` | `board=[]`, `price=1`; món ở vị trí 0 nhưng hàm trả -1 |

## 6. Số phép so sánh khi thêm một món

Với bảng có n phần tử, phiên bản sửa thực hiện ít nhất 1 phép so sánh và nhiều nhất n phép so sánh. Ít nhất xảy ra khi giá mới lớn hơn hoặc bằng phần tử cuối (vòng lặp so sánh phần tử cuối rồi dừng). Nhiều nhất xảy ra khi giá mới nhỏ hơn mọi phần tử, vòng lặp xét lần lượt cả n phần tử. Nếu bảng rỗng thì có 0 phép so sánh.

## 7. So với xếp lại cả bảng

Chèn một lượt tận dụng việc bảng đã tăng dần: chỉ so sánh từ cuối về trái và dịch các phần tử cần thiết, không cần chạy lại thuật toán sắp xếp trên toàn bộ bảng. Trường hợp thêm giá lớn nhất chỉ cần 1 phép so sánh với phần tử cuối (bảng không rỗng), trong khi sắp xếp lại cả bảng vẫn phải duyệt/sắp xếp dữ liệu đã có.

## 8. Bộ dữ liệu thử

| Dữ liệu | Board và giá chèn | Board sau chèn mong đợi | Vị trí |
|---|---|---|---:|
| Bảng trống | `[]`, 59 | `[59]` | 0 |
| Giá rẻ nhất | `[49,79,99]`, 29 | `[29,49,79,99]` | 0 |
| Giá đắt nhất | `[49,79,99]`, 199 | `[49,79,99,199]` | 3 |
| Giá trùng | `[49,79,99,99]`, 99 | `[49,79,99,99,99]` | 4 |
| Giá ở giữa | `[49,79,149]`, 89 | `[49,79,89,149]` | 2 |

Kết quả kiểm tra sau khi sửa: cả 5 trường hợp cho bảng và vị trí đúng như mong đợi.

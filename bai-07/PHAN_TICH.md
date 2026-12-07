# Phân tích lỗi: bỏ món khỏi giỏ hàng

## 1. Chạy tay pop(0) trên ["A", "B", "C"]

Ban đầu: _data = ["A", "B", "C"], _size = 3. Mã hiện tại dịch các phần tử như sau:

| Bước | j | _data | _size | moves |
|---|---:|---|---:|---:|
| Ban đầu | - | ["A", "B", "C"] | 3 | 0 |
| Dịch B sang trái | 0 | ["B", "B", "C"] | 3 | 1 |
| Dịch C sang trái | 1 | ["B", "C", "C"] | 3 | 2 |

Mã hiện tại trả về "A" nhưng thiếu hai bước: giảm _size từ 3 xuống 2 và đặt ô cuối vừa bỏ trống (_data[2]) thành None. Kết quả đúng sau khi xóa là _data = ["B", "C", None], _size = 2.

## 2. Vì sao "Chè" vẫn trong giỏ

Với pop() trên giỏ năm món, chỉ số mặc định -1 được chuẩn hóa thành 4. Vòng dịch không chạy vì phần tử đang xóa đã ở cuối; hàm trả về "Chè" nhưng mã cũ không giảm _size và không đặt _data[4] về None. Do đó items() vẫn đọc đủ năm ô và "Chè" vẫn xuất hiện.

## 3. Chạy tay remove("Trà đá") (mã ban đầu)

Sau hai lần pop trong kịch bản, do pop lỗi, trạng thái vẫn có _size = 5, _data = ["Trà đá", "Bánh mì", "Trà đá", "Chè", "Chè"]. Mỗi lần khớp, remove gọi pop(j), nhưng không dừng; j tiếp tục tăng.

| j | _size | _data sau vòng |
|---|---|---|
| 0 | 5 | ["Bánh mì", "Trà đá", "Chè", "Chè", "Chè"] |
| 1 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 2 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 3 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |
| 4 | 5 | ["Bánh mì", "Chè", "Chè", "Chè", "Chè"] |

Ở j = 0, phần tử kế tiếp dồn về chỉ số 0 nhưng vòng lặp tăng j lên 1. Mã cũ không dừng ở lần khớp đầu nên tiếp tục xóa cả ly "Trà đá" thứ hai ở j = 1. Sau đó vòng lặp đi hết mà không báo lỗi nếu không tìm thấy món.

## 4. Hai món trùng liền nhau

Nếu pop đã sửa nhưng remove vẫn không dừng sau lần khớp đầu, xóa món tại j sẽ dồn món trùng kế tiếp về chính chỉ số j. Vòng lặp tăng lên j + 1, bỏ qua món trùng đó; kết quả còn lại một món cần xóa. Vì vậy remove phải kết thúc ngay sau lần gọi pop thành công.

## 5. checks, moves; Big-O

Với giỏ ban đầu có n món, checks là số phép so sánh trong remove; moves là số tham chiếu dịch bởi pop.

| Món ở | checks | moves |
|---|---|---|
| đầu | 1 | n - 1 |
| cuối | n | 0 |
| không có | n | 0 |

Trường hợp xóa ở đầu tốn O(n) do dịch tối đa n - 1 phần tử; ở cuối và không tìm thấy lần lượt cần n và n phép so sánh. Tổng quát, remove có thời gian O(n) trong trường hợp xấu nhất; bộ nhớ phụ O(1).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Basket(["A"]).pop() | Trả về "A"; giỏ rỗng, _size = 0, ô vừa bỏ là None | Đạt |
| Basket().pop() | Báo IndexError("Chỉ số ngoài phạm vi phần tử") | Đạt |
| Basket(["Trà", "Trà"]).remove("Trà") | Chỉ xóa lần đầu; giỏ còn ["Trà"] | Đạt |
| Basket(["Phở"]).remove("Cơm") | Báo ValueError("không tìm thấy món"); giỏ không đổi | Đạt |

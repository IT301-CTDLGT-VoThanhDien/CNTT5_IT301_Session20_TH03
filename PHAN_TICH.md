# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Không cần thêm dữ liệu | In danh mục theo giá rồi theo mã, đánh số từ 1 và in tổng | Danh mục rỗng in `Có 0 sản phẩm` |
| 2. Lọc theo giá | Cách lọc 1–4. Cách 1 đọc hai giá, cách 2 và 3 đọc một giá | Cách 1 lấy cả hai đầu, cách 2 lấy giá nhỏ hơn hẳn, cách 3 lấy từ mức giá trở lên. Cách 4 trở về menu chính | Khoảng 3.990.000–8.990.000 có 5 sản phẩm. Khoảng rỗng in `Có 0 sản phẩm`. Khoảng ngược báo lỗi kèm hai giá. Giá hoặc cách lọc sai báo lỗi |
| 3. Gợi ý theo ngân sách | Ngân sách là số nguyên từ 0 đến 200.000.000, có thể nhập dấu chấm | In `Vừa túi tiền nhất:` và `Rẻ nhất vượt ngân sách:` kèm sản phẩm tương ứng | Dưới mọi giá thì dòng đầu là `không có`. Từ giá cao nhất trở lên thì dòng sau là `không có`. Danh mục rỗng thì cả hai dòng là `không có`. Ngân sách sai báo lỗi |
| 4. Thêm sản phẩm | Giá hợp lệ, mã dạng `NK` và 4 chữ số, tên dài 1–40 ký tự sau khi bỏ khoảng trắng hai đầu | In mã và vị trí chèn tính từ 1. Mã được chuyển thành chữ hoa | `NK1009` giá 3.990.000 đ đứng sau `NK1002` và `NK1005`, ở vị trí 4. Giá sai, mã sai hoặc trùng, tên sai đều báo lỗi trước khi chèn |
| 5. Thoát | Chọn 5 | In tổng số sản phẩm và lời chào rồi kết thúc | Lựa chọn ngoài 1–5 báo lỗi và hiện lại menu |

Với 100.000 sản phẩm, các hàm lọc và gợi ý xác định vị trí bằng tìm kiếm nhị phân. Bộ kiểm tra giới hạn khối truy vấn trong 2 giây.

## 2. Luồng chương trình và menu phụ

1. Tạo danh mục mẫu và tập hợp các mã đang có.
2. Hiện menu chính và đọc lựa chọn. Với chức năng lọc, hiện menu phụ, đọc các mức giá cần thiết rồi gọi hàm tương ứng. Mỗi lượt lọc hoặc lựa chọn quay lại đều đưa người dùng về menu chính.
3. Với chức năng gợi ý, đọc ngân sách rồi in hai kết quả. Với chức năng thêm, kiểm tra dữ liệu rồi chèn theo cặp giá và mã, đồng thời cập nhật tập mã.
4. Nếu dữ liệu không hợp lệ, CLI in tiền tố `Lỗi: ` cùng thông báo rồi hiện lại menu chính. Lựa chọn chính sai có thông báo riêng. Chọn 5 để in tổng và thoát.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

Python so sánh tuple từ trái sang phải. Khi giá bằng nhau, `(giá,)` là tiền tố của `(giá, mã, tên)` và tuple ngắn hơn đứng trước. Vì vậy, đặt `i(p) = bisect_left(catalog, (p,))` thì `i(p)` là vị trí đầu tiên có giá từ `p` trở lên hoặc bằng độ dài danh mục nếu hết danh sách.

| Mốc p | i(p), tính từ 0 | Sản phẩm ngay tại vị trí i(p) |
|---|---:|---|
| 3.990.000 | 1 | NK1002 |
| 4.000.000 | 3 | NK1001 |
| 8.990.000 | 4 | NK1004 |
| 9.000.000 | 6 | NK1003 |

- Lọc trong khoảng dùng lát cắt `catalog[i(low):i(high + 1)]`.
- Lọc dưới mức giá dùng `catalog[:i(price)]`.
- Lọc từ mức giá trở lên dùng `catalog[i(price):]`.
- Gợi ý dùng `j = i(budget + 1)`. Sản phẩm vừa túi tiền ở `j - 1` nếu `j > 0`, còn sản phẩm vượt ngân sách ở `j` nếu `j < len(catalog)`. Khi có nhiều sản phẩm đúng giá ngân sách, lấy sản phẩm cuối nhóm theo thứ tự danh mục.
- Thêm sản phẩm tìm vị trí bằng `bisect_left(catalog, (price, code))`. Cặp này đặt sản phẩm đúng chỗ trong nhóm cùng giá.

## 4. Mốc "giá đến + 1"

Với giá nguyên, `giá <= high` tương đương `giá < high + 1`. Do đầu phải của lát cắt bị loại, `i(high + 1)` giữ lại mọi sản phẩm có giá đúng bằng `high`. Dùng `bisect_right(catalog, (high,))` sẽ đặt mốc trước cả nhóm cùng giá vì mọi tuple sản phẩm cùng giá đều lớn hơn `(high,)`. Ví dụ, tại 8.990.000 kết quả là chỉ số 4, nên lát cắt sẽ bỏ cả NK1004 và NK1008.

## 5. Big-O

- Với `n` sản phẩm và `k` kết quả, lọc mất `O(log n + k)` thời gian và `O(k)` bộ nhớ cho danh sách mới. Tìm biên mất `O(log n)`, còn tạo lát cắt sao chép `k` phần tử.
- Gợi ý mất `O(log n)` thời gian và `O(1)` bộ nhớ phụ.
- Thêm sản phẩm kiểm tra mã qua tập hợp với chi phí trung bình `O(1)` và tìm vị trí trong `O(log n)`. Chèn vào list có thể dịch tới `n` phần tử, nên thời gian tệ nhất theo số phần tử phải dịch là `O(n)`.

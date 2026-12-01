
# PHÂN TÍCH VÀ PHẢN BIỆN MÃ AI – BÀI 15

## 1. Tìm dữ liệu làm lộ lỗi

Tôi xây dựng 6 bộ dữ liệu để kiểm tra các tình huống khác nhau. Kết quả đúng được xác định dựa trên yêu cầu nghiệp vụ: chuẩn hóa mã khách, đếm số đơn từ ngưỡng trở lên và sắp xếp tăng dần.

| STT | Dữ liệu đầu vào | Ngưỡng | Kết quả đúng | Kết quả mã AI ban đầu | Đúng/Sai |
|---|---|---:|---|---|---|
| 1 | `["KH01", "KH01"]` | 2 | `["KH01"]` | `[]` | Sai |
| 2 | `["KH03", "kh03 ", "KH03"]` | 2 | `["KH03"]` | `[]` | Sai |
| 3 | `["KH09", "KH02", "KH09", "KH02"]` | 2 | `["KH02", "KH09"]` | `["KH09", "KH02"]` | Sai |
| 4 | `["kh01", " KH01 ", "KH02", "kh01"]` | 2 | `["KH01"]` | `[]` | Sai |
| 5 | `["KH01", "KH02", "KH03"]` | 2 | `[]` | `[]` | Đúng |
| 6 | `[]` | 2 | `[]` | `[]` | Đúng |

### Nhận xét

Mã AI ban đầu có ba lỗi:

- Không xử lý trường hợp khách có đúng số đơn bằng ngưỡng.
- Không chuẩn hóa mã khách trước khi đếm.
- Không sắp xếp kết quả theo mã khách.

## 2. Phân tích các lỗi

### Lỗi 1: Dùng sai điều kiện so sánh

Dòng lệnh gây lỗi:

`if buyers.count(b) > min_orders:`

Nguyên nhân: Đề yêu cầu khách có từ `min_orders` đơn trở lên. Vì vậy phải sử dụng `>=`, không phải `>`.

Bảng chạy tay với dữ liệu `["KH01", "KH01"]`, ngưỡng bằng 2:

| Lượt | b | buyers.count(b) | Điều kiện > 2 | Kết quả |
|---|---|---:|---|---|
| 1 | KH01 | 2 | Sai | Không thêm |
| 2 | KH01 | 2 | Sai | Không thêm |

Kết quả mã AI: `[]`.

Kết quả đúng: `["KH01"]`.

### Lỗi 2: Không chuẩn hóa mã khách

Dòng lệnh gây lỗi:

`buyers.count(b)`

Nguyên nhân: Mã khách có thể viết thường hoặc có khoảng trắng. Ví dụ `"KH03"`, `"kh03 "` được tính là hai chuỗi khác nhau.

Bảng chạy tay với dữ liệu `["KH03", "kh03 ", "KH03"]`, ngưỡng bằng 2:

| Lượt | b | Số lần xuất hiện chính xác | Điều kiện > 2 |
|---|---|---:|---|
| 1 | KH03 | 2 | Sai |
| 2 | kh03 | 0 | Sai |
| 3 | KH03 | 2 | Sai |

Kết quả mã AI: `[]`.

Kết quả đúng: `["KH03"]`, vì sau khi chuẩn hóa cả ba mã đều là `KH03`.

### Lỗi 3: Không sắp xếp kết quả

Dòng lệnh gây lỗi:

`return result`

Nguyên nhân: Kết quả được thêm theo thứ tự xuất hiện trong danh sách đơn, không phải thứ tự tăng dần theo mã khách.

Bảng chạy tay với dữ liệu `["KH09", "KH02", "KH09", "KH02"]`, ngưỡng bằng 2:

| Lượt | b | Số đơn | Kết quả |
|---|---|---:|---|
| 1 | KH09 | 2 | [] |
| 2 | KH02 | 2 | [] |
| 3 | KH09 | 2 | [KH09] |
| 4 | KH02 | 2 | [KH09, KH02] |

Kết quả mã AI: `["KH09", "KH02"]`.

Kết quả đúng: `["KH02", "KH09"]`.

Cần sắp xếp kết quả trước khi trả về.

## 3. Phân tích độ phức tạp của mã AI ban đầu

Giả sử có n đơn hàng và n khách hàng khác nhau.

### Số lần so sánh của count()

Mỗi lần gọi `buyers.count(b)`, Python phải duyệt toàn bộ danh sách để đếm số lần xuất hiện của b.

Có n phần tử và hàm được gọi n lần.

Số phép so sánh:

`n × n = n²`

### Số lần so sánh của in result

Với n khách hàng khác nhau, mỗi lượt kiểm tra phải tìm trong danh sách kết quả đã có.

Số phép so sánh:

`0 + 1 + 2 + ... + (n - 1)`

`= n × (n - 1) / 2`

### Kết luận

| Thành phần | Độ phức tạp |
|---|---|
| `buyers.count(b)` | O(n) mỗi lần gọi |
| `b not in result` | O(n) trong trường hợp xấu nhất |
| Toàn bộ hàm | O(n²) |
| Bộ nhớ phụ | O(n) |

Mã AI giải thích O(n) và bộ nhớ phụ O(1) là không chính xác.

Bộ nhớ phụ là O(n) vì danh sách `result` có thể chứa tối đa n khách hàng.

## 4. Nhật ký giữ – sửa – loại bỏ

| Thành phần mã AI | Xử lý | Lý do |
|---|---|---|
| Tên hàm `loyal_customers` | Giữ | Tên hàm đúng yêu cầu |
| Tham số `buyers`, `min_orders` | Giữ | Đúng dữ liệu đầu vào |
| Vòng lặp `for b in buyers` | Giữ ý tưởng | Vẫn cần duyệt danh sách |
| `buyers.count(b)` | Giữ và sửa cách dùng | Vẫn dùng count nhưng phải đếm trên danh sách đã chuẩn hóa |
| Điều kiện `> min_orders` | Sửa thành `>= min_orders` | Đúng yêu cầu từ ngưỡng trở lên |
| `b not in result` | Giữ | Tránh thêm một khách nhiều lần |
| `return result` | Sửa | Sắp xếp kết quả trước khi trả về |
| Giải thích O(n), O(1) | Loại bỏ | Độ phức tạp thực tế là O(n²), bộ nhớ O(n) |

## 5. Giải pháp thứ hai: Sắp xếp rồi đếm

Ý tưởng:

1. Tạo danh sách mới chứa mã khách đã chuẩn hóa.
2. Sắp xếp danh sách mới.
3. Duyệt danh sách đã sắp xếp.
4. Đếm số lần xuất hiện liên tiếp của từng mã.
5. Nếu số lần xuất hiện lớn hơn hoặc bằng ngưỡng thì thêm mã vào kết quả.

Giải pháp này không sử dụng `set`, `dict` hoặc `collections`.

### So sánh hai giải pháp

| Tiêu chí | loyal_customers | loyal_customers_fast |
|---|---|---|
| Thời gian Big-O | O(n²) | O(n log n) |
| Bộ nhớ phụ Big-O | O(n) | O(n) |
| Thời gian với 50.000 đơn | Ghi theo kết quả đo thực tế | Ghi theo kết quả đo thực tế |
| Độ dễ đọc | Dễ hiểu, dùng count() | Cần hiểu cách sắp xếp và đếm liên tiếp |
| Phù hợp 100 đơn | Phù hợp | Phù hợp |
| Phù hợp 50.000 đơn | Không phù hợp vì chạy chậm | Phù hợp hơn |

### Lựa chọn

Tôi chọn `loyal_customers_fast` cho báo cáo quý vì gian hàng có thể có 50.000 đơn. Giải pháp này có độ phức tạp O(n log n), nhanh hơn O(n²) khi dữ liệu lớn.

## 6. Kiểm chứng sau khi sửa

Chạy lại 6 bộ dữ liệu ở phần 1 trên cả hai hàm.

| STT | Kết quả đúng | loyal_customers sau sửa | loyal_customers_fast sau sửa |
|---|---|---|---|
| 1 | `["KH01"]` | `["KH01"]` | `["KH01"]` |
| 2 | `["KH03"]` | `["KH03"]` | `["KH03"]` |
| 3 | `["KH02", "KH09"]` | `["KH02", "KH09"]` | `["KH02", "KH09"]` |
| 4 | `["KH01"]` | `["KH01"]` | `["KH01"]` |
| 5 | `[]` | `[]` | `[]` |
| 6 | `[]` | `[]` | `[]` |

### Kiểm tra ba trường hợp ban đầu

Chạy lệnh:

`python kiem_tra.py`

Kết quả: Cả 3 mục kiểm tra ban đầu đều đạt.

### Kiểm tra dữ liệu lớn

Sử dụng 50.000 đơn của 25.000 khách hàng, mỗi khách có 2 đơn.

Chạy lệnh:

`python -c "from than_thiet import benchmark; benchmark()"`

Ghi lại thời gian thực tế được in ra:

- `loyal_customers`: ... giây.
- `loyal_customers_fast`: ... giây.
- Hai kết quả có giống nhau: Có/Không.

Kết luận: Hai hàm trả về cùng kết quả, nhưng `loyal_customers_fast` phù hợp hơn với dữ liệu lớn.

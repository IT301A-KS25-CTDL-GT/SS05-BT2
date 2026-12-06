# Phân tích lỗi: Bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

| Lần append | _size | _capacity | Số tham chiếu chép thêm |
|---|---:|---:|---:|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 3 | 1 |
| 3 | 3 | 3 | 0 |
| 4 | 4 | 5 | 3 |
| 5 | 5 | 5 | 0 |
| 6 | 6 | 7 | 5 |

**Vì sao len ra 7:**

Hàm `__len__()` trả về `_capacity` thay vì `_size`.

Sau 6 lần append, `_size = 6` nhưng `_capacity = 7`, vì vậy `len(points)` trả về 7. Đây là lỗi đếm cả ô dự phòng thành phần tử thật.

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Sau khi ghi 6 điểm:

- `_size = 6`
- `_capacity = 7`

Mã hiện tại kiểm tra chỉ số dựa trên `_capacity`, nên các chỉ số từ 0 đến 6 đều được chấp nhận.

| Chỉ số | Kết quả |
|---|---|
| 0 đến 5 | Hợp lệ, trỏ đến phần tử thật |
| 6 | Được chấp nhận sai, trỏ vào ô dự phòng có giá trị None |
| 7 trở lên | Báo IndexError |
| -1 đến -6 | Hợp lệ, trỏ đến phần tử thật |
| -7 | Sau chuẩn hóa thành -1, báo IndexError |

Chỉ số 6 là lỗi vì vùng lưu trữ có 7 ô nhưng chỉ có 6 phần tử thật.

Sau khi sửa, mọi thao tác kiểm tra chỉ số phải dựa trên `_size`.

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Mã cũ mở rộng dung lượng theo công thức:

`new_capacity = old_capacity + 2`

Dung lượng tăng lần lượt:

`1 → 3 → 5 → 7 → 9 → ... → 9999 → 10001`

Với 10.000 lần append, số tham chiếu được chép là:

`1 + 3 + 5 + ... + 9999`

Đây là tổng của 5.000 số lẻ đầu tiên:

`S = 5000² = 25.000.000`

Vì số lần chép tăng theo bình phương số phần tử, tổng chi phí append là O(n²).

Do đó, chi phí trung bình của một lần append là O(n).

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Sau khi sửa, dung lượng mới được tính:

`new_capacity = old_capacity * 2`

Khi ghi 10 phần tử:

| Lần mở rộng | Dung lượng cũ | Dung lượng mới | Số tham chiếu chép |
|---|---:|---:|---:|
| 1 | 1 | 2 | 1 |
| 2 | 2 | 4 | 2 |
| 3 | 4 | 8 | 4 |
| 4 | 8 | 16 | 8 |
| Tổng | | | 15 |

Với 10.000 phần tử, dung lượng tăng theo lũy thừa của 2:

`1 → 2 → 4 → 8 → ... → 8192 → 16384`

Tổng số tham chiếu được chép:

`1 + 2 + 4 + 8 + ... + 8192`

Đây là cấp số nhân có tổng:

`S = 1 + 2 + 4 + ... + 8192 = 16383`

Vì vậy, 10.000 lần append chỉ cần chép 16.383 tham chiếu.

Chi phí append trung bình là O(1) khấu hao (amortized O(1)).

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Khi mở rộng gấp đôi, dung lượng có thể gần gấp đôi số phần tử thực.

Ta có:

`_size <= _capacity < 2 * _size`

Số ô dự phòng luôn nhỏ hơn số phần tử thực và có thể gần bằng số phần tử thực.

Ví dụ: nếu có 8 phần tử và dung lượng là 8 thì chưa có ô dự phòng. Khi thêm phần tử thứ 9, dung lượng tăng lên 16, có 7 ô dự phòng.

**Đánh đổi:**

- Ưu điểm: Giảm số lần mở rộng và sao chép dữ liệu, append đạt O(1) khấu hao.
- Nhược điểm: Có thể sử dụng nhiều bộ nhớ hơn vì tồn tại các ô dự phòng.

Chấp nhận sử dụng thêm bộ nhớ để đổi lấy tốc độ thêm phần tử nhanh hơn.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng | `len(a) = 0` | Đạt |
| Đọc chỉ số `size` | Báo IndexError | Đạt |
| Đọc chỉ số `-size` với mảng có 5 phần tử | Trả về phần tử đầu tiên `GPS1` | Đạt |
| 8 lần append (đúng lúc đầy) | `_size = 8`, `_capacity = 8`, `copies = 7` | Đạt |

**Kết luận:**

Nguyên nhân chính của lỗi là nhầm lẫn giữa `_size` và `_capacity`, đồng thời sử dụng cách mở rộng cộng thêm 2 ô khiến số lần sao chép tăng quá nhanh.

Sau khi sửa, DynamicArray đếm đúng số phần tử, kiểm tra chỉ số chính xác và sử dụng chiến lược mở rộng gấp đôi để đạt O(1) khấu hao cho thao tác append.
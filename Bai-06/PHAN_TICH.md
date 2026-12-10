# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Sau ba lần `append`, trạng thái của mảng là:

- `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`
- `_size = 3`
- `_capacity = 4`

Mã lỗi chạy vòng `for j in range(1, 3)`, tức `j = 1`, rồi `j = 2`. Vòng lặp đi từ đầu về cuối nên ghi đè phần tử chưa được dịch.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---:|---:|---:|
| Ban đầu | — | `["Đón khách", "Bến Thành", "Sân bay", None]` |
| 1 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| 2 | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"]` |

Sau vòng lặp, lệnh `_data[1] = "Chợ Lớn"` tạo ra:

`["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]`

**Vòng làm mất "Sân bay" là vòng đầu tiên (`j = 1`)**: phép gán `_data[2] = _data[1]` ghi đè ô đang chứa `"Sân bay"` trước khi giá trị đó được chuyển sang ô kế tiếp.

## 2. Vòng dịch đúng chiều; chạy tay lại

Phải dịch từ cuối về đầu, bắt đầu tại `j = _size` và dừng trước `index`:

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Với `index = 1`, trạng thái chạy tay:

| Vòng (j) | Lệnh gán | _data sau vòng |
|---:|---|---|
| Ban đầu | — | `["Đón khách", "Bến Thành", "Sân bay", None]` |
| 1: j = 3 | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]` |
| 2: j = 2 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]` |

Sau đó gán `_data[1] = "Chợ Lớn"`:

`["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]`

Có **2 tham chiếu được dịch**, nên `moves = 2`. Không tính phép gán giá trị mới vào ô `index` là một lần dịch.

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn `"Chợ Lớn"` bằng mã lỗi:

- `_size = 4` (ban đầu 3, chèn xong tăng lên 1).
- `_capacity = 4` (mảng có 4 ô, hiện đã đầy).
- `_data` đang là `["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]`.

Lần chèn tiếp theo gọi `insert(-1, "Quận 3")`. Mã cũ không chuẩn hóa chỉ số âm và cũng không kiểm tra mảng đã đầy để gọi `_resize`. Vòng lặp bắt đầu với `j = -1`, sau đó lần lượt đến `j = 0, 1, 2, 3`. Ở `j = 3`, nó cố gắng gán vào `_data[4]`, trong khi các chỉ số hợp lệ của mảng 4 ô chỉ là `0..3`, nên phát sinh `IndexError`.

Ngoài ra, nếu chưa gặp lỗi, việc dùng `j = -1` cũng khiến phép gán đầu tiên tác động vào `_data[0]` do Python cho phép truy cập chỉ số âm; đây không phải cách xử lý đúng theo đặc tả `list.insert`.

Cách sửa: chuẩn hóa chỉ số trước; nếu `_size == _capacity` thì tăng dung lượng trước khi dịch; sau đó dịch từ phải sang trái.

## 4. Chỉ số âm

Theo hành vi tương tự `list.insert`, với độ dài `n`:

- Nếu `index < 0`, chuyển thành `max(0, n + index)`.
- Nếu `index > n`, chuyển thành `n`.
- Nếu `0 <= index <= n`, giữ nguyên.

Ví dụ với lộ trình có 4 điểm:

| Chỉ số truyền vào | Chỉ số sau chuẩn hóa | Ý nghĩa |
|---:|---:|---|
| `-1` | `3` | Chèn ngay trước điểm cuối |
| `-99` | `0` | Chèn vào đầu vì nhỏ hơn `-len` |
| `99` | `4` | Chèn vào cuối |
| `4` | `4` | Chèn vào cuối |

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có 6 điểm, số tham chiếu cần dịch bằng `n - index`:

| Chèn vào | Số tham chiếu dịch |
|---:|---:|
| 0 | `6 - 0 = 6` |
| 2 | `6 - 2 = 4` |
| len(6) | `6 - 6 = 0` |

- **Trường hợp xấu nhất: `O(n)`** — chèn ở đầu phải dịch toàn bộ `n` tham chiếu; nếu mảng đầy còn có thể phải sao chép các phần tử khi `_resize`.
- **Trường hợp tốt nhất: `O(1)`** — chèn ở cuối khi mảng còn chỗ, không phải dịch tham chiếu nào.
- Nếu phải mở rộng mảng, riêng lần chèn đó cần `O(n)` để sao chép dữ liệu cũ.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng: `Route(); insert(0, "A")` | `["A"]`, độ dài 1 | Đạt |
| Mảng đầy: tạo `["A", "B"]` rồi `insert(0, "X")`, tiếp tục `insert(0, "Y")` | `["Y", "X", "A", "B"]`, độ dài 4; không lỗi | Đạt |
| Chỉ số âm: tạo `["A", "B", "C"]`; `insert(-1, "X")`; `insert(-99, "Y")` | `["Y", "A", "B", "X", "C"]` | Đạt |
| Chỉ số vượt: với dữ liệu trên, `insert(99, "Z")` | `["Y", "A", "B", "X", "C", "Z"]` | Đạt |

Các kiểm thử trong `test_lo_trinh.py` còn xác nhận rằng chèn vào giữa 4 phần tử tại chỉ số 1 phải dịch đúng 3 tham chiếu, còn chèn vào cuối không dịch tham chiếu nào.

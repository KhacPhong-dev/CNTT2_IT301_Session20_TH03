# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả hợp lệ | Xử lý / thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh mục | Chọn `1` (`str`) | In `<k>. <mã> \| <tên> \| <giá>` từ `1`, kết thúc `Có <n> sản phẩm` | Danh mục rỗng in `Có 0 sản phẩm` |
| 2. Lọc theo giá | Chọn cách lọc `1`-`4` (`str`), giá nhập (`str`, cho phép dấu `.`) | In danh sách thỏa điều kiện và `Có <n> sản phẩm`; chọn `4` thì quay lại menu chính | Bẫy 1: khoảng `[3.990.000, 8.990.000]` lấy đủ 5 sản phẩm tính cả 2 đầu. Bẫy 2: `low > high` báo `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; không có sản phẩm in `Có 0 sản phẩm`. Bẫy 5: 100.000 sản phẩm không dùng vòng lặp, chạy dưới 2s. Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`; chọn phụ sai: `Lỗi: Lựa chọn lọc phải từ 1 đến 4` |
| 3. Gợi ý theo ngân sách | Ngân sách (`str`) | 2 dòng `Vừa túi tiền nhất: <sp>` và `Rẻ nhất vượt ngân sách: <sp>` | Bẫy 3: ngân sách nhỏ hơn mọi giá thì dòng 1 là `không có`, lớn hơn mọi giá thì dòng 2 là `không có`, danh mục rỗng thì cả 2 dòng là `không có`. Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| 4. Thêm sản phẩm | Giá (`str`), mã (`str`), tên (`str`) | `Đã thêm <mã> ở vị trí <i>` (`i` tính từ 1) | Bẫy 4: cùng giá xếp tăng dần theo mã (`NK1009` đứng sau `NK1002`, `NK1005`); dữ liệu sai không thêm gì. Mã sai: `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`; trùng mã: `Lỗi: Mã sản phẩm đã có: <mã>`; tên rỗng hoặc > 40 ký tự: `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| 5. Thoát / Menu | Chọn `1`-`5` (`str`) | Chọn `5`: `Danh mục có <n> sản phẩm. Tạm biệt!` rồi thoát | Chọn ngoài `1`-`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `catalog = make_catalog()` và tập mã `codes = {item[1] for item in catalog}`, chạy vòng lặp `while True` in menu chính và đọc lựa chọn `1`-`5`.
2. Chọn `1`: gọi `show_rows(catalog)`.
3. Chọn `2`: gọi `filter_menu(catalog)`. Hàm in 4 mục phụ (1 trong khoảng, 2 dưới mức giá, 3 từ mức giá trở lên, 4 quay lại), đọc lựa chọn một lần:
   - `1`: đọc `Giá từ`, `Giá đến`, kiểm tra qua `check_price`, gọi `in_range` rồi in bằng `show_rows`.
   - `2` / `3`: đọc mức giá qua `check_price`, gọi `below` / `at_least` rồi in bằng `show_rows`.
   - `4`: quay về menu chính; khác `1`-`4` thì in `Lỗi: Lựa chọn lọc phải từ 1 đến 4`.
4. Chọn `3`: đọc ngân sách qua `check_price`, gọi `suggest(catalog, budget)` và in 2 dòng gợi ý (nếu `None` in `không có`).
5. Chọn `4`: đọc giá, mã, tên rồi gọi `add_product(catalog, codes, ...)` và in vị trí `pos + 1`.
6. Chọn `5`: in tổng số sản phẩm và `break`. Mọi `ValueError` ở mục 2, 3, 4 đều bắt và in `Lỗi: <thông báo>` để không dừng chương trình.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

### Mốc tìm cho từng truy vấn
- `in_range(catalog, low, high)`: `start = bisect_left(catalog, (low,))`, `end = bisect_left(catalog, (high + 1,))`, trả `catalog[start:end]`.
- `below(catalog, price)`: `end = bisect_left(catalog, (price,))`, trả `catalog[:end]`.
- `at_least(catalog, price)`: `start = bisect_left(catalog, (price,))`, trả `catalog[start:]`.
- `suggest(catalog, budget)`: `pos = bisect_left(catalog, (budget + 1,))`; vừa túi tiền nhất là `catalog[pos - 1]` (nếu `pos > 0`), rẻ nhất vượt ngân sách là `catalog[pos]` (nếu `pos < len(catalog)`).

### Vì sao bộ `(giá,)` đứng trước mọi sản phẩm cùng giá
Mỗi sản phẩm là tuple 3 phần tử `(giá, mã, tên)`. Khi Python so sánh 2 tuple từ trái sang phải, nếu phần tử đầu bằng nhau (`giá == giá`) thì tuple ngắn hơn `(giá,)` luôn nhỏ hơn tuple dài hơn `(giá, mã, tên)`. Vì vậy `(giá,)` đứng sau mọi sản phẩm có giá `< giá` và đứng trước mọi sản phẩm có giá `== giá`, nên `bisect_left(catalog, (giá,))` luôn trả về chỉ số đầu tiên có giá `>= giá`.

### Bảng vị trí trên 8 sản phẩm mẫu
Danh mục mẫu: `0: 2.490.000 (NK1007)`, `1: 3.990.000 (NK1002)`, `2: 3.990.000 (NK1005)`, `3: 6.490.000 (NK1001)`, `4: 8.990.000 (NK1004)`, `5: 8.990.000 (NK1008)`, `6: 12.990.000 (NK1003)`, `7: 24.990.000 (NK1006)`.

| Mốc giá (`p`) | `bisect_left(catalog, (p,))` | `bisect_left(catalog, (p + 1,))` | Ý nghĩa trên danh mục |
|---|---|---|---|
| `3.990.000` | `1` | `3` | Nhóm `3.990.000đ` nằm ở vị trí `1..2` (`NK1002`, `NK1005`) |
| `4.000.000` | `3` | `3` | Không có sản phẩm giá `4.000.000đ`, chèn trước `NK1001` (vị trí `3`) |
| `8.990.000` | `4` | `6` | Nhóm `8.990.000đ` nằm ở vị trí `4..5` (`NK1004`, `NK1008`) |
| `9.000.000` | `6` | `6` | Không có sản phẩm giá `9.000.000đ`, chèn trước `NK1003` (vị trí `6`) |

## 4. Mốc "giá đến + 1"

- **Vì sao dùng `(high + 1,)`:** Giá là số nguyên nên điều kiện `giá <= high` tương đương `giá < high + 1`. Gọi `bisect_left(catalog, (high + 1,))` sẽ tìm vị trí đầu tiên có giá `>= high + 1`, tức nằm ngay sau toàn bộ sản phẩm có giá bằng `high`. Nhờ đó lát cắt `catalog[start:end]` lấy đủ cả đầu trên (kể cả khi nhiều sản phẩm cùng giá `high`).
- **Vì sao `bisect_right(catalog, (high,))` bị sai:** Vì tuple 1 phần tử `(high,)` luôn nhỏ hơn hẳn tuple 3 phần tử `(high, mã, tên)` chứ không bằng nhau. Do đó `bisect_right(catalog, (high,))` vẫn dừng ngay trước nhóm có giá `high` (trùng kết quả với `bisect_left(catalog, (high,))`). Ví dụ với `high = 8.990.000`, `bisect_right(catalog, (8990000,))` trả `4` thay vì `6`, làm mất cả `NK1004` và `NK1008`.

## 5. Big-O

- **Lọc theo giá (`in_range`, `below`, `at_least`):** Tìm mốc bằng `bisect_left` tốn `O(log n)`, cắt list kết quả gồm `k` sản phẩm tốn `O(k)` -> thời gian `O(log n + k)`, bộ nhớ phụ `O(k)`.
- **Gợi ý theo ngân sách (`suggest`):** Gọi 1 lần `bisect_left` và lấy tối đa 2 phần tử theo chỉ số -> thời gian `O(log n)`, bộ nhớ phụ `O(1)`.
- **Thêm sản phẩm (`add_product`):** Kiểm tra trùng mã trong `set` tốn `O(1)` trung bình, tìm vị trí bằng `bisect_left` tốn `O(log n)`, nhưng `catalog.insert(pos, item)` trên `list` phải dịch các phần tử phía sau nên tốn `O(n)` ở trường hợp xấu nhất -> tổng thời gian `O(n)`, bộ nhớ phụ `O(1)`.

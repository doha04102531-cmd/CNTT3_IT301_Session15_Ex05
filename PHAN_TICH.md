# Phân tích lỗi: màn hình thứ tự giao

## 1. Chạy tay mã hiện tại

Dữ liệu đầu vào: `codes = ["LZ501", "LZ502", "LZ503", "LZ504", "LZ505"]`, `minutes = [42, 18, 35, 12, 27]` (`n = 5`, `i` chạy từ `0` đến `3`).

| Lượt | `codes_out` | `minutes_out` |
|---|---|---|
| Trước vòng lặp | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[42, 18, 35, 12, 27]` |
| `i = 0` (`min_index = 3`, đổi `0 ↔ 3` ở `minutes_out`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 35, 42, 27]` |
| `i = 1` (`min_index = 1`, đổi `1 ↔ 1` ở `minutes_out`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 35, 42, 27]` |
| `i = 2` (`min_index = 4`, đổi `2 ↔ 4` ở `minutes_out`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 27, 42, 35]` |
| `i = 3` (`min_index = 4`, đổi `3 ↔ 4` ở `minutes_out`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 27, 35, 42]` |

Sau khi xếp, mã **`LZ504`** (thời gian thật là 12 phút) **vẫn nằm ở chỉ số 3** (`codes_out[3]`) và bị ghép nhầm với `35` phút, trong khi thời gian `12` phút ở chỉ số 0 bị ghép nhầm với `LZ501`.

## 2. Lỗi sửa dữ liệu gốc

- Dòng gây lỗi: `minutes_out = minutes` (dòng 5 của mã gốc). Phép gán này **không tạo list mới** mà chỉ tạo thêm một tên cùng trỏ tới list `minutes` gốc. Khi đổi chỗ trên `minutes_out`, list `minutes` gốc bị sửa theo.
- `codes` gốc **không bị đổi** vì dòng 4 đã dùng `codes_out = codes.copy()` để tạo bản sao riêng (hơn nữa mã gốc cũng không hề đổi chỗ `codes_out`).
- Cách sửa: đổi dòng 5 thành `minutes_out = minutes.copy()`.

## 3. Lỗi mã không đi cùng thời gian

- Dòng gây lỗi: `minutes_out[i], minutes_out[min_index] = minutes_out[min_index], minutes_out[i]` (dòng 12 của mã gốc) chỉ đổi chỗ trên `minutes_out` mà không đổi chỗ trên `codes_out`.
- Cần sửa ở bước đổi chỗ (B4): mỗi lần hoán đổi ở hai vị trí `i` và `min_index` phải đổi chỗ **đồng thời cả hai list** (nên kèm `if min_index != i:` để tránh tự đổi chỗ thừa):

```python
if min_index != i:
    minutes_out[i], minutes_out[min_index] = minutes_out[min_index], minutes_out[i]
    codes_out[i], codes_out[min_index] = codes_out[min_index], codes_out[i]
```

## 4. Lỗi khi không có đơn

- Dòng gây lỗi: `sorted_codes[0], sorted_minutes[0], sorted_codes[-1], sorted_minutes[-1]` (dòng 20 của mã gốc trong hàm `summary`). Khi list rỗng, truy cập chỉ số `0` ném `IndexError: list index out of range`.
- Lỗi xảy ra ở **`summary`**, **không phải** ở `delivery_board` (vì khi `n = 0`, `range(n - 1)` tức `range(-1)` rỗng nên vòng lặp không chạy và `delivery_board([], [])` trả về `([], [])` bình thường).
- Cách sửa: kiểm tra `if not sorted_codes: return "Không có đơn"` trước khi truy cập phần tử đầu và cuối.

## 5. Danh sách lỗi và dữ liệu nhỏ nhất làm lộ lỗi

Có tất cả **3 lỗi**:

| Lỗi | Dòng (mã gốc) | Dữ liệu làm lộ |
|---|---|---|
| Không sao chép `minutes`, làm sửa dữ liệu gốc | `minutes_out = minutes` (dòng 5) | `codes = ["A", "B"]`, `minutes = [20, 10]` (sau khi gọi `delivery_board`, `minutes` gốc bị đổi thành `[10, 20]`) |
| Chỉ đổi chỗ `minutes_out`, quên đổi chỗ `codes_out` | `minutes_out[i], minutes_out[min_index] = ...` (dòng 12) | `codes = ["A", "B"]`, `minutes = [20, 10]` (trả về `(["A", "B"], [10, 20])` thay vì `(["B", "A"], [10, 20])`) |
| Không xử lý list rỗng trong `summary` | `sorted_codes[0], sorted_minutes[0], ...` (dòng 20) | `codes = []`, `minutes = []` (gọi `summary([], [])` gây `IndexError`) |

## 6. Bộ nhớ phụ sau khi sửa

- Sau khi sửa, `delivery_board` tạo hai bản sao `codes_out = codes.copy()` và `minutes_out = minutes.copy()`, tốn **$O(n)$** bộ nhớ phụ (chính xác là 2 list mới gồm $2n$ tham chiếu phần tử); các biến lặp chỉ tốn $O(1)$.
- Mức bộ nhớ phụ này **chấp nhận được** vì đặc tả yêu cầu **không sửa dữ liệu gốc** (màn hình "Đơn theo giờ nhận" vẫn cần dùng tiếp hai list ban đầu) và hàm phải trả về hai list mới (riêng kết quả đầu ra đã cần $O(n)$).

## 7. Số phép so sánh và đổi chỗ với 2.000 đơn

Với Selection sort trên `n = 2.000` đơn:
- **Số phép so sánh:** luôn cố định bằng $\frac{n(n - 1)}{2} = \frac{2000 \times 1999}{2} = \mathbf{1.999.000}$ phép so sánh (do vòng trong luôn quét hết `j` từ `i + 1` đến `n - 1`).
- **Số lần đổi chỗ tối đa** (mỗi lần đổi ở cả hai list tính 1 lần): $n - 1 = \mathbf{1.999}$ lần (vì mỗi lượt `i` từ `0` đến `n - 2` thực hiện tối đa 1 lần đổi chỗ; với điều kiện `if min_index != i:`, số lần đổi có thể từ `0` khi đã xếp sẵn đến tối đa `1.999`).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Rỗng: `codes = []`, `minutes = []` | `delivery_board`: `([], [])`; `summary`: `"Không có đơn"` | `delivery_board`: `([], [])`; `summary`: `"Không có đơn"` |
| Một đơn: `codes = ["LZ501"]`, `minutes = [15]` | `delivery_board`: `(["LZ501"], [15])`; `summary`: `"Gần nhất: LZ501 (15 phút) \| Xa nhất: LZ501 (15 phút)"` | `delivery_board`: `(["LZ501"], [15])`; `summary`: `"Gần nhất: LZ501 (15 phút) \| Xa nhất: LZ501 (15 phút)"` |
| Hai đơn cùng thời gian: `codes = ["LZ501", "LZ502"]`, `minutes = [20, 20]` | `delivery_board`: `(["LZ501", "LZ502"], [20, 20])`; `summary`: `"Gần nhất: LZ501 (20 phút) \| Xa nhất: LZ502 (20 phút)"` | `delivery_board`: `(["LZ501", "LZ502"], [20, 20])`; `summary`: `"Gần nhất: LZ501 (20 phút) \| Xa nhất: LZ502 (20 phút)"` |
| Đơn gần nhất ở cuối: `codes = ["LZ501", "LZ502", "LZ503"]`, `minutes = [40, 30, 10]` | `delivery_board`: `(["LZ503", "LZ502", "LZ501"], [10, 30, 40])`; dữ liệu gốc giữ nguyên `["LZ501", "LZ502", "LZ503"] [40, 30, 10]` | `delivery_board`: `(["LZ503", "LZ502", "LZ501"], [10, 30, 40])`; dữ liệu gốc giữ nguyên `["LZ501", "LZ502", "LZ503"] [40, 30, 10]` |
| Đơn đã xếp sẵn: `codes = ["LZ501", "LZ502", "LZ503"]`, `minutes = [10, 20, 30]` | `delivery_board`: `(["LZ501", "LZ502", "LZ503"], [10, 20, 30])`; `summary`: `"Gần nhất: LZ501 (10 phút) \| Xa nhất: LZ503 (30 phút)"` | `delivery_board`: `(["LZ501", "LZ502", "LZ503"], [10, 20, 30])`; `summary`: `"Gần nhất: LZ501 (10 phút) \| Xa nhất: LZ503 (30 phút)"` |

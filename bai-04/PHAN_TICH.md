# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Không cần nhập | In 4 bậc cước của loại xe đang chọn | Không có |
| 2. Chọn loại xe | `"4"` hoặc `"7"` (`str`) | `Đang tính cho xe <4/7> chỗ` | `Lỗi: Loại xe phải là 4 hoặc 7` |
| 3. Tính cước một chuyến | Quãng đường (`str`, 0.1–999.9, tối đa 1 chữ số thập phân) | `<km> \| bậc <b> \| <cước>` | `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Tính cước nhiều chuyến | Các quãng đường cách nhau bởi `;` (`str`) | Từng chuyến và `Tổng <n> chuyến: <cước>` | `Lỗi: Chưa nhập chuyến nào` / `Lỗi: Chuyến thứ <k>: <lỗi>` |
| 5. Thoát | Chọn `"5"` | `Tạm biệt!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. Khởi tạo `car = "4"`.
2. Lặp menu chính (`1`–`5`):
   - `1`: gọi `show_table(car)`.
   - `2`: đọc loại xe, gọi `check_car` và cập nhật `car`.
   - `3`: đọc quãng đường, gọi `parse_km` → `tier_of` → `fare`, in kết quả.
   - `4`: đọc chuỗi nhiều chuyến, gọi `many_trips` (kiểm tra tất cả trước khi in; nếu một chuyến sai thì chỉ in lỗi), sau đó in từng chuyến và tổng tiền.
   - `5`: in `Tạm biệt!` và thoát.

## 3. bisect_left hay bisect_right: bảng bậc

Với `LIMITS = [10, 100, 300]` (tương ứng 1.0 km, 10.0 km, 30.0 km):

| Quãng đường | `tenths` | `bisect_left` (bậc) | `bisect_right` (bậc) | Đúng theo quy tắc "đến" |
|---|---|---|---|---|
| 1.0 km | 10 | 0 (Bậc 1) | 1 (Bậc 2) | Bậc 1 |
| 1.1 km | 11 | 1 (Bậc 2) | 1 (Bậc 2) | Bậc 2 |
| 10.0 km | 100 | 1 (Bậc 2) | 2 (Bậc 3) | Bậc 2 |
| 10.1 km | 101 | 2 (Bậc 3) | 2 (Bậc 3) | Bậc 3 |
| 30.0 km | 300 | 2 (Bậc 3) | 3 (Bậc 4) | Bậc 3 |
| 30.1 km | 301 | 3 (Bậc 4) | 3 (Bậc 4) | Bậc 4 |

Vì ngưỡng thuộc bậc dưới ("đến 10 km" gồm 10 km), ta phải chọn **`bisect_left(LIMITS, tenths)`**.

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

Lưu quãng đường bằng số nguyên theo đơn vị `0,1 km` (`12.5 km` → `125`) giúp tránh sai số dấu phẩy động (floating-point) như `10.1 * 10 = 101.00000000000001` khi so sánh với ngưỡng.

Chạy tay chuyến **12.5 km** (`tenths = 125`), xe 4 chỗ (`RATES["4"] = [12000, 15800, 13600, 11000]`):
- Bậc 1 (`0` → `10`): `(10 - 0) × 12.000 // 10 = 12.000đ`
- Bậc 2 (`10` → `100`): `(100 - 10) × 15.800 // 10 = 142.200đ`
- Bậc 3 (`100` → `125`): `(125 - 100) × 13.600 // 10 = 34.000đ`
- **Tổng cước:** `12.000 + 142.200 + 34.000 = 188.200đ`.

## 5. Thêm bậc mới; Big-O

- Khi thêm bậc mới vào bảng cước, chỉ cần cập nhật dữ liệu `LIMITS` (thêm ngưỡng) và `RATES` (thêm đơn giá cho từng loại xe); không phải sửa logic trong `tier_of`, `fare` hay `show_table` (khác hẳn chuỗi `if ... elif` cứng).
- **Big-O tra bậc (`tier_of`)**: $O(\log b)$ với $b$ là số ngưỡng trong `LIMITS`.

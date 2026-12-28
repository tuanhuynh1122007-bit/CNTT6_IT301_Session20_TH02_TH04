# Phân tích và thiết kế: lịch khám Tâm Anh

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch khám | Không cần nhập | Các dòng `<vị trí>. <bác sĩ> \| <giờ> \| <bệnh nhân>` (từ 0) | Không có |
| 2. Tra lượt khám của bác sĩ | Mã bác sĩ (`str`, không phân biệt hoa thường) | Các lượt của bác sĩ và `<bác sĩ>: <k> lượt khám, từ vị trí <i> đến <j>` | Chưa có: `<bác sĩ>: chưa có lượt khám (vị trí chèn <i>)`. Sai mã: `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số` |
| 3. Thêm lượt khám | Mã bác sĩ, giờ khám `HH:MM`, mã bệnh nhân (`str`) | `Đã thêm <bác sĩ> lúc <giờ> ở vị trí <i>` | `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số` / `Lỗi: Giờ khám phải có dạng HH:MM từ 07:00 đến 17:00` / `Lỗi: Mã bệnh nhân phải có dạng BN và 4 chữ số` / `Lỗi: Bác sĩ <mã> đã có lịch lúc <giờ>` |
| 4. Thoát | Chọn `"4"` | `Lịch có <n> lượt khám. Tạm biệt!` | Menu sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `visits = make_visits()`.
2. Lặp menu chính (`1`–`4`):
   - `1`: in toàn bộ `visits` bắt đầu từ chỉ số `0`.
   - `2`: kiểm tra mã bác sĩ bằng `check_doctor`, gọi `visits_of(visits, doctor)` dùng hai lần tìm kiếm nhị phân (`first_position` và `after_last`). In danh sách hoặc thông báo chưa có lượt khám kèm vị trí chèn.
   - `3`: kiểm tra dữ liệu đầu vào, gọi `add_visit` để chèn đúng chỗ theo `(mã bác sĩ, giờ)`. Bắt `ValueError` và in `Lỗi: <thông báo>`.
   - `4`: in `Lịch có <n> lượt khám. Tạm biệt!` rồi thoát.

## 3. first_position và after_last: giải thuật, chạy tay

Hai hàm cùng cấu trúc tìm kiếm nhị phân (`lo = 0`, `hi = len(visits) - 1`, `result = len(visits)`), chỉ khác đúng **một dấu so sánh**:
- `first_position`: `if visits[mid][0] >= doctor:` (lấy vị trí đầu tiên ≥ `doctor`).
- `after_last`: `if visits[mid][0] > doctor:` (lấy vị trí đầu tiên > `doctor`, tức ngay sau lượt cuối).

Chạy tay trên 8 lượt mẫu (`BS101` ở `0,1`, `BS104` ở `2,3,4`, `BS108` ở `5`, `BS112` ở `6,7`):

- **`first_position(visits, "BS104")`**:
  - Vòng 1: `lo=0, hi=7, mid=3`, `BS104 >= BS104` → `result=3, hi=2`
  - Vòng 2: `lo=0, hi=2, mid=1`, `BS101 < BS104` → `lo=2`
  - Vòng 3: `lo=2, hi=2, mid=2`, `BS104 >= BS104` → `result=2, hi=1` (dừng, trả `2`)
- **`after_last(visits, "BS104")`**:
  - Vòng 1: `lo=0, hi=7, mid=3`, `BS104 > BS104` sai → `lo=4`
  - Vòng 2: `lo=4, hi=7, mid=5`, `BS108 > BS104` → `result=5, hi=4`
  - Vòng 3: `lo=4, hi=4, mid=4`, `BS104 > BS104` sai → `lo=5` (dừng, trả `5`)
  - Số lượt của `BS104`: `5 - 2 = 3` (chỉ số `2..4`).
- **`first_position(visits, "BS105")` và `after_last(visits, "BS105")`**:
  - `first_position`: dừng với `result = 5` (tại `BS108`).
  - `after_last`: dừng với `result = 5` (tại `BS108`).
  - Số lượt: `5 - 5 = 0`, vị trí chèn là `5`.

## 4. So với cách "gặp là dừng rồi đi hai phía"

- Cách cũ duyệt tuyến tính sang trái/phải từ vị trí gặp đầu tiên: nếu bác sĩ có $k$ lượt khám thì phải thêm $O(k)$ bước quét, và dễ sai biên (bỏ sót vị trí `0` hoặc vượt quá `len(visits) - 1`).
- Cách dùng `first_position` + `after_last`: luôn chạy đúng $O(\log n)$ để xác định toàn bộ đoạn `[start, end)` kể cả khi bác sĩ có hàng chục nghìn lượt khám.

## 5. Thêm lượt khám và Big-O

- `add_visit` tìm đoạn `[lo, hi]` của bác sĩ bằng `first_position` và `after_last` ($O(\log n)$), sau đó tìm kiếm nhị phân theo **giờ** trong đoạn này ($O(\log k)$) để phát hiện trùng giờ và xác định `insert_pos`.
- **Big-O tra cứu (`visits_of`)**: $O(\log n + k)$ (vì trả list mới gồm $k$ lượt; chỉ tìm kiếm khoảng là $O(\log n)$).
- **Big-O thêm (`add_visit`)**: tìm vị trí mất $O(\log n)$, thao tác `visits.insert(insert_pos, ...)` trên list Python mất $O(n)$ do dịch phần tử phía sau.

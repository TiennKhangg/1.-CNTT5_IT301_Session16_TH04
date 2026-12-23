# Phân tích và thiết kế: thứ tự lên máy bay Vietjet

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem thứ tự lên máy bay** | Không cần nhập thêm (chọn `1`, `str`) | Danh sách đánh số `1. <mã vé> \| <nhóm> \| ghế <ghế>` theo thứ tự ưu tiên; nếu rỗng in `Không có hành khách nào đang chờ.` | Không có |
| **2. Check-in hành khách** | - `ticket` (`str`): dạng `VJ` + 4 chữ số<br>- `group` (`str`): `Hỗ trợ đặc biệt`, `SkyBoss`, `Thường` (không phân biệt hoa/thường)<br>- `seat` (`str`): `<hàng 1-40><chữ A-F>` | `Đã check-in <MÃ VÉ>` (viết hoa) | - `Lỗi: Mã vé phải có dạng VJ và 4 chữ số`<br>- `Lỗi: Nhóm phải là một trong: Hỗ trợ đặc biệt, SkyBoss, Thường`<br>- `Lỗi: Ghế phải gồm hàng 1-40 và chữ A-F, ví dụ 31F`<br>- `Lỗi: Hành khách đã check-in: <MÃ VÉ>`<br>- `Lỗi: Ghế <GHẾ> đã có người` |
| **3. Mời khách lên máy bay** | `k_text` (`str`): số nguyên từ `1` đến số khách đang chờ | `Mời lên máy bay: <vé 1>, <vé 2>, ...` (đồng thời xóa `k` khách này khỏi danh sách) | - `Không có hành khách nào đang chờ.` (nếu danh sách rỗng)<br>- `Lỗi: Số khách phải từ 1 đến <n>` (nếu `k` không phải số nguyên dương hoặc `k < 1` hoặc `k > n`) |
| **4. Thoát** | Chọn `4` (`str`) | `Còn <n> khách chờ. Tạm biệt!` và kết thúc chương trình | Không có |
| **Lựa chọn sai** | Chuỗi khác `1`, `2`, `3`, `4` (`str`) | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

```
Bắt đầu
  │
  ▼
Khởi tạo passengers = make_passengers() (6 khách mẫu)
  │
  ▼
┌─► In menu (show_menu) & nhập lựa chọn (choice)
│     │
│     ├── choice == "1" ──► Gọi boarding_order(passengers) & in danh sách
│     ├── choice == "2" ──► Nhập ticket, group, seat ──► Gọi check_in(...)
│     │                        (nếu ValueError ──► in "Lỗi: ...")
│     ├── choice == "3" ──► Kiểm tra rỗng; nhập k_text ──► Gọi board(...)
│     │                        (nếu ValueError ──► in "Lỗi: ...")
│     ├── choice == "4" ──► In "Còn <n> khách chờ. Tạm biệt!" ──► Kết thúc
│     └── Khác          ──► In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
└─────┘
```

## 3. Khóa so sánh ba tiêu chí

Để sắp xếp hành khách theo đúng quy trình lên máy bay của Vietjet Air, mỗi hành khách `[mã_vé, nhóm, ghế]` được ánh xạ thành một bộ khóa (tuple) 3 thành phần:

```python
key = (group_rank(nhóm), -hàng, chữ_ghế)
```

1. **Tiêu chí 1 — `group_rank(nhóm)` (tăng dần):**
   - `0`: `"Hỗ trợ đặc biệt"` (lên trước tiên)
   - `1`: `"SkyBoss"`
   - `2`: `"Thường"` (lên sau cùng)
2. **Tiêu chí 2 — `-hàng` (tăng dần theo số âm, tức `hàng` giảm dần):**
   - Cùng nhóm ưu tiên, hành khách ngồi hàng ghế lớn hơn (từ cuối máy bay, hàng 40 trở về hàng 1) sẽ lên trước để tránh ùn tắc lối đi. Ví dụ: hàng `31` (`-31`) đứng trước hàng `12` (`-12`).
3. **Tiêu chí 3 — `chữ_ghế` (tăng dần theo bảng chữ cái `A` → `F`):**
   - Cùng nhóm và cùng hàng ghế, ghế có chữ cái nhỏ hơn đứng trước (`A` trước `F`). Ví dụ: `31A` đứng trước `31F`.

## 4. Insertion sort: giải thuật, lưu đồ, chạy tay

### Giải thuật
1. Tạo bản sao `result = [p[:] for p in passengers]` để không làm thay đổi danh sách gốc `passengers`.
2. Duyệt chỉ số `i` từ `1` đến `len(result) - 1`:
   - Lưu phần tử cần chèn `key_item = result[i]` và khóa `key_val = _boarding_key(key_item)`.
   - Đặt `j = i - 1`.
   - Trong khi `j >= 0` và `_boarding_key(result[j]) > key_val`:
     - Dịch `result[j]` sang phải: `result[j + 1] = result[j]`.
     - Giảm `j -= 1`.
   - Chèn `key_item` vào vị trí `j + 1`: `result[j + 1] = key_item`.
3. Trả về `result`.

- **Độ phức tạp:** Thời gian trung bình/xấu nhất $O(n^2)$, tốt nhất $O(n)$ (khi đã gần đúng thứ tự); không gian $O(n)$ cho bản sao danh sách. Thuật toán có tính **ổn định (stable)**.

### Lưu đồ

```
[Bắt đầu]
   │
   ▼
result = bản sao của passengers
i = 1
   │
   ▼
┌─► i < len(result) ? ──(Sai)──► [Trả về result]
│      │ (Đúng)
│      ▼
│   key_item = result[i]
│   j = i - 1
│      │
│      ▼
│   ┌─► j >= 0 và key(result[j]) > key(key_item) ? ──(Sai)──► result[j + 1] = key_item
│   │      │ (Đúng)                                                │
│   │      ▼                                                       ▼
│   │   result[j + 1] = result[j]                               i = i + 1
│   │   j = j - 1                                                  │
│   └──────┘                                                       │
└──────────────────────────────────────────────────────────────────┘
```

### Chạy tay trên dữ liệu mẫu `make_passengers()`

Dữ liệu ban đầu (chỉ số `0..5`):
- `0`: `VJ1001` (`Thường`, `12C`) → khóa `(2, -12, 'C')`
- `1`: `VJ1002` (`SkyBoss`, `2A`) → khóa `(1, -2, 'A')`
- `2`: `VJ1003` (`Thường`, `31F`) → khóa `(2, -31, 'F')`
- `3`: `VJ1004` (`Hỗ trợ đặc biệt`, `18B`) → khóa `(0, -18, 'B')`
- `4`: `VJ1005` (`Thường`, `31A`) → khóa `(2, -31, 'A')`
- `5`: `VJ1006` (`SkyBoss`, `1C`) → khóa `(1, -1, 'C')`

Quá trình từng bước:
- **Ban đầu:** `[VJ1001, VJ1002, VJ1003, VJ1004, VJ1005, VJ1006]`
- **`i = 1` (`VJ1002`, khóa `(1, -2, 'A')`):** Nhỏ hơn `VJ1001` `(2, -12, 'C')` → dịch `VJ1001`, chèn vào vị trí 0:
  `[VJ1002, VJ1001, VJ1003, VJ1004, VJ1005, VJ1006]`
- **`i = 2` (`VJ1003`, khóa `(2, -31, 'F')`):** Nhỏ hơn `VJ1001` `(2, -12, 'C')`, lớn hơn `VJ1002` → chèn vào vị trí 1:
  `[VJ1002, VJ1003, VJ1001, VJ1004, VJ1005, VJ1006]`
- **`i = 3` (`VJ1004`, khóa `(0, -18, 'B')`):** Nhỏ hơn cả 3 phần tử trước → chèn vào vị trí 0:
  `[VJ1004, VJ1002, VJ1003, VJ1001, VJ1005, VJ1006]`
- **`i = 4` (`VJ1005`, khóa `(2, -31, 'A')`):** Nhỏ hơn `VJ1001` và `VJ1003`, lớn hơn `VJ1002` → chèn vào vị trí 2:
  `[VJ1004, VJ1002, VJ1005, VJ1003, VJ1001, VJ1006]`
- **`i = 5` (`VJ1006`, khóa `(1, -1, 'C')`):** Nhỏ hơn `VJ1001`, `VJ1003`, `VJ1005`; lớn hơn `VJ1002` `(1, -2, 'A')` → chèn vào vị trí 2:
  `[VJ1004, VJ1002, VJ1006, VJ1005, VJ1003, VJ1001]`

**Kết quả cuối cùng:** `VJ1004, VJ1002, VJ1006, VJ1005, VJ1003, VJ1001`.

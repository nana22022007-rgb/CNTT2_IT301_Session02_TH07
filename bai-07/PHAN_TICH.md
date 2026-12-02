# Phân tích và thiết kế: đối soát VNPAY

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem tóm tắt hai sổ** | Không cần nhập thêm (đọc `system`, `bank`) | 2 dòng:<br>`Hệ thống: <n> giao dịch, tổng <tiền>`<br>`Ngân hàng: <m> giao dịch, tổng <tiền>` | - **Bẫy 2** (sổ rỗng): `0 giao dịch, tổng 0đ`. |
| **2. Thêm giao dịch** | - Menu phụ `choice` (`str`): `"1"` (hệ thống) hoặc `"2"` (ngân hàng)<br>- `code_text` (`str`): `"VP"` + từ 4 chữ số trở lên (không phân biệt hoa/thường)<br>- `amount_text` (`str` chuyển sang `int > 0`) | Thêm vào cuối sổ được chọn và in:<br>`Đã thêm <MÃ> <tiền>. Sổ có <n> giao dịch.` | - **Bẫy 3** (mã sai dạng): `Lỗi: Mã giao dịch phải gồm VP và 4 chữ số trở lên`<br>- **Bẫy 3** (mã trùng trong sổ): `Lỗi: Mã <MÃ> đã có trong sổ`<br>- **Bẫy 3** (tiền `<= 0`, `1.5`, chữ, rỗng, `bool`): `Lỗi: Số tiền phải là số nguyên dương`<br>- **Bẫy 5** (menu phụ khác `1`/`2`): `Lựa chọn không hợp lệ.` |
| **3. Đối soát** | - Menu phụ `choice` (`str`): `"1"` (Giải pháp 1) hoặc `"2"` (Giải pháp 2) | 3 dòng (mã xếp tăng dần, nhóm rỗng in `(không có)`):<br>`Chỉ có ở hệ thống: ...`<br>`Chỉ có ở ngân hàng: ...`<br>`Lệch số tiền: ...` | - **Bẫy 1** (hai sổ khác thứ tự): vẫn khớp đúng giao dịch theo mã.<br>- **Bẫy 2** (một hoặc cả hai sổ rỗng): mọi mã của sổ còn lại vào nhóm "Chỉ có ở...".<br>- **Bẫy 4** (giữ nguyên sổ): không làm đổi thứ tự hay nội dung `system`, `bank`.<br>- **Bẫy 5** (menu phụ khác `1`/`2`): `Lựa chọn không hợp lệ.` |
| **4. Đo so sánh hai giải pháp** | Không cần nhập thêm (`SIZES = (1000, 2000, 4000)` trên `make_big_books(n)`) | Bảng 3 cột `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` kèm tỉ lệ tăng so với `n` trước đó | Giải pháp 2 xử lý được `100.000` giao dịch trong dưới 2 giây. |
| **5. Thoát** | `choice = "5"` tại menu chính | `Đã lưu biên bản đối soát. Tạm biệt!` và kết thúc chương trình | Không có |
| **Menu chính, menu phụ** | - Menu chính: `choice` (`"1"`–`"5"`)<br>- Menu phụ: `choice` (`"1"` hoặc `"2"`) | Điều hướng tới chức năng tương ứng | - **Bẫy 5** (menu chính khác `1..5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- **Bẫy 5** (menu phụ khác `1`/`2`): `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `system, bank = make_books()` (mỗi sổ gồm 5 giao dịch mẫu, thứ tự khác nhau).
2. Lặp vô hạn (`while True`):
   - Hiển thị menu chính (5 chức năng) và đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - `choice == "1"`: gọi `summary(system)` và `summary(bank)`, in tóm tắt 2 dòng.
   - `choice == "2"`: gọi `add_menu(system, bank)`:
     - Chọn sổ (`1` hệ thống, `2` ngân hàng; sai in `Lựa chọn không hợp lệ.`).
     - Nhập mã và số tiền -> gọi `add_tx(...)`; nếu lỗi `ValueError` thì in `Lỗi: <thông báo>` và giữ nguyên sổ.
   - `choice == "3"`: gọi `reconcile_menu(system, bank)`:
     - Chọn giải pháp (`1` dùng `reconcile_v1`, `2` dùng `reconcile_v2`; sai in `Lựa chọn không hợp lệ.`).
     - Gọi `print_result(result)` để in 3 nhóm sai lệch.
   - `choice == "4"`: gọi `benchmark_menu()` -> chạy `benchmark((1000, 2000, 4000))` và in bảng so sánh thời gian kèm tỉ lệ tăng.
   - `choice == "5"`: in `Đã lưu biên bản đối soát. Tạm biệt!` và thoát (`break`).
   - Lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.

## 3. Hai giải pháp đối soát

Cả hai giải pháp đều **không dùng `dict`, `set`, `collections`** và **không làm thay đổi `system`, `bank`**.

### Giải pháp 1 (`reconcile_v1` — Duyệt lồng tìm kiếm tuyến tính)

- **Ý tưởng:** Với mỗi giao dịch trong `system`, duyệt tuần tự toàn bộ `bank` để tìm mã trùng (nếu thấy nhưng khác tiền thì đưa vào `diff_amount`; nếu không thấy thì đưa vào `only_system`). Sau đó duyệt từng giao dịch trong `bank` và tìm tuần tự trong `system` để lọc `only_bank`. Cuối cùng sắp xếp 3 danh sách kết quả tăng dần theo mã.
- **Minh họa trên dữ liệu mẫu `make_books()`:**
  - `system`: `[VP1001, 150k]`, `[VP1002, 2300k]`, `[VP1003, 89k]`, `[VP1005, 560k]`, `[VP1006, 1200k]`
  - `bank`: `[VP1006, 1200k]`, `[VP1001, 150k]`, `[VP1003, 98k]`, `[VP1004, 45k]`, `[VP1002, 2300k]`
  - Duyệt từng phần tử `system` đối chiếu hết `bank`:
    - `VP1001` khớp `VP1001` (150k == 150k)
    - `VP1002` khớp `VP1002` (2300k == 2300k)
    - `VP1003` khớp `VP1003` nhưng `89k != 98k` -> `diff_amount = [("VP1003", 89000, 98000)]`
    - `VP1005` không có trong `bank` -> `only_system = ["VP1005"]`
    - `VP1006` khớp `VP1006` (1200k == 1200k)
  - Duyệt `bank` đối chiếu hết `system`: `VP1004` không có trong `system` -> `only_bank = ["VP1004"]`.
- **Mã giả:**
```text
HÀM reconcile_v1(system, bank):
    only_system = [], only_bank = [], diff_amount = []
    VỚI MỖI (sys_code, sys_amt) TRONG system:
        tìm sys_code trong bank:
        NẾU thấy (bank_code, bank_amt):
            NẾU sys_amt != bank_amt: thêm (sys_code, sys_amt, bank_amt) vào diff_amount
        NGƯỢC LẠI:
            thêm sys_code vào only_system
    VỚI MỖI (bank_code, _) TRONG bank:
        NẾU không thấy bank_code trong system:
            thêm bank_code vào only_bank
    Sắp xếp tăng dần only_system, only_bank, diff_amount theo mã
    TRẢ VỀ (only_system, only_bank, diff_amount)
```

### Giải pháp 2 (`reconcile_v2` — Sắp xếp bản sao + Hai con trỏ)

- **Ý tưởng:** Tạo 2 bản sao đã sắp xếp tăng dần theo mã bằng `sorted(...)` (`sys_sorted` và `bank_sorted`) để không làm đổi 2 sổ gốc. Dùng hai con trỏ `i = 0`, `j = 0` quét song song:
  - Nếu `sys_code == bank_code`: kiểm tra lệch tiền, tăng cả `i` và `j`.
  - Nếu `sys_code < bank_code`: `sys_code` chắc chắn không có trong `bank_sorted`, thêm vào `only_system`, tăng `i`.
  - Nếu `sys_code > bank_code`: `bank_code` chắc chắn không có trong `sys_sorted`, thêm vào `only_bank`, tăng `j`.
  - Cuối cùng đẩy phần còn dư của sổ chưa quét hết vào nhóm tương ứng. Vì hai bản sao đã xếp tăng dần nên 3 danh sách kết quả tự động có thứ tự tăng dần.
- **Minh họa trên dữ liệu mẫu `make_books()`:**
  - `sys_sorted`: `VP1001(150k), VP1002(2300k), VP1003(89k), VP1005(560k), VP1006(1200k)`
  - `bank_sorted`: `VP1001(150k), VP1002(2300k), VP1003(98k), VP1004(45k), VP1006(1200k)`
  - Quét 2 con trỏ `(i, j)`:
    1. `(0, 0)`: `VP1001 == VP1001` (khớp) -> `i=1, j=1`
    2. `(1, 1)`: `VP1002 == VP1002` (khớp) -> `i=2, j=2`
    3. `(2, 2)`: `VP1003 == VP1003`, `89k != 98k` -> `diff_amount.append(("VP1003", 89000, 98000))`, `i=3, j=3`
    4. `(3, 3)`: `VP1005 > VP1004` -> `only_bank.append("VP1004")`, `j=4`
    5. `(3, 4)`: `VP1005 < VP1006` -> `only_system.append("VP1005")`, `i=4`
    6. `(4, 4)`: `VP1006 == VP1006` (khớp) -> `i=5, j=5` (kết thúc).
- **Mã giả:**
```text
HÀM reconcile_v2(system, bank):
    sys_sorted = sorted(system theo mã)
    bank_sorted = sorted(bank theo mã)
    only_system = [], only_bank = [], diff_amount = []
    i = 0, j = 0
    TRONG KHI i < len(sys_sorted) VÀ j < len(bank_sorted):
        NẾU sys_sorted[i].mã == bank_sorted[j].mã:
            NẾU khác tiền: thêm vào diff_amount
            i += 1; j += 1
        NGƯỢC LẠI NẾU sys_sorted[i].mã < bank_sorted[j].mã:
            thêm sys_sorted[i].mã vào only_system; i += 1
        NGƯỢC LẠI:
            thêm bank_sorted[j].mã vào only_bank; j += 1
    Đẩy phần còn lại của sys_sorted vào only_system
    Đẩy phần còn lại của bank_sorted vào only_bank
    TRẢ VỀ (only_system, only_bank, diff_amount)
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 (`reconcile_v1`) | Giải pháp 2 (`reconcile_v2`) |
|---|---|---|
| **Tốc độ (Big-O, số đo)** | `O(n × m)` (với `n ≈ m` là `O(n²)`). Chậm nhanh chóng khi `n` tăng (`322.3 ms` tại `n = 4.000`). | `O(n log n + m log m)`. Rất nhanh (`1.3 ms` tại `n = 4.000`; `100.000` giao dịch < 2 giây). |
| **Bộ nhớ phụ** | `O(k)` chỉ cho các danh sách kết quả sai lệch (gần như không tạo bản sao sổ). | `O(n + m)` để lưu 2 bản sao danh sách đã sắp xếp `sys_sorted`, `bank_sorted`. |
| **Độ dễ đọc** | Rất trực quan, đúng theo cách dò tay từng dòng từ sổ này sang sổ kia. | Trung bình: cần hiểu cơ chế sắp xếp và duyệt hai con trỏ song song. |
| **Dễ bảo trì** | Dễ sửa điều kiện so khớp từng cặp, nhưng khó tối ưu thêm nếu giữ cấu trúc 2 vòng lặp lồng. | Dễ mở rộng/tách thành các bước chuẩn hóa (sắp xếp riêng, trộn riêng), dễ kiểm thử độc lập. |
| **Phù hợp ngày sale** | **Không phù hợp**: với `100.000` giao dịch cần khoảng `10¹⁰` phép so sánh, mất hàng chục phút đến hàng giờ. | **Rất phù hợp**: mở rộng tốt cho ngày sale > `100.000` giao dịch mà vẫn chốt sổ kịp thời gian. |

Phiên bản Python, máy đo: `Python 3.14.6 | Windows 11 (AMD64)`

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 29.8 | 0.3 |
| 2.000 | 78.5 (x2.6) | 0.7 (x2.1) |
| 4.000 | 322.3 (x4.1) | 1.3 (x1.9) |

**Lựa chọn và lý do:**
- Cho ngày sale (> `100.000` giao dịch), chọn **Giải pháp 2 (`reconcile_v2`)**.
- **Lý do:** Số đo thực nghiệm cho thấy khi `n` tăng gấp đôi từ `2.000` lên `4.000`, Giải pháp 1 tăng **x4.1 lần** (`78.5 ms -> 322.3 ms`, đúng quy luật `O(n²)`), nếu lên `100.000` giao dịch (gấp `25` lần `4.000`) sẽ tăng khoảng `25² = 625` lần (hơn 3 phút). Trong khi đó, Giải pháp 2 chỉ tăng khoảng **x1.9–2.1 lần** (`0.3 ms -> 0.7 ms -> 1.3 ms`, quy luật `O(n log n)`), xử lý `100.000` giao dịch chỉ trong chưa tới 1 giây, đảm bảo không trễ giờ chốt sổ cuối ngày và vẫn giữ nguyên hai sổ gốc phục vụ kiểm toán.

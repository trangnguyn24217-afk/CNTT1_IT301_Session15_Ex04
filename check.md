# PHÂN TÍCH LỖI BỘ ĐẾM PHÉP SO SÁNH

## 1. Mỗi dòng `dem += 1` cũ đang đếm cái gì

| Hàm | Vị trí `dem += 1` cũ | Thực chất đang đếm |
|---|---|---|
| `selection_sort_dem` | Ngoài vòng `for j`, trong vòng `for i` | **Số lượt** (vòng ngoài): luôn n − 1 = 4 với n = 5 |
| `bubble_sort_dem` | Trong khối `if a[j] > a[j + 1]` | **Số lần đổi chỗ** |
| `insertion_sort_dem` | Trong thân `while j >= 0 and a[j] > key` | **Số lần dịch phần tử**; lần so làm vòng dừng (`a[j] > key` sai) không được đếm |

Cả ba đều vi phạm quy tắc "tăng 1 **ngay trên** dòng so sánh". Vì vậy list đã xếp mới ra 0 ở Bubble và Insertion: list đã xếp không cần đổi chỗ hay dịch, nhưng vẫn phải so.

## 2. Chạy tay `selection_sort_dem` trên list đã xếp `[12, 18, 25, 31, 40]`

| Lượt i | Vòng trong j chạy | Số lần so `a[j] < a[min_index]` |
|---|---|---|
| 0 | j = 1, 2, 3, 4 | 4 |
| 1 | j = 2, 3, 4 | 3 |
| 2 | j = 3, 4 | 2 |
| 3 | j = 4 | 1 |

Tổng phép so sánh thật: 4 + 3 + 2 + 1 = **10** = n(n − 1)/2. Mã cũ báo **4** vì chỉ đếm số lượt. Selection luôn quét hết phần chưa xếp, nên con số 10 không phụ thuộc dữ liệu.

## 3. Chạy tay `bubble_sort_dem` trên `[12, 25, 18, 31, 40]`

**Lượt 1** (i = 0, j = 0..3):

| j | Cặp so | Kết quả |
|---|---|---|
| 0 | 12 > 25? | Sai, không đổi |
| 1 | 25 > 18? | Đúng, **đổi chỗ** → `[12, 18, 25, 31, 40]` |
| 2 | 25 > 31? | Sai |
| 3 | 31 > 40? | Sai |

4 phép so, 1 lần đổi chỗ; `swapped = True` nên chạy tiếp.

**Lượt 2** (i = 1, j = 0..2): so (12, 18), (18, 25), (25, 31), đều sai. Có 3 phép so, không đổi chỗ, nên `swapped = False` và dừng sớm.

Số phép so sánh thật: 4 + 3 = **7**. Mã cũ báo **1** (số lần đổi chỗ).

## 4. Chạy tay `insertion_sort_dem` trên `[12, 25, 18, 31, 40]`

| Lượt | key | Các lần so `a[j] > key` | Lối ra của vòng dịch | Số so thật | Mã cũ đếm |
|---|---|---|---|---|---|
| i = 1 | 25 | 12 > 25 sai | `a[j] > key` sai | 1 | 0 |
| i = 2 | 18 | 25 > 18 đúng (dịch 25), 12 > 18 sai | `a[j] > key` sai | 2 | 1 |
| i = 3 | 31 | 25 > 31 sai | `a[j] > key` sai | 1 | 0 |
| i = 4 | 40 | 31 > 40 sai | `a[j] > key` sai | 1 | 0 |

Tổng thật: **5**, mã cũ báo **1**. Ở cả 4 lượt, vòng dịch dừng vì `a[j] > key` sai, tức là có một lần so thật. Mã cũ **không đếm** lần so này, vì `dem += 1` nằm trong thân vòng và chỉ chạy khi điều kiện đúng.

Lối ra còn lại là `j >= 0` sai (key nhỏ hơn mọi phần tử bên trái). Lối ra đó không có phép so dữ liệu nào nên không được cộng thêm. Để đếm đúng, mã mới tách điều kiện: `while j >= 0:` rồi `dem += 1` ngay trên `if a[j] > key:`, nếu sai thì `break`.

## 5. Vì sao dòng "xếp ngược" của Bubble và Insertion vẫn khớp

Với list xếp ngược, **mọi phép so sánh đều cho kết quả đúng**:

- **Bubble:** cặp nào cũng ngược thứ tự nên lần so nào cũng dẫn tới đổi chỗ. Số lần đổi chỗ = số phép so = 10.
- **Insertion:** mỗi key nhỏ hơn mọi phần tử đã xếp, nên lần so nào cũng dẫn tới dịch. Vòng dịch luôn dừng vì `j >= 0` sai, không bao giờ vì một lần so sai. Vì vậy không có "lần so bị bỏ sót" nào, số lần dịch = số phép so = 10.

Lỗi chỉ lộ ra khi có lần so cho kết quả **sai**: lần so đó không đổi chỗ, không dịch nên mã cũ bỏ qua. Đợt kiểm thử trước chỉ thử list xếp ngược, đúng trường hợp duy nhất không có lần so sai nào, nên không bắt được lỗi.

Riêng Selection: mã cũ đếm số lượt nên báo 4 ở mọi dòng, kể cả xếp ngược.

## 6. Bảng sau khi sửa và khuyến nghị

| Dữ liệu (n = 5) | Selection | Bubble | Insertion | Nên dùng |
|---|---|---|---|---|
| Đã xếp | 10 | 4 | 4 | **Insertion** (hoặc Bubble có cờ): n − 1 phép so, không ghi dữ liệu |
| Gần xếp xong | 10 | 7 | 5 | **Insertion**: ít so nhất, chỉ dịch vài phần tử lệch chỗ |
| Xáo trộn | 10 | 9 | 8 | **Insertion**: ít so nhất trong ba hàm với list nhỏ |
| Xếp ngược | 10 | 10 | 10 | Số so như nhau. **Selection** chỉ đổi chỗ tối đa n − 1 lần, còn Bubble đổi 10 lần, Insertion dịch 10 lần. Nếu biết chắc list ngược hoàn toàn thì đảo list (`a.reverse()`, O(n)) là rẻ nhất |

Kết luận cho hệ thống: dữ liệu thực tế phần lớn là đã xếp hoặc gần xếp xong (vài món đổi giá), nên **Insertion sort** là lựa chọn mặc định cho các list nhỏ. Selection không có lợi thế về số phép so trong trường hợp nào, vì luôn n(n − 1)/2.

## 7. Nếu đếm cả điều kiện `j >= 0`

Mỗi lần kiểm tra `j >= 0` đúng đi kèm đúng một phép so dữ liệu. Ngoài ra có thêm 1 lần kiểm tra sai ở mỗi lượt thoát vòng do `j < 0`. Gọi C là số phép so dữ liệu, E là số lượt thoát do `j < 0`:

**Số đếm mới = 2C + E** (chỉ áp dụng cho Insertion; Selection và Bubble không có điều kiện này).

| Insertion | Chỉ so dữ liệu | Đếm cả `j >= 0` |
|---|---|---|
| n = 5, đã xếp | 4 | 8 |
| n = 5, gần xếp xong | 5 | 10 |
| n = 5, xáo trộn | 8 | 17 |
| n = 5, xếp ngược | 10 | 24 |
| n = 100, đã xếp | 99 | 198 |
| n = 100, xếp ngược | 4 950 | 9 999 |
| n = 200, xếp ngược | 19 900 | 39 999 |

Con số tuyệt đối tăng khoảng gấp đôi, nhưng **kết luận về tốc độ tăng không đổi**:

- Xếp ngược: gấp đôi n thì số đếm vẫn gấp **khoảng 4 lần** (9 999 → 39 999), vẫn là O(n²).
- Đã xếp: gấp đôi n thì số đếm gấp **khoảng 2 lần** (198 → 398), vẫn là O(n).

Đếm thêm chỉ nhân hằng số, không đổi bậc tăng. Đó cũng là lý do Lesson 04 chọn đếm phép so sánh dữ liệu cho gọn.

## 8. Bộ dữ liệu thử và số đếm mong đợi

| Bộ dữ liệu | Selection | Bubble | Insertion | Ghi chú |
|---|---|---|---|---|
| `[]` (rỗng) | 0 | 0 | 0 | `range(n − 1)` rỗng; list giữ nguyên `[]` |
| `[7]` (một phần tử) | 0 | 0 | 0 | Không có cặp nào để so |
| 100 phần tử đã xếp, `list(range(100))` | 4 950 | 99 | 99 | Selection = n(n − 1)/2; Bubble dừng sau lượt 1; Insertion mỗi lượt so 1 lần |
| 100 phần tử xếp ngược, `list(range(100, 0, -1))` | 4 950 | 4 950 | 4 950 | Trường hợp xấu nhất của Bubble và Insertion |

Mỗi bộ cũng cần kiểm tra list kết quả đã được xếp tăng dần, tại chỗ.

## 9. Kết quả sau khi sửa

`python dem_so_sanh.py` in đúng bảng mục 1:

```
Dữ liệu        Selection Bubble Insertion
đã xếp                10      4         4
gần xếp xong          10      7         5
xáo trộn              10      9         8
xếp ngược             10     10        10
```

Thay đổi trong mã: chỉ dời `dem += 1` vào ngay trên dòng so sánh ở Selection và Bubble. Ở Insertion, tách điều kiện `while` để đếm cả lần so làm vòng dừng. Tên hàm, tham số và đoạn chạy thử giữ nguyên.
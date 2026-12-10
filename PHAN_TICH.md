# Phân tích và thiết kế: quầy thu ngân Co.opmart

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hai quầy | Không có | `Quầy 1: <danh sách> -> None` và `Quầy 2: <danh sách> -> None` | Quầy rỗng: `Quầy <k>: None` |
| 2. Khách vào quầy | `lane_text`: `str` (`"1"` hoặc `"2"`) | Cấp `next_number` vào cuối quầy, in `Khách số <số> vào quầy <k>.` | Bẫy 5 (`"3"`, `"0"`, `"a"`, `""`): `Lỗi: Quầy phải là 1 hoặc 2`. Bẫy 2/3: sau khi gộp, quầy 2 rỗng vẫn nhận khách mới; quầy 1 nối đúng sau `tail` |
| 3. Đóng quầy 2, chuyển khách sang quầy 1 | `method`: `str` (`"1"` hoặc `"2"`) | Gộp node từ quầy 2 sang quầy 1 tăng dần theo số, quầy 2 rỗng; in `Đã chuyển <k> khách sang quầy 1.` | Bẫy 1 (chen đầu/nối cuối): cập nhật đúng `head`/`tail`. Bẫy 2 (một/hai quầy rỗng): `Đã chuyển 0 khách sang quầy 1.` hoặc giữ nguyên thứ tự. Bẫy 3: giữ nguyên node cũ. Bẫy 4: 2×100.000 khách xong `< 1s`. Bẫy 5 (chọn sai): `Lựa chọn không hợp lệ.` |
| 4. Phục vụ khách | `lane_text`: `str` (`"1"` hoặc `"2"`) | Lấy khách đầu quầy, in `Quầy <k> phục vụ khách số <số>.` | Bẫy 5 (quầy trống): `Lỗi: Quầy <k> không có khách`; (quầy sai): `Lỗi: Quầy phải là 1 hoặc 2` |
| 5. Đo so sánh hai giải pháp | Không có | Bảng `n \| giải pháp 1 (ms) \| giải pháp 2 (ms)` cho `n = 500, 1.000, 2.000` | — |
| 6. Thoát & menu chính | `choice`: `str` (`"1"`..`"6"`) | `6`: `Co.opmart cảm ơn quý khách!` và thoát | Bẫy 5 (menu chính nhập ngoài `1..6`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.` |

## 2. Luồng chương trình

```text
HÀM main():
    store ← make_store()
    LẶP VÔ HẠN:
        show_menu()
        choice ← input("Chọn chức năng (1-6): ").strip()
        NẾU choice == "1":      in Quầy 1 và Quầy 2
        NGƯỢC LẠI NẾU "2":      đọc quầy → gọi join(store, lane_text) hoặc bắt ValueError in "Lỗi: ..."
        NGƯỢC LẠI NẾU "3":      hỏi giải pháp (1/2) → gọi merge_v1 / merge_v2 hoặc báo "Lựa chọn không hợp lệ."
        NGƯỢC LẠI NẾU "4":      đọc quầy → gọi serve(store, lane_text) hoặc bắt ValueError in "Lỗi: ..."
        NGƯỢC LẠI NẾU "5":      gọi benchmark(SIZES) và in bảng so sánh
        NGƯỢC LẠI NẾU "6":      in "Co.opmart cảm ơn quý khách!" và DỪNG
        NGƯỢC LẠI:              in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6."
```

## 3. Hai giải pháp

### Giải pháp 1

- **Ý tưởng (`merge_v1`)**: Lần lượt tách từng node đầu của quầy 2 (`b.head`), rồi duyệt từ đầu quầy 1 (`a.head`) để tìm vị trí thích hợp và chèn node đó vào danh sách liên kết của quầy 1 (cập nhật `a.head` nếu chèn đầu, cập nhật `a.tail` nếu chèn cuối).
- **Sơ đồ con trỏ trên dữ liệu mẫu** (`a`: `101 -> 104 -> 105 -> 109`, `b`: `103 -> 106 -> 107 -> 108 -> 110`):
  - Tách `103` khỏi `b`: `b.head` sang `106`. Duyệt `a`: `101 <= 103 < 104`, chèn `103` sau `101`: `101 -> 103 -> 104 -> 105 -> 109`.
  - Tách `106`, `107`, `108`: mỗi lần lại duyệt lại từ `101` qua `103 -> 104 -> 105` để chèn vào sau `105`, `106`, `107`.
  - Tách `110`: duyệt hết `a` tới `109`, nối vào sau `109` và cập nhật `a.tail = 110`.
- **Số node phải đi qua**: Với `n` khách ở quầy 1 và `m` khách ở quầy 2, mỗi node của `b` phải duyệt trung bình một nửa độ dài hiện tại của `a`, tổng số bước là `O(m · (n + m))` (khi `n = m`, tốn khoảng `O(n²)`).
- **Mã giả**:

```text
HÀM merge_v1(a, b):
    moved ← 0
    TRONG KHI b.head KHÔNG PHẢI None:
        node ← b.head; b.head ← node.next; node.next ← None; moved ← moved + 1
        NẾU a.head LÀ None:
            a.head ← node; a.tail ← node
        NGƯỢC LẠI NẾU node.value < a.head.value:
            node.next ← a.head; a.head ← node
        NGƯỢC LẠI:
            prev ← a.head
            TRONG KHI prev.next KHÔNG PHẢI None VÀ prev.next.value <= node.value:
                prev ← prev.next
            node.next ← prev.next; prev.next ← node
            NẾU node.next LÀ None: a.tail ← node
    b.tail ← None
    TRẢ VỀ moved
```

### Giải pháp 2

- **Ý tưởng (`merge_v2`)**: Dùng **hai con trỏ `p1`, `p2`** trỏ vào đầu hai danh sách đã sắp xếp `a` và `b`. Ở mỗi bước, so sánh `p1.value` và `p2.value`, nối node nhỏ hơn vào `tail` của chuỗi kết quả và tiến con trỏ tương ứng lên một bước. Khi một danh sách hết, nối thẳng phần còn lại của danh sách kia vào cuối chuỗi.
- **Sơ đồ con trỏ trên dữ liệu mẫu**:

```text
p1: [101] -> [104] -> [105] -> [109] -> None
p2: [103] -> [106] -> [107] -> [108] -> [110] -> None

Bước 1: 101 <= 103 -> head = [101], tail = [101], p1 sang [104]
Bước 2: 104 > 103  -> tail.next = [103], tail = [103], p2 sang [106] (moved = 1)
Bước 3: 104 <= 106 -> tail.next = [104], tail = [104], p1 sang [105]
...
Khi p1 == None: nối thẳng [110] -> None vào sau [109], cập nhật a.tail = [110], b.head = b.tail = None.
```

- **Số node phải đi qua**: Mỗi node ở cả hai quầy chỉ được xét **đúng 1 lần**, tổng số node đi qua là **`n + m`** (`O(n + m)`).
- **Mã giả**:

```text
HÀM merge_v2(a, b):
    NẾU b.head LÀ None: TRẢ VỀ 0
    NẾU a.head LÀ None:
        đếm moved trên b; a.head ← b.head; a.tail ← b.tail
        b.head ← None; b.tail ← None; TRẢ VỀ moved
    p1 ← a.head; p2 ← b.head; moved ← 0
    chọn node đầu (nhỏ hơn giữa p1 và p2) làm head và tail (tăng moved nếu lấy từ p2)
    TRONG KHI p1 != None VÀ p2 != None:
        nối node nhỏ hơn vào tail.next, cập nhật tail, tiến p1 hoặc p2 (tăng moved nếu từ p2)
    NẾU p1 != None: nối p1 vào tail.next; tail ← a.tail
    NGƯỢC LẠI: nối p2 vào tail.next và đếm nốt phần còn lại của p2 để cập nhật moved, tail
    a.head ← head; a.tail ← tail; b.head ← None; b.tail ← None
    TRẢ VỀ moved
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | `O(m(n + m))` (`O(n²)` khi `n = m`; `115.57 ms` ở `n = 2.000`) | `O(n + m)` (`0.16 ms` ở `n = 2.000`) |
| Bộ nhớ phụ | `O(1)` (chỉ sửa con trỏ, không tạo node mới) | `O(1)` (chỉ dùng thêm vài con trỏ `p1`, `p2`, `head`, `tail`) |
| Độ dễ đọc | Dễ hiểu, tách từng node chèn vào danh sách | Khá dễ đọc, theo đúng mẫu trộn 2 danh sách đã xếp |
| Dễ bảo trì | Dễ sửa từng bước chèn | Cần chú ý cập nhật `a.head`, `a.tail` và đếm `moved` khi còn dư `p2` |
| Phù hợp ngày đông khách | Không phù hợp: tăng bậc hai (`~x4` khi `n` gấp đôi), 100.000 khách sẽ rất chậm | Rất phù hợp: gộp 2×100.000 khách xong dưới 1 giây |

Phiên bản Python, máy đo: Python 3.13.13 (Windows)

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 500 | 6.77 | 0.04 |
| 1.000 | 27.27 | 0.08 |
| 2.000 | 115.57 | 0.16 |

Lựa chọn và lý do: Chọn **Giải pháp 2 (`merge_v2`)** cho hệ thống vận hành chính vì thời gian tuyến tính `O(n + m)` và bộ nhớ phụ `O(1)`, nhanh hơn Giải pháp 1 hơn **700 lần** ở `n = 2.000` (`0.16 ms` so với `115.57 ms`), đáp ứng tốt tải 100.000 khách mỗi quầy trong `< 1` giây mà vẫn giữ nguyên tham chiếu các node cũ.

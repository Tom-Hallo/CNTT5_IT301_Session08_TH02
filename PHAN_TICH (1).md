# Phân tích và thiết kế: danh sách Xem tiếp

## 1. Input / Output

| Chức năng | Input | Output và tác động |
|---|---|---|
| `add_first(value)` | Danh sách, tên chương trình | Không trả giá trị; thêm node ở `head`. Nếu rỗng, `head` và `tail` cùng trỏ tới node mới. |
| `add_last(value)` | Danh sách, tên chương trình | Không trả giá trị; thêm node sau `tail`. Nếu rỗng, `head` và `tail` cùng trỏ tới node mới. |
| `count()` | Danh sách | Trả số node; không đổi danh sách. |
| `find(value)` | Danh sách, tên cần tìm | Trả vị trí node đầu tiên (bắt đầu từ 0), hoặc `None` nếu không có. |
| `remove(value)` | Danh sách, tên cần xóa | Xóa node khớp đầu tiên và trả `True`; nếu không có, trả `False`. Phải giữ đúng `head`, `tail`. |
| `check_title(text)` | Chuỗi tên chương trình | Trả tên đã bỏ khoảng trắng đầu/cuối. Tên rỗng hoặc dài hơn 40 ký tự báo `ValueError("Tên chương trình phải có từ 1 đến 40 ký tự")`. |
| `watch(shows, text)` | Danh sách, tên chương trình vừa mở | Kiểm tra tên, chuyển chương trình lên đầu nếu đã có hoặc thêm mới. Không tạo bản trùng. Nếu vượt 5 chương trình, bỏ `tail` và trả tên bị bỏ; nếu không thì trả `None`. |
| `finish(shows, text)` | Danh sách, tên xem xong | Xóa chương trình và trả tên. Nếu không có, báo `ValueError("Không có <tên> trong danh sách xem tiếp")`. Tên sai định dạng dùng thông báo của `check_title`. |
| `next_show(shows)` | Danh sách | Trả tên ở `head`; danh sách rỗng trả `None`. |
| Menu `main()` | Lựa chọn 1–5 và dữ liệu được nhập theo lựa chọn | In danh sách/số lượng, mở chương trình, xem tiếp, đánh dấu xem xong hoặc thoát. Lựa chọn sai và dữ liệu nghiệp vụ sai in thông báo lỗi rồi tiếp tục menu. |

### Luồng `watch`

1. Chuẩn hóa và kiểm tra tên; dữ liệu sai thì báo lỗi trước khi đổi danh sách.
2. Nếu tên đang ở `head`, không làm gì để tránh tạo bản trùng.
3. Nếu tên đã có ở vị trí khác, gỡ node đó để giữ lại đúng một bản.
4. Thêm tên ở đầu.
5. Nếu số node vượt `MAX_SHOWS`, lưu tên ở `tail`, xóa node cuối và trả tên đó; nếu không, trả `None`.

### Luồng `finish` và menu

`finish` chuẩn hóa tên, xóa node đầu tiên khớp, trả tên; nếu không tìm thấy thì báo lỗi. Menu lặp lại: in menu, đọc lựa chọn, gọi chức năng tương ứng, bắt `ValueError` ở thao tác nhập tên để thông báo lỗi mà không thoát chương trình. Lựa chọn 5 in lời chào và kết thúc.

## 2. Sơ đồ `head`, `tail`

Ký hiệu `H` là `head`; `T` là `tail`.

### Mở lại chương trình đang ở cuối

Trước khi mở lại `Phim tối thứ Bảy`:

```text
H                                           T
|                                           |
Cà phê sáng -> V-League vòng 5 -> Thời sự 19h -> Phim tối thứ Bảy -> None
```

Gỡ node cuối, nối lại đuôi và chuyển chính tên đó lên đầu:

```text
H                                                          T
|                                                          |
Phim tối thứ Bảy -> Cà phê sáng -> V-League vòng 5 -> Thời sự 19h -> None
```

`tail` phải lùi từ `Phim tối thứ Bảy` về `Thời sự 19h` trước khi node cũ được thêm lại ở đầu.

### Mở chương trình thứ sáu

Ngay trước thao tác, danh sách có năm chương trình:

```text
H                                                   T
|                                                   |
A -> B -> Phim tối thứ Bảy -> Thời sự 19h -> Cà phê sáng -> None
```

Thêm `C` vào đầu tạo tạm sáu node:

```text
H                                                                T
|                                                                |
C -> A -> B -> Phim tối thứ Bảy -> Thời sự 19h -> Cà phê sáng -> None
```

Xóa node cũ nhất `Cà phê sáng`; danh sách còn đúng năm node:

```text
H                                                    T
|                                                    |
C -> A -> B -> Phim tối thứ Bảy -> Thời sự 19h -> None
```

`tail` sau cùng là `Thời sự 19h`; tên bị bỏ được trả về để menu thông báo.

## 3. Bảng trường hợp biên

### `add_first`

| Trạng thái trước | Thao tác | `head` / `tail` sau |
|---|---|---|
| Rỗng (`head = tail = None`) | Thêm A | Cả hai trỏ node A; `A.next = None`. |
| Một node A | Thêm B | `head` là B, `tail` vẫn là A; `B -> A -> None`. |
| Nhiều node | Thêm B | `head` là B; `tail` không đổi. |

`add_first` chạy trong O(1).

### `remove(value)`

| Trường hợp | Kết quả | Cập nhật bắt buộc |
|---|---|---|
| Danh sách rỗng | `False` | `head` và `tail` vẫn là `None`. |
| Một node, tìm thấy | `True` | `head = tail = None`. |
| Một node, không tìm thấy | `False` | Node và hai đầu giữ nguyên. |
| Trúng `head` trong danh sách nhiều node | `True` | `head` chuyển sang node kế tiếp; `tail` giữ nguyên. |
| Trúng `tail` | `True` | Node trước nối tới `None` và trở thành `tail`. |
| Trúng node giữa | `True` | Node trước nối qua node bị xóa; `head`, `tail` giữ nguyên. |
| Không có giá trị cần xóa | `False` | Danh sách không đổi. |

`remove` cần duyệt tìm node và node trước nó nên trường hợp xấu nhất là O(n).

## 4. Big-O của `watch`

Với `n` node hiện có, `find` tốn O(n), `remove` tốn O(n), và `count` tốn O(n); `add_first` tốn O(1). Các bước tìm kiếm/đếm/xóa không lồng nhau, nên tổng thời gian trường hợp xấu nhất là **O(n)**. Bộ nhớ phụ là O(1). Giới hạn danh sách 5 chương trình giúp số lần duyệt nhỏ trong vận hành, nhưng phân tích theo kích thước đầu vào vẫn là O(n).

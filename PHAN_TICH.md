# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. current ở đâu sau play_first() và next_song()? prev_song() hiện tại dời theo liên kết nào?

- Sau `play_first()` (`ZM001`) và `next_song()` (`ZM002`), `current` đang ở node **`ZM002`**.
- `prev_song()` hiện tại dùng `self.current = self.current.next` nên dời theo liên kết **`next`** sang **`ZM003`**.

## 2. Dòng lệnh cần sửa trong prev_song

Sửa dòng `self.current = self.current.next` thành `self.current = self.current.prev` (và kiểm tra `current` / `current.prev` trước khi dời).

## 3. Lần bấm "Bài trước" thứ hai: current thành gì? Vì sao AttributeError?

- Ở lần bấm thứ hai trong mã cũ, `current` đang ở `ZM003` (cuối danh sách) nên `ZM003.next` là `None`. Sau lệnh gán, `self.current` trở thành **`None`**.
- Dòng `return` đọc `self.current.value` trên `None`, nên Python báo `AttributeError: 'NoneType' object has no attribute 'value'`.

## 4. Vì sao phải kiểm tra biên trước khi dời current?

- Khi `current` bị gán thành `None`, trình phát **mất dấu bài đang phát**, không còn biết trước đó đang ở đâu.
- Vì vậy phải kiểm tra biên **trước khi** dời để nếu đang ở đầu hoặc cuối thì giữ nguyên `current` tại node hiện tại.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng current

- Đang ở bài cuối: `self.current.next is None`
- Đang ở bài đầu: `self.current.prev is None`

## 6. Trình phát mới mở: current là gì? next_song() báo lỗi gì?

- Với trình phát mới mở, `self.current` là **`None`**.
- `next_song()` của mã hiện tại chạy `self.current = self.current.next` (dòng 35), truy cập `.next` trên `None` nên báo `AttributeError: 'NoneType' object has no attribute 'next'`.

## 7. play_first() khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

- Hiện tại nó gán `self.current = self.head` (`None`) rồi đọc `self.current.value`, gây lỗi `AttributeError`.
- Sửa: thêm `if self.head is None: return "Danh sách phát đang trống."` trước khi gán `self.current`.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

- Với danh sách liên kết đôi, mỗi lần bấm nút chỉ đi đúng **1 bước (`O(1)`)** theo `next` hoặc `prev`, bất kể danh sách dài 3 hay 3.000 bài.
- Nếu dùng danh sách liên kết đơn (không có `prev`), nút "Bài trước" phải duyệt lại từ `head` đến node đứng trước `current`, nên mất tối đa **n - 1 bước (`O(n)`)**.

## Bảng trạng thái (nên điền)

| Thao tác | current trước | current sau | Thông báo trả về |
|---|---|---|---|
| play_first() | None | ZM001 | Đang phát: ZM001 |
| next_song() | ZM001 | ZM002 | Đang phát: ZM002 |
| prev_song() | ZM002 | ZM001 | Đang phát: ZM001 |
| prev_song() | ZM001 | ZM001 | Đã ở bài đầu, không thể lùi. |
| next_song() ở ZM003 | ZM003 | ZM003 | Đã ở bài cuối, không thể chuyển tiếp. |


# PHÂN TÍCH LỖI: HÀNG CHỜ ĐÓNG GÓI CÀI BẰNG CHUỖI NÚT

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Mã hiện tại chỉ cập nhật tail khi hàng rỗng. Khi hàng đã có phần tử, hàm enqueue chỉ nối nút mới vào sau tail mà không cập nhật tail.

Sau ba lần enqueue:

```text
head
 |
 v
[TK101] -> [TK103] -> None
   ^
   |
  tail

[TK102] -> None
```

- head trỏ tới TK101.
- tail vẫn trỏ tới TK101.
- TK102 bị mất liên kết vì lần enqueue TK103 đã ghi đè liên kết next của TK101.
- TK102 không còn nằm trong chuỗi nút nên không thể lấy ra bằng dequeue().

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

Sửa hàm enqueue():

```python
def enqueue(self, order):
    node = Node(order)

    if self.tail is None:
        self.head = node
    else:
        self.tail.next = node

    self.tail = node
    self._size += 1
```

Sau khi sửa enqueue(), chuỗi nút đúng là:

```text
head                         tail
 |                             |
 v                             v
[TK101] -> [TK102] -> [TK103] -> None
```

Tuy nhiên, peek() vẫn trả về tail.value nên kết quả là TK103 thay vì TK101.

Sửa peek():

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")

    return self.head.value
```

## 3. Hàng rỗng rồi thêm 2 đơn

Sau khi sửa enqueue() và peek(), nhưng chưa sửa dequeue():

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Ban đầu sau 3 enqueue | TK101 | TK103 | TK101 -> TK102 -> TK103 |
| dequeue TK101 | TK102 | TK103 | TK102 -> TK103 |
| dequeue TK102 | TK103 | TK103 | TK103 |
| dequeue TK103 | None | TK103 | Không còn nút trong hàng |
| enqueue TK104 | None | TK104 | head vẫn None, tail -> TK104 |
| enqueue TK105 | None | TK105 | head vẫn None, tail -> TK105 |

Sau khi lấy TK103, head đã bằng None nhưng tail vẫn trỏ tới nút TK103.

Khi enqueue TK104, chương trình thấy tail khác None nên gắn TK104 vào sau nút TK103. Tuy nhiên head vẫn là None nên không thể truy cập TK104 từ đầu hàng.

## 4. Sửa dequeue(); tail is None

Sửa hàm dequeue():

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")

    value = self.head.value
    self.head = self.head.next
    self._size -= 1

    if self.head is None:
        self.tail = None

    return value
```

Khi lấy phần tử cuối cùng, head trở thành None nên cần đưa tail về None.

enqueue() dựa vào tail is None để nhận biết hàng rỗng vì khi hàng rỗng cả head và tail đều phải bằng None.

Nếu không cập nhật tail, chương trình sẽ hiểu nhầm hàng vẫn còn phần tử và nối đơn mới vào một chuỗi không còn được truy cập từ head.

## 5. Big-O; nếu không có tail

Gọi n là số đơn đang chờ.

| Phương thức | Độ phức tạp | Giải thích |
|---|---|---|
| enqueue() | O(1) | Thêm nút vào cuối bằng tail |
| dequeue() | O(1) | Lấy nút đầu bằng head |
| peek() | O(1) | Truy cập trực tiếp head |
| size() | O(1) | Trả về biến _size |

Nếu không có tail, enqueue() phải duyệt từ head đến nút cuối cùng để thêm đơn mới, do đó có độ phức tạp O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Thêm A, sau đó lấy A | A, hàng rỗng | Đạt |
| Thêm A, lấy hết, thêm X và Y | X, Y; còn 0 đơn | Đạt |
| Peek khi hàng rỗng | IndexError("hàng đợi rỗng") | Đạt |
| Thêm A, thêm B, lấy A, thêm C, lấy B và C | A, B, C | Đạt |

## 7. Vì sao test kiểm tra q.tail is None sau khi lấy hết?

Vì khi hàng đợi rỗng, cả head và tail đều phải bằng None.

Nếu chỉ kiểm tra kết quả dequeue(), chương trình có thể lấy đúng đơn cuối cùng nhưng tail vẫn giữ tham chiếu tới nút cũ.

Điều này khiến enqueue() sau đó hoạt động sai vì chương trình nhầm tưởng hàng vẫn còn phần tử.

Do đó, kiểm tra q.tail is None giúp đảm bảo trạng thái nội bộ của hàng đợi đúng, không chỉ kiểm tra kết quả trả về.

# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không | In từng dòng `<stt>. <mã> \| <trạng thái> \| <tiền>` và `Tổng: <n> đơn` | Danh sách rỗng: `Chưa có đơn nào.` |
| 2 | Mã đơn (`PC` + 4 số), số tiền (`int > 0`) | `Đã nhận đơn <mã> (<tiền>).` | Sai mã hoặc số tiền: in `Lỗi: <thông báo>`, danh sách giữ nguyên |
| 3 | Mã đơn (chuỗi) | `Đã hủy <k> đơn.` | Không có đơn đang chờ: `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4 | Thao tác `1`–`3` | `1`: bỏ đơn hủy; `2`: gộp đơn trùng liền nhau; `3`: đảo thứ tự | Sai lựa chọn phụ: `Lựa chọn không hợp lệ.` |
| 5 | Không | `Đã chốt danh sách đơn. Tạm biệt!` rồi thoát | Sai menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `orders = make_orders()`.
2. Lặp: in menu chính và đọc lựa chọn `1`–`5`.
3. Xử lý xem (`1`), nhận (`2`), hủy (`3`), dọn danh sách qua menu phụ (`4`), hoặc thoát (`5`).
4. Khi nhập sai mã, số tiền hay không tìm thấy đơn cần hủy thì bắt `ValueError` để in `Lỗi: ...` rồi quay lại menu.

## 3. Chạy tay compact

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 | 0 → 1 | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 0 |
| 1 | 1 | `PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 0 |
| 2 | 1 → 2 | `PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006` | 2 |
| 3 | 2 → 3 | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | 4 |
| 4 | 3 | `PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006` | 4 |
| 5 | 3 → 4 | `PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006` | 6 |
| 6 | 4 → 5 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006` | 8 |
| 7 | 5 → 6 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006` | 10 |
| 8 | 6 → 7 | `PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004` | 12 |

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Tối đa khoảng `n^2 / 2` | `O(n^2)` |
| Dồn tại chỗ | Không dịch (tối đa `2n` lần gán) | `O(n)` |

Lệnh `del orders[k:]` ở cuối chỉ chạy 1 lần để cắt bỏ phần đuôi và không phải dịch chuyển các phần tử phía trước nên vẫn đảm bảo `O(n)`.

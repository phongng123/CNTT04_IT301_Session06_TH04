# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem lộ trình | Danh sách điểm dừng (list) | In các điểm theo thứ tự, ngăn cách bằng -> | Lộ trình chưa có điểm dừng |
| Chèn điểm | Vị trí (int), tên điểm (str) | Đã chèn vào vị trí i (dịch k điểm) | Lỗi: Vị trí phải là số nguyên, vị trí phải từ 1 đến n+1, tên điểm dừng phải có từ 1 đến 40 ký tự |
| Xóa điểm | Vị trí (int) | Đã xóa tên (dịch k điểm) | Lỗi: Vị trí phải là số nguyên, vị trí phải từ 1 đến n, lộ trình rỗng |
| Đảo lộ trình | Không cần nhập | Đã đảo ngược (k lần đổi chỗ) | Lộ trình rỗng vẫn xử lý được |
| Xoay lộ trình | Vị trí k (int) | Đã xoay (k lần đổi chỗ) | Lỗi: Vị trí phải là số nguyên, vị trí phải từ 1 đến n |
| Thoát | Lựa chọn (str) | Chúc tài xế giao hàng thuận lợi! | Lựa chọn không hợp lệ |

## 2. Luồng chương trình
- Đầu tiên tạo lộ trình có sẵn
- In menu để người dùng chọn
- Chọn xem thì in các điểm dừng hiện tại
- Chọn chèn thì nhập vị trí và tên điểm, sau đó kiểm tra dữ liệu rồi chèn
- Chọn xóa thì nhập vị trí cần xóa
- Chọn sắp lại thì chọn đảo ngược hoặc xoay từ điểm k
- Chọn thoát thì kết thúc chương trình
- Nếu nhập sai thì in lỗi rồi quay lại menu

## 3. Số điểm phải dịch

| Thao tác | Vị trí 1 | Giữa | Cuối | Big-O |
|---|---|---|---|---|
| Chèn | n điểm | Khoảng n/2 điểm | 0 điểm | O(n) |
| Xóa | n-1 điểm | Khoảng n/2 điểm | 0 điểm | O(n) |

## 4. Xoay bằng ba lần đảo

| Bước | Lộ trình sau bước |
|---|---|
| Đảo đoạn đầu | Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền |
| Đảo đoạn sau | Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà |
| Đảo cả list | Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành |

Số lần đổi chỗ, bộ nhớ phụ:
- Đoạn đầu đổi 1 lần, đoạn sau đổi 1 lần, cả list đổi 2 lần. Tổng cộng 4 lần
- Khi xoay với n điểm thì số lần đổi chỗ tăng theo n, độ phức tạp là O(n)
- Chương trình chỉ dùng biến tạm để đổi chỗ, không tạo list mới nên bộ nhớ phụ là O(1)

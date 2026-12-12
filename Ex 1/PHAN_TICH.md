# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | choice (str: '1'..'5') | Hiển thị menu 5 chức năng và điều hướng vào chức năng tương ứng | Nhập ngoài '1'..'5': Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| 1. Xem quầy thuốc | Không cần nhập thêm | Từng dòng <i>. <mã> \| <tên> \| <số hộp> hộp và dòng tổng kết Đang lưu <size>/<capacity> ô, đã chép <copies> lần | Chỉ duyệt từ 0 đến size - 1, bỏ qua các ô trống (None) từ size đến capacity - 1 |
| 2. Nhập thuốc | code (str), name (str), qty_text (str) | - Mã mới: Đã thêm mới <MÃ>: còn <n> hộp.<br>- Mã đã có: Đã cộng thêm <MÃ>: còn <n> hộp. | - Mã sai định dạng: Lỗi: Mã thuốc phải có dạng LC và 3 chữ số<br>- Số hộp không nguyên dương: Lỗi: Số hộp phải là số nguyên dương<br>- Tên trống (với mã mới): Lỗi: Tên thuốc không được để trống |
| 3. Tra cứu thuốc | code (str) | Tìm thấy: Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã). (với i tính từ 1) | Không tìm thấy: Không có thuốc này (so sánh <k> mã). |
| 4. Bán thuốc | code (str), qty_text (str) | Đã bán <MÃ>: còn <n> hộp. | - Mã không tồn tại: Lỗi: Không có thuốc <MÃ><br>- Số hộp không nguyên dương: Lỗi: Số hộp phải là số nguyên dương<br>- Bán vượt tồn kho: Lỗi: Không đủ hàng: còn <n> hộp |
| 5. Thoát | Không cần nhập thêm | Đã đóng quầy. Chúc sức khỏe! và kết thúc chương trình | Không có |

## 2. Luồng chương trình

1. Khởi tạo: Gọi make_shelf() để nạp 3 thuốc mẫu (LC101, LC102, LC103) vào đối tượng DrugArray (lúc này size = 3, capacity = 4, đặt lại copies = 0, checks = 0).
2. Vòng lặp chính (while True):
 Gọi show_menu() để in danh sách 5 lựa chọn.
    Đọc chuỗi lựa chọn từ người dùng, chuẩn hóa khoảng trắng (.strip()) và rẽ nhánh bằng match choice:
      case "1": Gọi show_shelf(shelf) để in danh sách thuốc hiện có qua shelf.items() và thống kê bộ nhớ.
      case "2": Đọc mã, tên, số hộp -> gọi receive(shelf, code, name, qty_text) trong khối try...except ValueError. Nếu hợp lệ, in thông báo thêm mới hoặc cộng dồn; nếu lỗi, bắt ngoại lệ và in Lỗi: <thông báo>.
      case "3": Đọc mã thuốc -> đặt lại shelf.checks = 0 -> gọi shelf.find(code). Nếu trả về chỉ số idx, lấy thông tin qua shelf.get(idx) và in vị trí (idx + 1) kèm số lần so sánh; ngược lại báo không có thuốc kèm tổng số lần so sánh.
      case "4": Đọc mã thuốc, số hộp -> gọi sell(shelf, code, qty_text) trong khối try...except ValueError. Nếu hợp lệ, trừ tồn kho và in số hộp còn lại; nếu lỗi, bắt ngoại lệ và in Lỗi: <thông báo>.
      case "5": In lời chào tạm biệt và break để thoát vòng lặp.
      case _: In cảnh báo lựa chọn không hợp lệ và quay lại đầu vòng lặp.

## 3. Mảng động khi thêm 1 đến 9 thuốc

Khởi tạo ban đầu trước khi thêm: size = 0, capacity = 1, copies = 0.

| Lần thêm | size | capacity | copies |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 4 | 3 |
| 4 | 4 | 4 | 3 |
| 5 | 5 | 8 | 7 |
| 6 | 6 | 8 | 7 |
| 7 | 7 | 8 | 7 |
| 8 | 8 | 8 | 7 |
| 9 | 9 | 16 | 15 |

 Tổng số lần chép khi thêm n thuốc: Khi mảng đầy tại các mốc kích thước là lũy thừa của 2 (1, 2, 4, 8, ..., 2^k < n), tổng số phần tử phải sao chép là tổng của cấp số nhân: 1 + 2 + 4 + ... + 2^k = 2^(k+1) - 1 < 2n. Như vậy tổng số lần chép xấp xỉ 2n (tuyến tính O(n)).
 Vì sao thêm vào cuối vẫn nhanh tính trung bình: Mặc dù ở các bước phải mở rộng vùng nhớ tốn chi phí O(n), nhưng tần suất xảy ra việc gấp đôi giảm theo cấp số nhân (càng về sau khoảng cách giữa hai lần gấp đôi càng lớn). Khi chia đều tổng chi phí chép của n lần thêm (khoảng 2n phép gán) cho n thao tác, chi phí trung bình (amortized time) cho mỗi lần append chỉ là (2n + n) / n = 3 phép tính, tức O(1).

## 4. Tìm theo mã và Big-O

 Số lần so sánh của find (với mảng có n phần tử):
   Mã nằm ở đầu mảng (vị trí 0): So sánh 1 lần (trường hợp tốt nhất).
   Mã nằm ở cuối mảng (vị trí n - 1): So sánh n lần.
   Mã không có trong mảng: Duyệt hết toàn bộ danh sách đang lưu nên so sánh n lần (trường hợp xấu nhất).

| Thao tác | Big-O | Lý do |
|---|---|---|
| append (không đổi vùng) | O(1) | Vẫn còn ô trống tại _data[_size], chỉ cần gán trực tiếp theo chỉ số và tăng _size lên 1. |
| append (đổi vùng lưu trữ) | O(n) | Phải cấp phát mảng mới kích thước 2n và dùng vòng lặp sao chép toàn bộ n phần tử hiện có sang vùng mới. (Chi phí khấu hao trung bình là O(1)). |
| find | O(n) | Tìm kiếm tuần tự từ chỉ số 0 đến size - 1; trường hợp xấu nhất (ở cuối hoặc không tồn tại) phải duyệt qua toàn bộ n phần tử. |
| items | O(n) | Phải duyệt qua đúng n phần tử đầu tiên của _data để tạo và trả về danh sách kết quả mới. |
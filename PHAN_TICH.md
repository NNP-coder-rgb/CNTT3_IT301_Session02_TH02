# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                                                       | Thông báo trong các bẫy                                           |
| --------- | ------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| 1         | Không               | In ra danh sách kho và thống kê số đầu sách, tổng số sách tồn và tổng tiền tồn | không có                                                          |
| 2         | string, number      | In ra thông báo thêm sách mã thành công                                        | Mã đã có thì chỉ hỏi số lượng, mã mới thì hỏi tên, giá, số lượng. |
| 3         | string              | Trừ tồn kho và in số sách còn lại                                              |                                                                   |
| 4         | Không               | In ra 3 đầu sách nhiều nhất                                                    | Thứ tự thay đổi linh tinh                                         |
| Menu      | string              | Lần lượt thực hiện các chức năng                                               | Báo lỗi và yêu cầu nhập lại                                       |

## 2. Luồng chương trình

1. Tạo kho = make_books().
2. Lặp mãi: in menu, đọc lựa chọn (bỏ khoảng trắng hai đầu).
3. Lựa chọn 1-4: gọi hàm nhập/in tương ứng; hàm nghiệp vụ ném ValueError khi sai, main bắt lỗi và in `Lỗi: <thông báo>`, kho giữ nguyên, quay lại bước 2.
4. Lựa chọn 5: in lời chào, thoát vòng lặp.
5. Lựa chọn khác: in thông báo không hợp lệ, quay lại bước 2.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Nếu gọi .sort() thì sẽ sửa trực tiếp trên mảng gộc mặc dù không làm tốn bộ nhớ phụ nhưng dữ liệu gốc bị thay đổi làm in sai thứ tự, và khi nhập sách mới không còn ở cuối kho nữa
vi vậy phải dùng sorted để tạo một bản sao rôi sắp xếp trên bản sao đó để không bị mắc những lỗi như thay đổi dữ liệu gốc, in sai thứ tự, ...
Bản sao chứa n phần tử nên độ phức tạp không gian là O(n)

## 4. Big-O

| Chức năng    | Big-O      | Lý do                                                        |
| ------------ | ---------- | ------------------------------------------------------------ |
| 1. Xem kho   | O(n)       | Duyệt một lần để in và cộng tổng                             |
| 2. Nhập sách | O(n)       | Tìm mã bằng duyệt tuần tự O(n); cộng dồn hoặc thêm cuối O(1) |
| 3. Bán sách  | O(n)       | Tìm mã tuần tự O(n); trừ tồn O(1)                            |
| 4. Top 3     | O(n log n) | Sắp xếp bản sao n phần tử                                    |

# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Với danh sách 4 đơn (`len(orders) = 4`), biểu thức `len(orders) - 1` có giá trị là `3`.
- Vòng lặp kiểm tra điều kiện `while i < len(orders) - 1` (tức `while i < 3`), với biến `i` bắt đầu từ `0` và tăng dần, do đó `i` chỉ chạy qua các giá trị: **0, 1, 2**.
- Khi `i = 3`, điều kiện `3 < 3` trả về `False` khiến vòng lặp kết thúc ngay.
- Vì vậy, đơn đứng ở vị trí cuối cùng trong danh sách (chỉ số `i = 3`, cụ thể trong danh sách `today` là đơn có mã `"DH1004"`) **không bao giờ được xét**.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week` gồm 3 đơn hàng:
- `orders[0]`: `{"code": "DH0901", "status": "Đã giao"}`
- `orders[1]`: `{"code": "DH0902", "status": "Đã hủy"}`
- `orders[2]`: `{"code": "DH0903", "status": "Đang giao"}`

Điều kiện lặp trong mã cũ: `i < len(orders) - 1` (tương đương `i < 2`).

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | `{"code": "DH0901", "status": "Đã giao"}` | Trạng thái hợp lệ; mã `"DH0901"` != `"DH0903"`; tăng `checked` lên 1, tăng `i` lên 1 |
| 2 | 1 | 1 | `{"code": "DH0902", "status": "Đã hủy"}` | Trạng thái `"Đã hủy"`, gặp lệnh `continue`, bỏ qua `checked += 1` và `i += 1` |
| 3 | 1 | 1 | `{"code": "DH0902", "status": "Đã hủy"}` | `i` vẫn bằng 1, tiếp tục gặp `continue`, bỏ qua `checked += 1` và `i += 1` |

Vì sao vòng lặp không dừng:
- Từ lượt thứ 2 trở đi, giá trị của `i` không còn thay đổi (mãi mãi bằng 1).
- Nguyên nhân: Khi gặp đơn có trạng thái `"Đã hủy"`, lệnh `continue` lập tức kết thúc lượt lặp hiện tại và quay về kiểm tra điều kiện lặp mà bỏ qua toàn bộ câu lệnh phía dưới, trong đó có lệnh tăng biến điều khiển `i += 1`.
- Do `i` không tăng và giữ nguyên giá trị `1`, điều kiện `i < 2` luôn luôn thỏa mãn (`True`), biến điều khiển không tiến dần đến điều kiện dừng, dẫn tới vòng lặp vô hạn (chương trình bị treo, đứng yên).

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua lệnh `i += 1`: lệnh `continue` ở dòng 11 (trong khối `if orders[i]["status"] == "Đã hủy": continue`).
- Cách viết lại thân vòng lặp sao cho ở mọi lượt, `i` đều tăng:
  + Loại bỏ lệnh `continue`.
  + Tăng `checked += 1` ngay khi đọc/xét đơn.
  + Kiểm tra nếu đơn có mã trùng khớp và trạng thái khác `"Đã hủy"` thì trả về `(i, checked)`.
  + Luôn tăng `i += 1` ở cuối mỗi lượt lặp trước khi sang lượt kế tiếp (và sửa điều kiện lặp thành `while i < len(orders):`).

Thân vòng lặp sau khi viết lại:
```python
    while i < len(orders):
        checked += 1
        if orders[i]["code"] == code and orders[i]["status"] != "Đã hủy":
            return i, checked
        i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

- Trong mã hiện tại (mã nguồn cũ), đơn đã hủy **KHÔNG** được cộng vào `checked`.
- Vì dòng lệnh `continue` nằm trước câu lệnh `checked += 1`. Khi gặp đơn `"Đã hủy"`, `continue` được kích hoạt ngay lập tức khiến luồng thực thi bỏ qua `checked += 1`.

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` phải trả về: `(None, 3)`.
- Không được trả về vị trí 1 vì:
  + Theo quy tắc nghiệp vụ: Đơn có trạng thái `"Đã hủy"` coi như không tồn tại trên hệ thống. Do đó, khi tra cứu phải coi như không tìm thấy và trả về vị trí là `None`, không được trả về vị trí `1`.
  + Số đơn đã xét là `3` vì thuật toán tìm kiếm tuần tự đã đọc qua cả 3 đơn hàng trong danh sách `week` (kể cả đơn đã hủy bị bỏ qua).

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có $n$ đơn hàng:
- **Trường hợp tốt nhất (Best Case)**:
  + Số đơn đã xét: **1**.
  + Xảy ra khi: Đơn hàng cần tìm nằm ngay ở vị trí đầu tiên (chỉ số `0`) của danh sách và trạng thái của đơn không phải là `"Đã hủy"`.
- **Trường hợp xấu nhất (Worst Case)**:
  + Số đơn đã xét: **n** (với $n \ge 1$; nếu danh sách rỗng $n = 0$ thì số đơn đã xét là `0`).
  + Xảy ra khi:
    + Đơn hàng cần tìm nằm ở vị trí cuối cùng của danh sách (chỉ số `n - 1`) và có trạng thái hợp lệ; HOẶC
    + Mã đơn cần tìm không tồn tại trong danh sách; HOẶC
    + Mã đơn cần tìm có xuất hiện trong danh sách nhưng mang trạng thái `"Đã hủy"` (và không còn đơn hợp lệ nào khác trùng mã ở sau).
    Khi đó thuật toán phải duyệt qua toàn bộ $n$ phần tử trong danh sách.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `orders = [{"code": "DH1001", "status": "Đang giao"}, {"code": "DH1002", "status": "Đã giao"}, {"code": "DH1004", "status": "Đang giao"}]`, tra `"DH1004"` | `(2, 3)` | `(2, 3)` |
| Mã không có | `orders = [{"code": "DH1001", "status": "Đang giao"}, {"code": "DH1002", "status": "Đã hủy"}]`, tra `"DH9999"` | `(None, 2)` | `(None, 2)` |
| Danh sách rỗng | `orders = []`, tra `"DH1001"` | `(None, 0)` | `(None, 0)` |

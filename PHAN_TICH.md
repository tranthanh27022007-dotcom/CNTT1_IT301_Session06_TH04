# Phân tích và thiết kế: lộ trình Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp biên / dữ liệu sai |
|---|---|---|---|
| Xem lộ trình | Không | In từng điểm theo thứ tự, đánh số từ 1 và nối bằng ` -> ` | Lộ trình rỗng: in `Lộ trình hiện đang trống.` |
| Chèn điểm dừng | Vị trí nguyên từ 1 đến n + 1 và tên điểm | Thêm tên đã bỏ khoảng trắng ở hai đầu; in vị trí và số điểm dịch | Cuối: dịch 0 điểm; đầu: dịch n điểm. Sai vị trí báo `Vị trí phải từ 1 đến n + 1`; tên rỗng hoặc dài hơn 40 ký tự báo `Tên điểm dừng phải có từ 1 đến 40 ký tự`. |
| Xóa điểm dừng | Vị trí nguyên từ 1 đến n | Trả về tên bị xóa và số điểm dịch; in tên và số điểm dịch | Cuối: dịch 0 điểm. Lộ trình rỗng hoặc vị trí sai báo `Vị trí phải từ 1 đến n`. |
| Đảo ngược | Chọn thao tác 1 | Đảo lộ trình tại chỗ và in số lần đổi chỗ | List rỗng hoặc một điểm: không đổi chỗ. |
| Xoay lộ trình | Chọn thao tác 2, nhập k từ 1 đến n | Đưa điểm thứ k lên đầu, giữ thứ tự các điểm còn lại; in số lần đổi chỗ | k = 1: giữ nguyên; k = n: điểm cuối lên đầu. Vị trí sai báo `Vị trí phải từ 1 đến n`. |
| Menu | Lựa chọn chính 1–5 hoặc phụ 1–2 | Chạy chức năng tương ứng; lựa chọn 5 in lời chúc rồi thoát | Vị trí không phải số nguyên báo `Vị trí phải là số nguyên`; lựa chọn phụ sai in `Lựa chọn không hợp lệ.`; lựa chọn chính không phải số in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`, còn số ngoài 1–5 in `Lựa chọn không hợp lệ.`. Lỗi nghiệp vụ chỉ hiện thông báo và tiếp tục vòng lặp. |

Các hàm nghiệp vụ nhận dữ liệu qua tham số, trả kết quả hoặc ném `ValueError`; không đọc hay in dữ liệu. Menu chịu trách nhiệm nhập/xuất và bắt lỗi nghiệp vụ để chương trình tiếp tục.

## 2. Luồng chương trình

```text
Tạo lộ trình mẫu
Lặp:
    In menu chính, đọc lựa chọn
    Nếu lựa chọn không hợp lệ: in thông báo, quay lại menu
    Nếu xem: in lộ trình có đánh số
    Nếu chèn: đọc vị trí và tên, gọi insert_stop, in số điểm dịch
    Nếu xóa: đọc vị trí, gọi remove_stop, in tên đã xóa và số điểm dịch
    Nếu sắp lại:
        Đọc lựa chọn phụ
        Nếu đảo ngược: gọi reverse_route
        Nếu xoay: đọc k, gọi rotate_route
        Nếu sai: in thông báo menu phụ
    Nếu thoát: in lời chúc và kết thúc
Mọi ValueError của thao tác được in thành "Lỗi: <thông báo>"; tiếp tục lặp
```

Khi chèn, mở rộng list bằng một ô ở cuối rồi dịch từ cuối về vị trí cần chèn để không ghi đè dữ liệu. Khi xóa, dịch từ vị trí bị xóa về phía trước rồi bỏ ô cuối.

## 3. Số điểm phải dịch

Với n điểm, vị trí giữa được gọi là m (1 < m < n). Số điểm dịch là số phần tử nằm sau vị trí chèn/xóa.

| Thao tác | Vị trí 1 | Vị trí giữa m | Vị trí cuối | Big-O |
|---|---:|---:|---:|---|
| Chèn | n | n - m + 1 | 0 (vị trí n + 1) | O(n) thời gian, O(1) phụ trợ |
| Xóa | n - 1 | n - m | 0 | O(n) thời gian, O(1) phụ trợ |

## 4. Xoay bằng ba lần đảo

Lộ trình mẫu `[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]`, xoay bắt đầu tại k = 3:

| Bước | Đoạn được đảo | Lộ trình sau bước |
|---|---|---|
| Ban đầu | — | `[Kho Quận 1, Chợ Bến Thành, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` |
| Đảo đoạn đầu | 1..k-1 | `[Chợ Bến Thành, Kho Quận 1, Nhà thờ Đức Bà, Landmark 81, Thảo Điền]` |
| Đảo đoạn sau | k..n | `[Chợ Bến Thành, Kho Quận 1, Thảo Điền, Landmark 81, Nhà thờ Đức Bà]` |
| Đảo cả list | 1..n | `[Nhà thờ Đức Bà, Landmark 81, Thảo Điền, Kho Quận 1, Chợ Bến Thành]` |

Gọi hai phần là A (các điểm trước k) và B (điểm k đến cuối). Đảo riêng từng phần cho `reverse(A) + reverse(B)`; đảo toàn bộ lần nữa sẽ cho `B + A`, trong đó thứ tự nội bộ của cả A và B được khôi phục. Đó chính là lộ trình xoay cần tìm.

Với độ dài hai phần lần lượt là `a = k - 1` và `b = n - k + 1`, số lần đổi chỗ là `floor(a/2) + floor(b/2) + floor(n/2)`, tức O(n) thời gian. Ba lần đảo thao tác trực tiếp trên list, chỉ dùng vài biến chỉ số và biến tạm đổi chỗ nên bộ nhớ phụ O(1). Cắt lát tạo các list tạm có tổng kích thước O(n), tốn thêm O(n) bộ nhớ.

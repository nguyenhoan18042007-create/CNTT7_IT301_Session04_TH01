# Highlands Membership CLI — phân tích và thiết kế

## 1. Dữ liệu và Input/Output
Lịch sử bills là list số tiền nguyên, thứ tự cũ trước mới sau. Mỗi hóa đơn được amount // 10000 điểm, rồi mới cộng các điểm lại; không lấy tổng tiền chia 10000 vì phần dư của từng hóa đơn không được gộp.

| Chức năng | Input | Output và dữ liệu sau thao tác |
|---|---|---|
| 1. Xem lịch sử | bills | Mỗi hóa đơn: "i. <tiền>"; sau đó "Điểm: <p> - Hạng: <hạng>". Mẫu 6 hóa đơn có 51 điểm, hạng Bạc |
| 2. Thêm hóa đơn | Chuỗi tiền nguyên 1000–5000000 | Append vào cuối sau khi kiểm tra hợp lệ; trả amount; menu in "Đã thêm hóa đơn <tiền>. Điểm mới: <p>." |
| 3. Đếm hóa đơn lớn | Ngưỡng nguyên dương | "Có <k> hóa đơn từ <ngưỡng> trở lên.", gồm cả bằng ngưỡng |
| 4. Hóa đơn lớn nhất | bills | "Hóa đơn lớn nhất: <tiền>"; không dùng max |
| 5. Thoát | Lựa chọn 5 | "Cảm ơn quý khách. Hẹn gặp lại!" rồi kết thúc |

Giữ nguyên make_bills, money, tier và show_menu có sẵn. Các hàm tính toán không input/print, không làm đổi bills. Menu mới thực hiện nhập/xuất. Hạng: dưới 50 Thành viên; 50–99 Bạc; 100–199 Vàng; từ 200 Kim cương.

## 2. Cơ sở, bước đệ quy và tính dừng
- total_points([]) = 0. Với list không rỗng: bills[0] // 10000 + total_points(bills[1:]).
- count_big([], t) = 0. Với list không rỗng: cộng 1 nếu bills[0] >= t, ngược lại cộng 0, vào count_big(bills[1:], t).
- largest([]) = None. Với list không rỗng: gọi largest trên đuôi đúng một lần; nếu đuôi rỗng hoặc đầu không nhỏ hơn kết quả đuôi thì trả đầu, ngược lại trả kết quả đuôi. Một hóa đơn được giữ nguyên; các giá trị bằng nhau không gây lỗi.
- Mỗi lời gọi con có độ dài giảm 1, nên sau n bước gặp list rỗng. Không dùng vòng lặp trong ba hàm này.

Chuỗi gọi:
~~~text
total_points([45000,120000,59000])
= 4 + total_points([120000,59000])
= 4 + 12 + total_points([59000])
= 4 + 12 + 5 + total_points([])
= 4 + 12 + 5 + 0 = 21
~~~
Giá trị trả khi tháo stack: 0 → 5 → 17 → 21. Đúng theo quy tắc của từng hóa đơn.

## 3. Các bẫy dữ liệu
| Tình huống | Xử lý |
|---|---|
| bills = [] | Điểm 0, đếm 0, largest trả None. Chức năng 1 hoặc 4 in "Chưa có hóa đơn nào." |
| Một hóa đơn 9999 / 10000 | 0 / 1 điểm |
| Tiền ngoài khoảng hoặc không nguyên | ValueError("Số tiền phải là số nguyên từ 1.000 đến 5.000.000"); lịch sử giữ nguyên; menu thêm tiền tố "Lỗi: " |
| Ngưỡng <= 0 hoặc không nguyên | ValueError("Ngưỡng phải là số nguyên dương") |
| Menu ngoài 1–5 | "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.", hỏi lại |
| EOF hoặc Ctrl+C | In lời chào rồi thoát |
| Lịch sử vượt độ sâu đệ quy | Menu bắt RecursionError, thông báo lỗi và quay lại, không tăng recursionlimit |

Sau thêm 95000 vào mẫu, tổng điểm = 60; ngưỡng 60000 có 4 hóa đơn; lớn nhất 210000. Mỗi đầu vào lỗi được kiểm tra trước khi append.

## 4. Luồng chương trình
1. Khởi tạo bills bằng bản sao mẫu.
2. Lặp in menu, đọc lựa chọn đã bỏ khoảng trắng.
3. Thực hiện chức năng tương ứng; kiểm tra dữ liệu trước khi thay đổi lịch sử.
4. Bắt ValueError để in "Lỗi: <thông báo>" rồi quay lại. Lựa chọn 5 kết thúc.
5. Vòng lặp chỉ nằm ở giao diện; hàm tổng điểm, đếm, lớn nhất dùng đệ quy.

## 5. Nếu hội viên có 5000 hóa đơn
Ba hàm tạo khoảng n + 1 khung đệ quy, vượt giới hạn thông thường khoảng 1000 của Python và gây RecursionError trước khi hoàn tất. Menu xử lý lỗi này; các hàm nghiệp vụ vẫn có giới hạn do yêu cầu bắt buộc đệ quy. Không khẳng định hỗ trợ 5000 hóa đơn và không tăng giới hạn toàn cục.

Do bills[1:] tạo list mới, tổng số tham chiếu sao chép là (n-1) + ... + 1 = n(n-1)/2, nên ba hàm có thời gian O(n²), bộ nhớ phụ đỉnh O(n²) cho các lát cắt đang được giữ, cộng O(n) stack. Số lời gọi chỉ O(n). Nếu dùng chỉ số phụ sẽ tránh sao chép đuôi nhưng vẫn O(n) stack; sản phẩm thực tế nên cân nhắc vòng lặp khi được phép. largest chỉ gọi đuôi một lần, tránh tính lặp.

## 6. Kiểm chứng
Giữ nguyên kiem_tra.py, chạy từ thư mục bài. Xem KET_QUA.txt cho kết quả bộ kiểm tra gốc và các ca bổ sung.

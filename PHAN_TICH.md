# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | `principal` (`str` qua `parse_money`), `rate` (`str` qua `parse_rate`) | `Đã lưu: gửi <tiền>, lãi <x.yy>%/năm.` | Tiền ngoài `[1.000.000, 10.000.000.000]`: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`; Lãi ngoài `[0, 20]` hoặc quá 2 số lẻ: `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân` |
| 2 | `months` (`str` qua `read_count`, 1–600) | `Sau <n> tháng: <tiền>` | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; Sai số tháng (`601`, `0`, `abc`): `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| 3 | `target` (`str` qua `parse_money`) | `Cần <k> tháng để đạt <tiền>.` (`0` nếu đã đạt sẵn) | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; Lãi tháng = `0`: `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`; Cần `> 600` tháng: `Lỗi: Cần hơn 600 tháng để đạt mục tiêu`; Mục tiêu sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000` |
| 4 | `years` (`str` qua `read_count`, 1–50) | Từng dòng `Năm <i>: <tiền>` (`i` từ `1` đến `years`) | Chưa nhập chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`; Sai số năm: `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| 5 & Menu | `choice` (`str`) | `5` → `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` và thoát | Nhập sai (`abc`, `7`, rỗng): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `principal = None`, `rate_bp = None`.
2. Lặp `while True`:
   - Gọi `show_menu()` và đọc `choice`.
   - `1` → đọc tiền gửi (`parse_money`) và lãi suất (`parse_rate`) trong `try...except ValueError`; chỉ cập nhật `principal`, `rate_bp` khi cả hai hợp lệ.
   - `2`, `3`, `4` → nếu `principal is None` thì in `Chưa nhập tiền gửi và lãi suất (chức năng 1).` và quay lại menu; ngược lại đọc tham số, gọi hàm đệ quy tương ứng trong `try...except ValueError` để bắt mọi lỗi đầu vào/biên mà không dừng chương trình.
   - `5` → in `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` và `break`.
   - Khác `1–5` → in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after` | `months <= 0` → trả `principal` | Tính `interest = principal * rate_bp // 120000`, gọi `balance_after(principal + interest, rate_bp, months - 1)` | Tham số `months` giảm đúng `1` ở mỗi tầng nên chắc chắn chạm `0` sau `months` bước |
| `months_to_reach` | `principal >= target` → trả `months`; `months >= 600` → ném `ValueError`; `interest <= 0` → ném `ValueError` | Gọi `months_to_reach(principal + interest, rate_bp, target, months + 1)` | `months` tăng `1` mỗi tầng tới tối đa `600`, đồng thời chặn ngay nếu `interest <= 0` (kể cả khi `rate_bp == 0`) nên không bao giờ lặp vô hạn |
| `yearly_table` | `years <= 0` → trả `[]` | Tính `year_end = balance_after(principal, rate_bp, 12)`, trả `[year_end] + yearly_table(year_end, rate_bp, years - 1)` | Tham số `years` giảm `1` mỗi tầng nên chắc chắn chạm `0` sau `years` bước |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- Hàm `months_to_reach` gọi tối đa **`601` tầng** trên ngăn xếp lời gọi (từ `months = 0` đến `months = 600`, chạm ngưỡng `months >= MAX_MONTHS` sẽ dừng và báo `ValueError("Cần hơn 600 tháng để đạt mục tiêu")`).
- Giới hạn `MAX_MONTHS = 600` (50 năm) vừa phù hợp thực tế tài chính, vừa giữ độ sâu ngăn xếp thấp hơn hẳn giới hạn mặc định của Python (~`1.000` tầng) nên đảm bảo không bao giờ gây lỗi **`RecursionError`**.

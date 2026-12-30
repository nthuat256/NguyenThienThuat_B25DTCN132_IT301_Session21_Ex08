# PHÂN TÍCH LỖI – DOANH THU THEO KHOẢNG NGÀY

## 1. Mảng cộng dồn và lỗi ở khoảng ngày 3 đến 5

Doanh thu mẫu: [42, 38, 51, 60, 75, 80, 47, 39, 55, 63] (triệu đồng).

Mảng cộng dồn đúng: **[0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]**.

Công thức cũ lấy **prefix[5] - prefix[3] = 266 - 131 = 135**. Phép trừ này thực chất chỉ cộng doanh thu ngày 4 và 5 (60 + 75), bỏ sót ngày 3 (51 triệu đồng).

## 2. Chuyển ngày trên lịch sang đoạn mảng

Ngày trên lịch đếm từ 1 và bao gồm hai đầu, trong khi chỉ số mảng đếm từ 0 và lát cắt không lấy cận phải.

| Khoảng chọn | Đoạn dữ liệu | lo | hi | Phép trừ |
|---|---|---:|---:|---|
| Ngày 3 đến hết 5 | revenue[2:5] | 2 | 5 | prefix[5] - prefix[2] |
| Ngày first_day đến last_day | revenue[first_day - 1:last_day] | first_day - 1 | last_day | prefix[last_day] - prefix[first_day - 1] |

Sau khi sửa: ngày 3 đến 5 = **266 - 80 = 186** triệu đồng, tương ứng **51 + 60 + 75**.

## 3. Vì sao một ngày luôn ra 0?

Hàm cũ lấy prefix[d] - prefix[d] khi chọn ngày d đến d, nên kết quả luôn bằng 0.

Sau khi sửa, ngày 1 đến 1 dùng **prefix[1] - prefix[0] = 42 - 0 = 42**. Ngày 7 đến 7 dùng **prefix[7] - prefix[6] = 393 - 346 = 47** triệu đồng.

## 4. Vì sao không vượt chỉ số?

Với n ngày, prefix có n + 1 phần tử, chỉ số từ 0 đến n. Vì **1 <= first_day <= last_day <= n**, nên **0 <= first_day - 1 < n**, đồng thời **1 <= last_day <= n**. Cả hai chỉ số đều thuộc mảng. Khi first_day = 1, công thức dùng **prefix[0] = 0**, không truy cập chỉ số âm.

## 5. Nguyên nhân chạy chậm và số phép tính

Dòng **prefix = build_prefix(revenue)** đặt trong vòng lặp của answer_all gây lỗi hiệu năng: với mỗi truy vấn, chương trình lại duyệt toàn bộ dữ liệu để dựng mảng cộng dồn.

Với 20.000 ngày và 20.000 truy vấn, bản cũ thực hiện khoảng **400.000.000 phép cộng** để dựng prefix. Bản sửa dựng prefix đúng một lần, chỉ cần **20.000 phép cộng** và thêm **20.000 phép trừ** để trả lời tất cả truy vấn.

## 6. Khi thay đổi doanh thu một ngày

Mảng cộng dồn lưu tổng từ lúc được dựng. Nếu sửa doanh thu trong revenue mà không cập nhật prefix, các câu trả lời dùng prefix cũ có thể không còn chính xác. Cần xây dựng lại prefix trước khi tính tiếp hoặc dùng cấu trúc dữ liệu hỗ trợ cập nhật (không thuộc yêu cầu bài).

## 7. Độ phức tạp của answer_all

Gọi n là số ngày, q là số câu hỏi.

- **Trước khi sửa:** Dựng prefix cho từng truy vấn, tổng thời gian **O(nq)**; bộ nhớ **O(n + q)** nếu tính danh sách kết quả.
- **Sau khi sửa:** Dựng prefix một lần **O(n)**; mỗi câu trả lời một phép trừ **O(1)**; tổng thời gian **O(n + q)**, bộ nhớ **O(n + q)**.
- Nếu queries rỗng, hàm trả danh sách rỗng; việc dựng prefix vẫn đúng yêu cầu dựng một lần.

## 8. Năm bộ dữ liệu thử

Sử dụng doanh thu mẫu [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]. Kết quả chạy thực tế đã đối chiếu với cộng tay:

| Bộ dữ liệu | Cộng tay, kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Một ngày đầu: (1, 1) | 42 | 42 triệu đồng |
| Một ngày cuối: (10, 10) | 63 | 63 triệu đồng |
| Cả kỳ: (1, 10) | 42 + 38 + 51 + 60 + 75 + 80 + 47 + 39 + 55 + 63 = 550 | 550 triệu đồng |
| Hai ngày liền nhau: (3, 4) | 51 + 60 = 111 | 111 triệu đồng |
| Không có câu hỏi: [] | Không có dòng kết quả | [] |

Kiểm tra bổ sung: (3, 5) cho kết quả **186**, (7, 7) cho kết quả **47**. Chạy **pytest -q** với file test gốc: **5 passed**.

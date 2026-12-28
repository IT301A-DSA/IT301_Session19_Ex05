# Phân tích lỗi gom tuyến

## 1. Chạy tay với TD-11

Đoạn có hai đầu mút tính cả hai phía.

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn trước vòng |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | lo = 2 | 6 |
| 2 | 2 | 5 | 3 | Q3-02 | lo = 3 | 4 |
| 3 | 3 | 5 | 4 | TD-05 | lo = 4 | 3 |
| 4 | 4 | 5 | 4 | TD-05 | lo = 4 | 2 |
| 5 | 4 | 5 | 4 | TD-05 | lo = 4 | 2 |

## 2. Câu hỏi soát lỗi

Câu 3, đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không? Từ vòng 4 câu trả lời là không. Lệnh `lo = mid` giữ lại phần tử đã xét. Sửa thành `lo = mid + 1`.

## 3. Lỗi thứ hai

Chỉ sửa lo rồi tìm AA-00.

| Vòng | lo | hi | mid | routes[mid] | Quyết định |
|---|---:|---:|---:|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | hi = 2 |
| 2 | 0 | 2 | 1 | Q1-01 | hi = 1 |
| 3 | 0 | 1 | 0 | BT-02 | hi = 0 |
| 4 | 0 | 0 | 0 | BT-02 | hi = 0 |
| 5 | 0 | 0 | 0 | BT-02 | hi = 0 |

Hàm vẫn treo vì `hi = mid` giữ lại phần tử đã xét. Sửa thành `hi = mid - 1`.

## 4. Vì sao ba tuyến đầu không treo

Q1-07 trùng mid = 2 ngay vòng đầu. Với BT-02, hi lần lượt thành 2 rồi 1, sau đó mid = 0. Với Q1-01, hi thành 2 rồi mid = 1 trùng đích. Cả ba tìm thấy trước khi gặp đoạn không thu hẹp.

## 5. Vì sao bản sửa luôn dừng

Khi chưa tìm thấy, mid thuộc [lo, hi]. Nếu mã nhỏ hơn đích, lo mới bằng mid + 1. Nếu lớn hơn, hi mới bằng mid - 1. Cả hai đều loại ít nhất một phần tử. Độ dài đoạn là số nguyên không âm và giảm cho tới khi rỗng, khi đó trả None.

## 6. Tối đa với 500 tuyến

Tối đa 9 vòng vì 2^8 = 256 và 2^9 = 512. Mỗi vòng chưa tìm thấy giữ lại nhiều nhất một nửa số phần tử, làm tròn xuống.

## 7. Độ phức tạp

Thời gian O(log n), bộ nhớ phụ O(1).

## 8. Bộ dữ liệu thử

| Dữ liệu (list, mã) | Mong đợi | Thực tế |
|---|---|---|
| [], Q1-01 | None | None |
| [Q1-01], AA-00 và ZZ-99 | None, None | None, None |
| [Q1-01, Q1-07], tìm lần lượt hai mã | 0, 1 | 0, 1 |
| Danh sách đề, BT-02 | 0 | 0 |
| Danh sách đề, TD-11 | 5 | 5 |
| Danh sách đề, Q2-04 | None | None |

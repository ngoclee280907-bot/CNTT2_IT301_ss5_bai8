# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| pop(0) | B, C, D, E, F dịch trái | 5 | 6 |
| pop(5) | Không có | 0 | 1 |
| insert(0, x) | A, B, C, D, E, F dịch phải | 6 | 5 |
| insert(6, x) | Không có | 0 | -1 |

Công thức đúng:
- pop(i): n - i - 1
- insert(i, x): n - i

## 2. pop(-1)

Mã cũ tính 6 - (-1) = 7
Cần đổi chỉ số -1 thành -1 + 6 = 5
Kết quả đúng: 6 - 5 - 1 = 0

## 3. insert(99, x)

Chỉ số 99 được kẹp về 6.
Mã cũ tính 6 - 6 - 1 = -1
Kết quả đúng: 6 - 6 = 0

## 4. queue_cost: vì sao gấp đôi; công thức đóng

Mã cũ không tính đến việc hàng ngắn đi sau mỗi lần pop(0)
Công thức tổng quát: S = k * (2*n - k - 1) / 2
Khi k = n: S = n * (n - 1) / 2
Mã cũ tính n*n nên kết quả gần gấp đôi

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

- pop(0): dịch 19999900000 tham chiếu, O(n^2)
- Đảo hàng rồi pop(): đảo 100000 cặp phần tử, tương ứng 200000 lượt ghi tham chiếu Các lần pop() không phải dịch, O(n)
Cách thứ hai hiệu quả hơn

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| shift_cost("pop", 0, 0) | ValueError | ValueError |
| shift_cost("pop", 6, -6) | 5 | 5 |
| shift_cost("insert", 6, -99) | 6 | 6 |
| queue_cost(5, 10) | 10 | 10 |
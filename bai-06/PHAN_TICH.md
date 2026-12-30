# Phân tích lỗi: trung bình trượt lượt tìm kiếm

Dữ liệu mẫu: `counts = [40, 55, 70, 120, 90, 60, 30, 85]` (giờ 0..7, n = 8).

## 1. Chạy tay mã hiện tại (k = 3)

Trước vòng lặp: `total = sum(counts[:3]) = 40 + 55 + 70 = 165`, `result = [165]` (cửa sổ đầu đúng).

| i | counts[i] | total sau vòng (mã cũ) | Tổng đúng của cửa sổ `counts[i-2:i+1]` | Đúng/sai |
|---|---|---|---|---|
| 3 | 120 | 165 + 120 = 285 | 55 + 70 + 120 = 245 | sai (+40) |
| 4 | 90 | 285 + 90 = 375 | 70 + 120 + 90 = 280 | sai (+95) |
| 5 | 60 | 375 + 60 = 435 | 120 + 90 + 60 = 270 | sai (+165) |
| 6 | 30 | 435 + 30 = 465 | 90 + 60 + 30 = 180 | sai (+285) |
| 7 | 85 | 465 + 85 = 550 | 60 + 30 + 85 = 175 | sai (+375) |

Mã cũ ra các tổng `[165, 285, 375, 435, 465, 550]`, chia 3 được `55.0 95.0 125.0 145.0 155.0 183.3`, đúng như màn hình. Chỉ giá trị đầu đúng.

## 2. Dòng làm tổng chỉ tăng

```python
total += counts[i]          # sai: chỉ cộng giờ mới vào, không trừ giờ cũ
total += counts[i] - counts[i - k]   # đúng
```

Lỗi trái với **B3** của giải thuật: "cộng giờ mới **và trừ giờ vừa ra khỏi cửa sổ**". Mã cũ bỏ bước trừ, nên `total` chỉ cộng dồn, thực chất thành tổng cộng dồn từ giờ 0 (vì vậy k = 1 cũng ra `40 95 165 ...`). Vì số lượt tìm kiếm không âm nên tổng không bao giờ giảm, và cuối cùng 550 / 3 = 183,3, vượt cả giờ đông nhất (120).

Ở vòng `i = 3` (k = 3), cửa sổ cũ là giờ 0, 1, 2; cửa sổ mới là giờ 1, 2, 3. Giờ vừa ra khỏi cửa sổ là `counts[i - k] = counts[0] = 40` và phải bị trừ: `165 + 120 - 40 = 245`.

## 3. Vì sao k = 8 vẫn đúng

Khi k = n = 8, `sum(counts[:8])` đã là tổng cả dãy = 550 và `range(8, 8)` rỗng, nên vòng lặp (nơi có lỗi) **không chạy lần nào**. Kết quả `[550]`, trung bình 68,8, đúng. Bài học: bộ dữ liệu thử chỉ có trường hợp "một cửa sổ là cả dãy" không bao giờ đi vào đoạn mã trượt, nên không phát hiện lỗi. Phải thử cả cửa sổ k nhỏ (k = 1, k = 3), trường hợp biên (k = n, k = n + 1, k <= 0, dãy rỗng) và đối chiếu với `sum(counts[i:i + k])` trên nhiều dữ liệu.

## 4. k lớn hơn số giờ (k = 9)

- **Mã hiện tại:** `counts[:9]` chỉ cắt được 8 phần tử, nên `total = 550`, `result = [550]`; vòng `range(9, 8)` rỗng. `moving_average` chia 550 / 9 = 61,1 nên biểu đồ vẽ một điểm vô nghĩa (trung bình của 9 giờ nhưng chỉ có 8 giờ).
- **Theo đặc tả:** số cửa sổ là `n - k + 1 = 0`, nên trả `[]`, và `average_line` in `TB 9 giờ: (không đủ dữ liệu)`.
- **Vì sao `[]` hợp lý hơn báo lỗi:** k = 9 là đầu vào hợp lệ về mặt kiểu (người dùng chỉ chọn cửa sổ rộng hơn dữ liệu hiện có), không phải lỗi lập trình. Kết quả đúng toán học là "không có cửa sổ nào", và `average_line` đã có sẵn nhánh `if not averages` để xử lý. Báo lỗi sẽ làm trang vỡ khi dữ liệu mới có ít giờ (ví dụ đầu ngày). Ngược lại k <= 0 là đầu vào sai nên mới báo `ValueError`.

## 5. k = 0

`ZeroDivisionError` phát sinh ở **`moving_average`**, tại `total / k`. Trước đó `window_sums(counts, 0)` không báo gì: `sum(counts[:0]) = 0`, vòng `range(0, 8)` chạy và cộng dồn, trả về danh sách 9 phần tử vô nghĩa. Lỗi chia cho 0 chỉ là hậu quả muộn, thông báo khó hiểu và không chỉ ra nguyên nhân.

Nên kiểm tra ngay trong `window_sums` (B1): đây là nơi k định nghĩa cửa sổ, nên đầu vào sai bị chặn sớm nhất, mọi hàm gọi nó (`moving_average`, `average_line`, nơi khác) đều được bảo vệ, và thông báo `k phải lớn hơn 0` nói đúng nguyên nhân. Nó còn chặn cả k âm, trường hợp mà `moving_average` không gây ZeroDivisionError nhưng vẫn cho kết quả sai.

## 6. Chạy tay sau khi sửa (k = 3)

Khởi tạo `total = 165`, `result = [165]`; mỗi vòng `total += counts[i] - counts[i - 3]`:

| i | counts[i] | counts[i - 3] ra khỏi cửa sổ | total |
|---|---|---|---|
| 3 | 120 | 40 | 165 + 120 - 40 = 245 |
| 4 | 90 | 55 | 245 + 90 - 55 = 280 |
| 5 | 60 | 70 | 280 + 60 - 70 = 270 |
| 6 | 30 | 120 | 270 + 30 - 120 = 180 |
| 7 | 85 | 90 | 180 + 85 - 90 = 175 |

Sáu tổng: `[165, 245, 280, 270, 180, 175]`, trung bình `55.0 81.7 93.3 90.0 60.0 58.3`.

Trung bình cao nhất là **280 / 3 = 93,3**, ở cửa sổ giờ **2, 3, 4** (70 + 120 + 90). Nên chạy quảng cáo quanh giờ 2-4 chứ không phải cuối ngày.

## 7. Số phép tính và độ phức tạp (n = 200.000, k = 50.000)

- **Tính lại từ đầu:** có `n - k + 1 = 150.001` cửa sổ, mỗi cửa sổ cộng k = 50.000 số (khoảng k - 1 phép cộng): 150.001 × 50.000 ≈ **7,5 tỷ phép cộng**. Độ phức tạp **O((n - k + 1) · k)**, trường hợp xấu nhất (k ≈ n/2) là O(n²).
- **Cửa sổ trượt:** tổng đầu cần khoảng k - 1 = 49.999 phép cộng; mỗi bước trượt 1 phép cộng + 1 phép trừ, 150.000 bước × 2 = 300.000. Tổng ≈ **350.000 phép**. Độ phức tạp **O(n)** thời gian, không phụ thuộc k.
- Bộ nhớ phụ: O(n - k + 1) cho danh sách kết quả (ngoài ra chỉ vài biến).
- Tỉ lệ ≈ 7,5 tỷ / 350 nghìn ≈ 21.000 lần.

## 8. Bộ dữ liệu thử

Dữ liệu mẫu `COUNTS = [40, 55, 70, 120, 90, 60, 30, 85]` (n = 8). Cột "Kết quả cũ" là chạy thật trên mã chưa sửa, cột cuối là chạy thật sau khi sửa.

| Dữ liệu | Kết quả mong đợi (cộng tay) | Kết quả cũ | Kết quả sau khi sửa |
|---|---|---|---|
| `COUNTS`, k = 1 | chính dãy gốc `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 95, 165, 285, 375, 435, 465, 550]` (sai) | `[40, 55, 70, 120, 90, 60, 30, 85]` |
| `COUNTS`, k = n = 8 | một cửa sổ: tổng cả dãy `[550]` | `[550]` (đúng do may mắn) | `[550]` |
| `COUNTS`, k = n + 1 = 9 | không có cửa sổ: `[]` | `[550]` (sai) | `[]` |
| dãy rỗng `[]`, k = 1 | không có cửa sổ: `[]` | `[0]` (sai) | `[]` |
| `COUNTS`, k = 0 | `ValueError("k phải lớn hơn 0")` | không báo lỗi ở `window_sums`; `ZeroDivisionError` ở `moving_average` | `ValueError('k phải lớn hơn 0')` |

Ghi chú thêm: k = -3 cũng báo `ValueError("k phải lớn hơn 0")`; dãy rỗng với k = 0 cũng báo `ValueError` (k được kiểm tra trước).

Kiểm tra toàn bộ: `python luot_tim_kiem.py` in đúng 5 dòng của đề (`TB 3 giờ: 55.0 81.7 93.3 90.0 60.0 58.3`, ..., `Lỗi: k phải lớn hơn 0`) và `pytest -q` báo `6 passed` (trước khi sửa: `6 failed`).

## Cách sửa (chỉ `window_sums`)

```python
def window_sums(counts, k):
    if k <= 0:
        raise ValueError("k phải lớn hơn 0")      # B1
    if k > len(counts):
        return []                                  # B1
    total = sum(counts[:k])                        # B2
    result = [total]
    for i in range(k, len(counts)):
        total += counts[i] - counts[i - k]         # B3: cộng giờ mới, trừ giờ cũ
        result.append(total)                       # B4
    return result
```

`moving_average`, `average_line` và đoạn chạy thử giữ nguyên.

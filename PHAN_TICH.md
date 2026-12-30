# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Với bộ 2: `prices = [480]`, `budget = 960` (`len(prices) = 1`):
- Vòng ngoài: `i = 0` (`range(1)`).
- Vòng trong mã cũ: `for j in range(i, len(prices)):` → `j = 0` (`range(0, 1)`).
- Kiểm tra: `prices[0] + prices[0] == 480 + 480 == 960` → `True`.
- `brute` hiện tại trả về **`(0, 0)`** (tự ghép một dịch vụ với chính nó, sai đặc tả vì chỉ có 1 dịch vụ nên phải trả `None`).

**Dòng sai:** `for j in range(i, len(prices)):` → phải sửa thành **`for j in range(i + 1, len(prices)):`**.

**Vì sao bản đối chiếu sai nguy hiểm hơn hàm cần kiểm tra sai:** bản đối chiếu đóng vai trò "thước đo chân lý" để nghiệm thu mọi hàm mới. Nếu thước đo sai, nó sẽ:
- **Báo sai oan hàm đúng** (khiến nhóm nghi ngờ hoặc loại bỏ giải pháp tối ưu đúng như `find_hash`), và
- **Bỏ lọt hàm sai** nếu hàm mới tình cờ mắc cùng lỗi với bản đối chiếu (như tự ghép `i == j`).

## 2. Bộ 5: hai cặp đúng

Với bộ 5: `prices = [400, 100, 500, 200]`, `budget = 600`:
- `brute` (sau khi sửa `i + 1`) trả **`(0, 3)`** (`400 + 200 = 600`).
- `find_hash` trả **`(1, 2)`** (`100 + 500 = 600`).

**Cả hai đều là đáp án hợp lệ**, vì đều thỏa `0 <= i < j < 4` và tổng bằng `600`.

**Dòng sai trong `is_valid`:**
```python
return result == brute(prices, budget)
```
Việc so sánh bằng `==` ép mọi hàm phải trả **đúng một cặp giống hệt** `brute`, nên loại nhầm `find_hash` ở bộ 5 (và mọi bộ có nhiều hơn một cặp đúng).

## 3. Ba điều kiện của một cặp hợp lệ

Để `result = (i, j)` là một đáp án hợp lệ khi bài toán có nghiệm, cần đủ cả ba điều kiện (và `i, j` là số nguyên không phải `bool`):

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| 1. Chỉ số nằm trong biên hợp lệ của list: `0 <= i < len(prices)` và `0 <= j < len(prices)` | Với `prices = [400, 100, 500, 200]`, `budget = 600`: loại `(1, 4)` (chỉ số `4` vượt ngoài list) và `(-1, 1)` trên `[300, 300]` (chỉ số âm). |
| 2. Hai chỉ số khác nhau và đúng thứ tự chặt: `i < j` | Với `[400, 100, 500, 200]`, `budget = 600`: loại `(3, 0)` (đảo ngược thứ tự `j, i`) và `(0, 0)` (tự ghép một phần tử với chính nó). |
| 3. Tổng giá trị đúng bằng voucher: `prices[i] + prices[j] == budget` | Với `[400, 100, 500, 200]`, `budget = 600`: loại `(0, 1)` vì `400 + 100 = 500 != 600`. |

## 4. Trường hợp không có cặp

- **Vì sao vẫn phải gọi `brute` khi kiểm tra không có cặp:** để xác minh chắc chắn bộ dữ liệu đó **thực sự vô nghiệm**. Nếu không gọi `brute` mà chấp nhận `result is None` ngay, thì một hàm lỗi luôn trả `None` sẽ vượt qua mọi bộ có nghiệm.
- **Hàm trả `(0, 1)` cho list rỗng `([], 500)` bị bắt ở nhánh nào:**
  ```python
  if brute(prices, budget) is None:
      return result is None
  ```
  `brute([], 500)` trả `None`, nên nhánh này trả về `(0, 1) is None` → **`False`** ngay lập tức, không bao giờ đi tới dòng truy cập `prices[i] + prices[j]` nên cũng không gây `IndexError`.

## 5. adjacent_only sau khi sửa

- **Vì sao `adjacent_only` qua được bộ 4:** `([150, 320, 480, 250, 600, 410], 730)` tình cờ có cặp đúng đứng **kề nhau** là `(2, 3)` (`480 + 250 = 730`).
- **Vì sao `adjacent_only` qua được bộ 5:** `([400, 100, 500, 200], 600)` cũng có cặp đúng đứng **kề nhau** là `(1, 2)` (`100 + 500 = 600`).
- **Bộ 6:** `([100, 500, 300, 400], 500)` chỉ có duy nhất một cặp đúng là `(0, 3)` (`100 + 400 = 500`) — **không kề nhau**, nên `adjacent_only` trả `None` và bị bắt.
- **Nếu bỏ bộ 6 khỏi danh sách:** `adjacent_only` sẽ báo **`adjacent_only: đạt mọi bộ`**, khiến bộ đối chiếu bỏ lọt một hàm sai.

## 6. Hai bộ dữ liệu bổ sung

1. **Bắt hàm trả vị trí ngược `(j, i)`:** `([200, 500], 700)`
   - Đáp án hợp lệ duy nhất: `(0, 1)`.
   - Hàm lỗi trả `(1, 0)` sẽ bị `is_valid` từ chối (`False`) vì vi phạm `i < j`.
2. **Bắt hàm ghép một giá với chính nó:** `([300, 100], 600)`
   - Đáp án hợp lệ duy nhất: `None` (không có hai phần tử khác nhau có tổng `600`).
   - Hàm lỗi ghép phần tử đầu với chính nó trả `(0, 0)` sẽ bị `is_valid` từ chối (`False`).

## 7. Chi phí của bộ đối chiếu

Với `m` bộ dữ liệu, mỗi bộ gồm `n` giá:
- Mỗi bộ gọi `brute` duyệt hai vòng lặp lồng nhau → tốn **O(n²)** thời gian trong trường hợp xấu nhất (tối đa `n(n - 1)/2` phép cộng).
- Khi chạy qua `m` bộ (giả sử `func` không chậm hơn `O(n²)`), tổng thời gian của `cross_check` là **O(m · n²)**.
- Bộ nhớ phụ: **O(1)** cho `brute` và `is_valid`; **O(m)** cho list `wrong`.

**Vì sao bộ đối chiếu chỉ dùng dữ liệu nhỏ:** vì `brute` có độ phức tạp bậc hai `O(n²)`; nếu dùng `n` lớn (hàng trăm nghìn giá), thời gian đối chiếu sẽ rất lâu. Trong khi đó, các lỗi logic, lỗi biên, lỗi thứ tự chỉ số và lỗi ghép trùng đều dễ dàng bộc lộ trên nhiều bộ dữ liệu nhỏ có tính đại diện cao.

## 8. Kết quả cross_check sau khi sửa

Kết quả chạy thực tế trên 6 bộ dữ liệu `cases` của kịch bản:

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | `[]` (`find_hash: đạt mọi bộ`) |
| `adjacent_only` | `[6]` (`adjacent_only: sai ở bộ 6`) |
| `lambda prices, budget: None` (luôn trả `None`) | `[3, 4, 5, 6]` (sai ở bộ 3, 4, 5, 6) |

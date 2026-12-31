# Phân tích và thiết kế: ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh mục** | Chọn `1` (`str`) | In từng phụ kiện `<stt>. <mã> \| <tên> \| <giá>` (từ 1) và cuối cùng `Có <n> phụ kiện` | Luôn giữ đúng thứ tự tăng dần theo `(giá, mã)`. |
| **2. Ghép vừa đúng ngân sách** | Chọn `2`, sau đó nhập ngân sách (`str`, từ `1.000` đến `50.000.000`, được có dấu `.`) | Có cặp: `<ngân sách>: <cặp>, <s> bước`<br>Không có: `<ngân sách>: không có hai món nào vừa đúng, <s> bước` | • **Bẫy 1 (không ghép với chính nó):** `180.000đ` chỉ có 1 món `90.000đ` → không có cặp, `7` bước.<br>• **Bẫy 2 (hai món cùng giá):** `500.000đ` ghép được `FS207` và `FS209` (`250.000đ`).<br>• **Tiền sai:** `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000`.<br>• **Bẫy 5 (300.000 món):** chạy dưới 2 giây, số bước $\le n - 1$. |
| **3. Ghép sát ngân sách nhất** | Chọn `3`, sau đó nhập ngân sách (`str`) | Có cặp: `<ngân sách>: <cặp>, còn dư <số tiền>`<br>Không đủ mua 2 món: `<ngân sách>: không đủ mua hai món` | • **Bẫy 3 (sát ngân sách / không đủ):** bằng đúng ngân sách là sát nhất (`còn dư 0đ`); ngân sách `< tổng 2 món rẻ nhất`, danh mục rỗng hoặc chỉ có 1 món → `không đủ mua hai món`.<br>• **Tiền sai:** `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000`. |
| **4. Thêm phụ kiện** | Chọn `4`, sau đó nhập giá (`str`), mã `FS` + 3 chữ số (`str`), tên 1–40 ký tự (`str`) | Chèn đúng vị trí để danh mục vẫn xếp theo `(giá, mã)`, in `Đã thêm <mã> ở vị trí <i>` (từ 1) | • **Bẫy 4 (cùng giá & dữ liệu sai):** `FS208` giá `250.000đ` đứng giữa `FS207` và `FS209`. Nếu sai giá / sai mã / trùng mã (`Mã phụ kiện đã có: <mã>`) / sai tên → báo `Lỗi: ...` và **không** thêm. |
| **5. Thoát** | Chọn `5` (`str`) | In `Danh mục có <n> phụ kiện. Tạm biệt!` và kết thúc | Nhập ngoài `1..5`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi quay lại menu. |

## 2. Luồng chương trình

```text
Khởi tạo:
    catalog = make_catalog()
    codes = tập các mã đang có trong catalog

Lặp vô hạn:
    Hiển thị menu chính (show_menu())
    Đọc choice (bỏ khoảng trắng đầu/cuối)

    Nếu choice == "1":
        In từng phụ kiện kèm số thứ tự từ 1
        In "Có <len(catalog)> phụ kiện"
    Ngược lại nếu choice == "2":
        Đọc budget_text
        Thử:
            budget = check_amount(budget_text)
            pair, steps = exact_pair(catalog, budget)
            Nếu pair khác None: in "<money(budget)>: <label(pair)>, <steps> bước"
            Ngược lại: in "<money(budget)>: không có hai món nào vừa đúng, <steps> bước"
        Nếu ValueError(e): in "Lỗi: " + e
    Ngược lại nếu choice == "3":
        Đọc budget_text
        Thử:
            budget = check_amount(budget_text)
            pair = closest_pair(catalog, budget)
            Nếu pair khác None:
                remainder = budget - (pair[0][0] + pair[1][0])
                In "<money(budget)>: <label(pair)>, còn dư <money(remainder)>"
            Ngược lại: in "<money(budget)>: không đủ mua hai món"
        Nếu ValueError(e): in "Lỗi: " + e
    Ngược lại nếu choice == "4":
        Đọc price_text, code_text, name_text
        Thử:
            item, pos = add_item(catalog, codes, price_text, code_text, name_text)
            In "Đã thêm <item[1]> ở vị trí <pos + 1>"
        Nếu ValueError(e): in "Lỗi: " + e
    Ngược lại nếu choice == "5":
        In "Danh mục có <len(catalog)> phụ kiện. Tạm biệt!" và thoát vòng lặp
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Các bước, lưu đồ của `exact_pair`; chạy tay

### Các bước
- **B1:** Khởi tạo hai con trỏ ở hai đầu danh mục: `lo = 0`, `hi = len(catalog) - 1`, và bộ đếm `steps = 0`.
- **B2:** Lặp chừng nào `lo < hi` (dừng ngay khi `lo == hi` để không ghép một món với chính nó):
  - **B2.1:** Tính `total = catalog[lo][0] + catalog[hi][0]`, tăng `steps += 1`.
  - **B2.2:** Nếu `total == budget` → trả về `((catalog[lo], catalog[hi]), steps)`.
  - **B2.3:** Nếu `total < budget` → tăng `lo += 1`.
  - **B2.4:** Ngược lại (`total > budget`) → giảm `hi -= 1`.
- **B3:** Hết vòng lặp mà chưa tìm thấy → trả về `(None, steps)`.

### Lưu đồ `exact_pair(catalog, budget)`

```mermaid
flowchart TD
    A(["Bắt đầu: catalog, budget"]) --> B["lo = 0, hi = len(catalog) - 1, steps = 0"]
    B --> C{"lo < hi?"}
    C -- "Sai" --> D["Trả về (None, steps)"]
    C -- "Đúng" --> E["total = catalog[lo][0] + catalog[hi][0]\nsteps = steps + 1"]
    E --> F{"total == budget?"}
    F -- "Đúng" --> G["Trả về ((catalog[lo], catalog[hi]), steps)"]
    F -- "Sai" --> H{"total < budget?"}
    H -- "Đúng" --> I["lo = lo + 1"]
    H -- "Sai" --> J["hi = hi - 1"]
    I --> C
    J --> C
    D --> K(["Kết thúc"])
    G --> K
```

### Bảng chạy tay trên danh mục mẫu
Giá 8 phụ kiện (chỉ số `0..7`): `[90k, 150k, 250k, 250k, 390k, 490k, 650k, 890k]`.

**Trường hợp 1: Ngân sách `800.000đ`**

| Bước | `lo` | `hi` | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| `1` | `0` (`90k`) | `7` (`890k`) | `980.000đ` | `> 800.000đ` | `hi = 6` |
| `2` | `0` (`90k`) | `6` (`650k`) | `740.000đ` | `< 800.000đ` | `lo = 1` |
| `3` | `1` (`150k`) | `6` (`650k`) | `800.000đ` | `== 800.000đ` | **Dừng**, trả `(FS201, FS202)` sau **3 bước** |

**Trường hợp 2: Ngân sách `180.000đ`**

| Bước | `lo` | `hi` | Tổng | So với ngân sách | Dịch |
|---|---|---|---|---|---|
| `1` | `0` (`90k`) | `7` (`890k`) | `980.000đ` | `> 180.000đ` | `hi = 6` |
| `2` | `0` (`90k`) | `6` (`650k`) | `740.000đ` | `> 180.000đ` | `hi = 5` |
| `3` | `0` (`90k`) | `5` (`490k`) | `580.000đ` | `> 180.000đ` | `hi = 4` |
| `4` | `0` (`90k`) | `4` (`390k`) | `480.000đ` | `> 180.000đ` | `hi = 3` |
| `5` | `0` (`90k`) | `3` (`250k`) | `340.000đ` | `> 180.000đ` | `hi = 2` |
| `6` | `0` (`90k`) | `2` (`250k`) | `340.000đ` | `> 180.000đ` | `hi = 1` |
| `7` | `0` (`90k`) | `1` (`150k`) | `240.000đ` | `> 180.000đ` | `hi = 0` → `lo == hi`, **dừng**, trả `(None, 7)` |

## 4. Vì sao bỏ được một món

- **Điều kiện cần của danh mục:** danh mục phải được **xếp tăng dần theo giá**.
- **Khi `catalog[lo][0] + catalog[hi][0] < budget` (bỏ được món ở `lo`):**
  Trong đoạn đang xét `[lo..hi]`, `catalog[hi]` đã là món **đắt nhất** còn lại. Ngay cả khi ghép `catalog[lo]` với món đắt nhất đó mà tổng vẫn nhỏ hơn `budget`, thì ghép `catalog[lo]` với bất kỳ món nào rẻ hơn (từ `lo + 1` đến `hi - 1`) tổng chắc chắn còn nhỏ hơn nữa, không bao giờ bằng `budget`. Vì vậy ta loại bỏ hoàn toàn món ở `lo` và tăng `lo += 1`.
- **Khi `catalog[lo][0] + catalog[hi][0] > budget` (bỏ được món ở `hi`):**
  Trong đoạn `[lo..hi]`, `catalog[lo]` đã là món **rẻ nhất** còn lại. Ghép `catalog[hi]` với món rẻ nhất đó mà tổng vẫn vượt `budget`, thì ghép `catalog[hi]` với bất kỳ món nào đắt hơn (từ `lo + 1` đến `hi - 1`) tổng chắc chắn càng vượt `budget`. Vì vậy ta loại bỏ hoàn toàn món ở `hi` và giảm `hi -= 1`.

## 5. Thiết kế `closest_pair`; chạy tay `1.000.000đ`

### Thiết kế
- Khởi tạo `lo = 0`, `hi = len(catalog) - 1`, `best_total = -1`, `best_pair = None`.
- Lặp chừng nào `lo < hi`, tính `total = catalog[lo][0] + catalog[hi][0]`:
  - **Khi `total <= budget`:**
    - **Ghi kỷ lục khi `total > best_total`** (dùng dấu `>` để nếu có nhiều cặp cùng tổng lớn nhất thì giữ cặp gặp trước): cập nhật `best_total = total` và `best_pair = (catalog[lo], catalog[hi])`.
    - Nếu `total == budget` thì dừng và trả ngay `best_pair` (không thể có cặp nào sát hơn).
    - **Dịch con trỏ `lo += 1`:** vì `catalog[hi]` là món đắt nhất còn lại, mọi cặp khác ghép với `catalog[lo]` (và các món `< hi`) đều có tổng $\le$ `total`, không thể cải thiện kỷ lục hiện tại; tăng `lo` để thử tổng lớn hơn, sát `budget` hơn.
  - **Khi `total > budget`:** dịch `hi -= 1` để hạ tổng xuống dưới `budget`.

### Bảng chạy tay `closest_pair(catalog, 1.000.000)`

| Bước | `lo` | `hi` | Tổng | So với `1.000.000đ` | Kỷ lục (`best_total`, cặp) | Dịch |
|---|---|---|---|---|---|---|
| `1` | `0` (`90k`) | `7` (`890k`) | `980.000đ` | `<= 1.000.000đ` | **`980.000đ` (`FS204 + FS205`)** | `lo = 1` |
| `2` | `1` (`150k`) | `7` (`890k`) | `1.040.000đ` | `> 1.000.000đ` | `980.000đ` (`FS204 + FS205`) | `hi = 6` |
| `3` | `1` (`150k`) | `6` (`650k`) | `800.000đ` | `<= 1.000.000đ` | `980.000đ` (không hơn) | `lo = 2` |
| `4` | `2` (`250k`) | `6` (`650k`) | `900.000đ` | `<= 1.000.000đ` | `980.000đ` (không hơn) | `lo = 3` |
| `5` | `3` (`250k`) | `6` (`650k`) | `900.000đ` | `<= 1.000.000đ` | `980.000đ` (không hơn) | `lo = 4` |
| `6` | `4` (`390k`) | `6` (`650k`) | `1.040.000đ` | `> 1.000.000đ` | `980.000đ` (`FS204 + FS205`) | `hi = 5` |
| `7` | `4` (`390k`) | `5` (`490k`) | `880.000đ` | `<= 1.000.000đ` | `980.000đ` (không hơn) | `lo = 5` → `lo == hi`, dừng |

Kết quả trả về: **`(FS204, FS205)`**, tổng `980.000đ`, còn dư `20.000đ`.

## 6. Big-O

Gọi $n$ là số phụ kiện trong `catalog`:

| Thao tác | Cách cũ (thử mọi cặp) | Cách mới (hai con trỏ + `bisect`) |
|---|---|---|
| **Ghép vừa đúng (`exact_pair`)** | $O(n^2)$ | **$O(n)$** (mỗi bước dịch `lo` hoặc `hi` 1 ô, tối đa $n - 1$ bước) |
| **Ghép sát nhất (`closest_pair`)** | $O(n^2)$ | **$O(n)$** (tối đa $n - 1$ bước) |
| **Thêm phụ kiện (`add_item`)** | — | Tìm chỗ bằng `bisect_left` tốn $O(\log n)$, kiểm tra trùng mã trong `set` tốn $O(1)$, nhưng `catalog.insert(pos, item)` phải dịch các phần tử phía sau nên tổng tốn **$O(n)$**. |

**So sánh:** Với danh mục toàn chuỗi $n = 300.000$ phụ kiện, cách thử mọi cặp phải kiểm tra tới $\frac{n(n - 1)}{2} \approx 45$ tỷ cặp (mất nhiều phút), còn hai con trỏ chỉ chạy tối đa `299.999` bước (xong trong chưa tới `0.1` giây).

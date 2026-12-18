Họ và tên: Trần Kim Đức
MSV: N26DTCN042
Lớp: CNTT1
# Kết quả kiểm tra phông chữ (N4)

## 1. Số tệp phông thẻ Network tải về ở mỗi trang

*(Cách đo: mở từng trang trên trình duyệt, nhấn `F12` -> tab **Network** -> lọc **Font** -> tích **Disable cache** -> tải lại trang bằng `Ctrl + R`)*

- **Trang `index.html`**
  - **Số tệp phông:** `[điền số bạn đo được]`
  - **Tên các tệp:**
    - `[tên tệp 1.woff2]`
    - `[tên tệp 2.woff2]`
- **Trang `dat-lich.html`**
  - **Số tệp phông:** `[điền số bạn đo được]`
  - **Tên các tệp:**
    - `[tên tệp 1.woff2]`
    - `[tên tệp 2.woff2]`

> **Lưu ý:** Số tệp không bằng số độ đậm vì Google chia mỗi phông thành nhiều tệp theo bảng chữ (`latin`, `latin-ext`, `vietnamese`...) và trình duyệt chỉ tải bảng chữ mà trang dùng; ngoài ra mỗi tệp `Lexend` và `Literata` phủ nhiều độ đậm.

## 2. Rendered Fonts của các phần tử

| Phần tử | Rendered Fonts | Ghi chú |
| --- | --- | --- |
| `h1` của hai trang | `Literata` | Đúng theo thiết kế (đậm 700) |
| Liên kết "Đặt lịch đo" | `Lexend` | Kế thừa từ `body` (đậm 500) |
| Ô "Kiểu áo" | `Lexend` | Kế thừa từ `body` (đậm 500) |
| Nhãn "Họ tên" | `Lexend` | Kế thừa từ `body` (đậm 500) |
| Ô nhập "Họ tên" (`<input>`) | `[điền phông đo được, VD: Arial]` | Khác với nhãn `<label>` |

### Vì sao ô nhập "Họ tên" có phông khác nhãn "Họ tên"?

Nhãn `<label>` tự động kế thừa thuộc tính `font-family: 'Lexend'` từ `body`. Ngược lại, các điều khiển biểu mẫu như `<input>` không tự kế thừa phông của `body` mà được trình duyệt vẽ bằng phông mặc định riêng của hệ thống (user agent stylesheet).
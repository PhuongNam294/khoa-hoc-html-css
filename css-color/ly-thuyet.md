# Hệ màu RGB: rgb(red, green, blue)

Số **16.7 triệu màu** (chính xác là **16,777,216 màu**) đến từ **cách RGB được biểu diễn trong máy tính**.

### 📌 Vì sao lại là 16.7 triệu?

Trong hệ màu RGB chuẩn:

* **R (Red)**: 8 bit → 2⁸ = 256 mức sáng
* **G (Green)**: 8 bit → 256 mức
* **B (Blue)**: 8 bit → 256 mức

Tổng số màu có thể tạo ra là: 256×256×256=16,777,216 màu

### ✔️ Giải thích đơn giản:

* Mỗi kênh màu (R, G, B) trong máy tính được lưu bằng **8 bit**.
* 8 bit có thể lưu từ **0 đến 255** → 256 giá trị.
* Ghép 3 kênh lại cho ra hơn **16 triệu tổ hợp màu**.


---

# Hệ màu RGBA: rgba(red, green, blue,alpha)

Alpha 0 → 1: giá trị càng nhỏ độ trong suốt càng lớn


---

# Hệ màu hex (thập lục phân)

Cú pháp CSS:

```javascript
color: #RRGGBB;
```

* **RR** → mức đỏ (Red)
* **GG** → mức xanh lá (Green)
* **BB** → mức xanh dương (Blue)

Mỗi cặp chữ số là **giá trị 0–255**, nhưng viết **theo hệ 16** (hexadecimal).

Hệ lục phân (hexadecimal) là gì?

Hệ hex = hệ cơ số 16

Dùng các ký tự:

0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F

Nếu 2 ký tự giống nhau, có thể viết tắt 1 ký tự:

\#FF0000 → #F00
\#00FF00 → #0F0
\#0000FF → #00F

```bash
Lưu ý: có thể dụng giá trị currentColor để sử dụng màu hiện tại của text (color)
p {
  color: #FF6347;         /* màu chữ: đỏ cam */
  border: 2px solid currentColor;  /* viền dùng cùng màu chữ */
  padding: 10px;
}
```




| STT | Child Selectors | Ví dụ | Ý Nghĩa |
|----|----|----|----|
| 7 | `:first-child` | `p:first-child` | Chọn các thẻ `<p>` là **thẻ con đầu tiên** |
| 8 | `:last-child` | `p:last-child` | Chọn các thẻ `<p>` là **thẻ con cuối cùng** |
| 9 | `:nth-child(n)` | `p:nth-child(2)` | Chọn các thẻ `<p>` là **thẻ con thứ hai** (tính từ trên xuống) có odd: số lẻ, even: số chẵn, 2n+1 |
| 10 | `:nth-last-child(n)` | `p:nth-last-child(2)` | Chọn các thẻ `<p>` là **thẻ con thứ hai tính từ cuối lên** |
| 11 | `:only-child` | `p:only-child` | Chọn các thẻ `<p>` là **thẻ con duy nhất** |

```bash
selector:pseudo-class {
/* khối lệnh CSS */
property: value;
}
```

```bash
Lưu ý: <div>
        <h1>Xin chào</h1>
        <p>Đoạn 1</p>
        <p>Đoạn 2</p>
        <p>Đoạn 3</p>
        <h2>Tạm biệt</h2>
    </div>
nếu p:first-child sẽ không có thẻ nào vì h1 đang đầu tiên và :last-child cũng tương tự
nếu p:nth-child(3) thì nó sẽ đếm theo thứ tự tính luôn cả h1 vậy Đoạn 2 sẽ có css
nếu p:nth-child(ood) nếu muốn lấy số lẻ thì nó sẽ tính p thôi vậy Đoạn 2 sẽ có css
```



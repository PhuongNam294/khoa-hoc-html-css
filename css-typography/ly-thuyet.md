- [ ] font-weight: độ dày của chữ (thường từ 100-900)
- [ ] line-height: là chiều cao của *một dòng chữ*(line box), \n không phải chiều cao của chữ. (`line-height` là khoảng cách từ *baseline của dòng này* đến *baseline của dòng kế tiếp*)

  ## ✅ Chuẩn FONT-SIZE + LINE-HEIGHT

  ### 🔹 **TIÊU ĐỀ (Heading)**

| Loại | Font-size | Line-height |
|----|----|----|
| H1 | 48–56px | 1.1 – 1.2 |
| H2 | 32–40px | 1.2 – 1.3 |
| H3 | 24–28px | 1.3 |
| H4–H6 | 18–22px | 1.3 – 1.4 |

  👉 Mục tiêu: **gọn – chắc – nổi bật**

  
---

  ### 🔹 **MÔ TẢ / ĐOẠN VĂN (Body text)**

| Nội dung | Font-size | Line-height |
|----|----|----|
| Body chính | 16px | 1.6 – 1.7 |
| Description | 18px | \~1.65 |
| Text nhỏ | 14px | 1.5 – 1.6 |

```bash
line-height: 1.5;
font-size: 20px;
line-height (px) = font-size × line-height = 20px × 1.5 = 30px
```

Lưu ý: ngoài ra line-height còn có thể căn chữ vào giữa

```bash
        h1 {
            height: 120px;
            font-family: "Inter", sans-serif;
            line-height: 120px;
            background-color: pink;
        }
```

- [ ] letter-spacing: để tăng giảm khoảng cách các ký tự
- [ ] word-spacing: tăng giảm khoảng cách giữa các từ
- [ ] text-align: căn văn bản

* center: căn giữa
* left: căn trái
* right: căn phải
* justify: căn đều 2 bên

- [ ] text-decoration: thêm gạch dưới, gạch ngang, gạch trên, gạch chỉ mục, hoặc bỏ gạch dưới mặc định của thẻ

* `text-decoration: none` (bỏ gạch chân)
* `text-decoration: underline` (thêm gạch chân)
* `text-decoration: line-through` (thêm gạch ngang)
* `text-decoration: overline` (gạch trên đầu)
* `text-decoration: underline dotted blue;` (định dạng dấu, kích thước, màu sắc)

- [ ] text-indent: thụt lề
- [ ] text-transform: là **thuộc tính CSS dùng để biến đổi kiểu chữ (chữ hoa/chữ thường)**

* `none` — giữ nguyên văn bản.
* `uppercase` — chuyển toàn bộ chữ thành **CHỮ HOA**.
* `lowercase` — chuyển toàn bộ thành **chữ thường**.
* `capitalize` — viết hoa **chữ cái đầu mỗi từ**.
* `full-width` — chuyển ký tự sang dạng **full-width** (thường dùng cho tiếng Nhật/Trung).

- [ ] white-space: quy định về khoảng trắng khi code

* code có quá nhiều khoảng trắng → 1 khoảng trắng
* nhiều dấu xuống dòng → 1 khoảng trắng
* nội dung quá dài, chạm tới lề → xuống dòng
* `white-space: normal` (trạng thái mặc định)
* `white-space: nowrap` (không xuống dòng kể cả chạm tới lề)
* `white-space: pre` (giữ nguyên định dạng code giống thẻ <pre>)

- [ ] word-break: `break-all` — cho phép **bẻ từ ở bất kỳ ký tự nào** (dùng khi text quá dài).
- [ ] text-shadow: bóng đổ text `text-shadow: 2px 2px 4px rgba(0,0,0,0.3); (giá trị đầu là trục ngang, thứ 2 là trục đứng, thứ 3 là độ nhòe)`
- [ ] overflow: dùng để kiểm soát *khi nội dung bên trong một phần tử vượt quá kích thước của nó* (ví dụ: text quá dài, hình quá lớn).

* visible: thuộc tính mặc định: hiển thị nội dung kể cả vượt box chứa
* hidden: ẩn nội dung khi nội dung vượt quá box chứa
* scroll: tạo thanh cuộn ngang và dọc
* auto: nếu nội dung ngắn → không có scroll bar & nếu nội dung vượt box chứa → tự động sinh scroll bar


- [ ] text-overflow: hiển thị văn bản khi nội dung quá dài

`text-overflow: clip` →(mặc định) nội dung vẫn bị cắt không thấy gì

`text-overflow: ellipsis` → hiển thị dấu … khi nội dung quá dài

Lưu ý: nếu cuộn box nhỏ thị khi chạm đáy thì body sẽ cuộn theo → Vì vậy chúng ta dùng thêm overscroll-behavior → với 3 thuộc tính auto(sẽ cuộn tới đáy box rồi tới body), contain(khi cuộn tới đáy box và không cuộn được body nếu để con trỏ vào box đó), none giống như contain

Ngoài ra có thể tham khảo web làm thanh scroll bar đẹp hơn (<https://www.w3schools.com/howto/howto_css_custom_scrollbar.asp>)
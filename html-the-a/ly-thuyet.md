- <a> gắn kèm liên kết, email, sđt
- nếu trong href=”” → thì tải lại trang
- nếu trong href=”#” → quay lại trên đầu trang
- target trong thẻ <a> chỉ định cách mở liên kết được nhúng trong thẻ đó

* [ ] target=”\_blank”: mở trong tab mới
* [ ] target=”\_self”: mở trong trang hiện tại nó giống mặc định

- liên kết sdt dùng href=”tel:0338151434”
- liên kết mail đùng href=”mailto:hoangsourthen@gamil.com”

```bash
<a href="mailto:sep@example.com
?cc=dongnghiep@example.com
&bcc=doitac@congty.com
&subject=Bao+cao+tuần+nay
&body=Xin+chao+sep,+day+la+bao+cao+tuần+nay.+Xin+cam+on!">
  Gửi email
</a>
```

? dấu phân cách giữa mailto và phần tham số, các thành phần phía sau phân cách bằng & nếu trong cc có nhiều mail thì dùng dấu phẩy

- thuộc tính download

```bash
<a href="file.pdf" download =”tenFileTaiVe">Download</a>
```

| Thuộc tính              | Cách hoạt động                               | Mô tả dễ hiểu                                   |
| ----------------------- | -------------------------------------------- | ----------------------------------------------- |
| (mặc định) hoặc `_self` | Mở **ngay trên tab hiện tại**                | Dùng phổ biến nhất                              |
| `_blank`                | Mở **tab hoặc cửa sổ mới**                   | Rất hay dùng khi bạn muốn giữ nguyên trang gốc  |
| `_parent`               | Mở **trong frame cha**                       | Dùng khi trang nằm trong khung (iframe)         |
| `_top`                  | Mở **ở cửa sổ chính, thoát khỏi mọi iframe** | Dùng khi muốn “phá khung” để link mở toàn trang |

| Thuộc tính | Mở ở đâu                              | Dùng khi nào                          | Ví dụ thực tế                               |
| ---------- | ------------------------------------- | ------------------------------------- | ------------------------------------------- |
| `_self`    | Trong tab hiện tại                    | Hầu hết link nội bộ, điều hướng chính | “Xem Menu”, “Trang chủ”, “Chi tiết món”     |
| `_parent`  | Trong khung cha (thoát 1 lớp iframe)  | Web nhúng module, LMS, dashboard      | “Xem kết quả”, “Quay lại trang cha”         |
| `_top`     | Cửa sổ cao nhất (thoát tất cả iframe) | Nhúng bên thứ ba, mở toàn trang       | “Xem website đầy đủ”, “Quay lại site chính” |

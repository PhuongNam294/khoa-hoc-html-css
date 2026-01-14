| STT | Pseudo-classes | Ví dụ          | Ý nghĩa                                                                              |
| --- | -------------- | -------------- | ------------------------------------------------------------------------------------ |
| 1   | `:hover`       | `p:hover`      | Chọn các thẻ `<p>` khi **di chuột qua**                                              |
| 2   | `:active`      | `a:active`     | Chọn các thẻ `<a>` khi **nhấn giữ chuột**                                            |
| 3   | `:link`        | `a:link`       | Chọn các thẻ `<a>` có liên kết **chưa click vào**                                    |
| 4   | `:visited`     | `a:visited`    | Chọn các thẻ `<a>` có liên kết **đã click truy cập**                                 |
| 5   | `:empty`       | `div:empty`    | Chọn các thẻ `<div>` **không có nội dung**                                           |
| 6   | `:target`      | `#home:target` | Chọn thẻ có `id="home"` khi URL có **hash tương ứng** VD: `https://domain.com/#home` |

```bash
selector:pseudo-class {
    /* khối lệnh CSS */
    property: value;
}
```

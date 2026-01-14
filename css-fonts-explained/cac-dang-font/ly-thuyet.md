# Sử dụng font chữ có sẵn của hệ thống

Sử dụng font có sẵn trên hệ điều hành giúp trang tối ưu hóa truy cập và tốc độ tải ( vì trình duyệt không phải tải xuống bất kỳ tệp phông chữ nào)

```bash
/* System Fonts with system-ui */
body {
  font-family: system-ui, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
}
```

Có rất nhiều font chữ đẹp, tuy nhiên không phải font chữ nào cũng có sẵn trên máy khách → Cài đặt nhất quán để phòng trường hợp không có font chữ này ở máy khách (cài thông qua web: <https://www.cssfontstack.com/>)

# Google Font

Nhúng font trên web để máy nào cũng hiển thị giống nhau để phòng máy khách không cài font này (<https://fonts.google.com/>)

Lưu ý:

```
preconnect là mở ra kết nối trước để tải tài nguyên từ các kết nối đó
```



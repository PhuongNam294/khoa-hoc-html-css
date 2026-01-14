- [ ] background-image:  url(anh1) , url(anh2) → ảnh nào trước sẽ nằm trên thường ảnh đầu là có đuôi .png (trong suốt or xóa phông)
- [ ] background-image: no-repeat → không lặp lại
- [ ] background-image: repeat-x → lặp lại trục x
- [ ] background-image: repeat-y → lặp lại trục y
- [ ] background-image: repeat → lặp lại (mặc định)
- [ ] background-size: điều chỉnh kích thước ảnh nền nằm trong một box riêng

* contain: ảnh vừa khung hình, giữ nguyên tỉ lệ ảnh, không mất ảnh, nếu kích thước ảnh ngắn so với chiều cao/rộng của box mà ta set thì ảnh sẽ lặp lại
* cover: ảnh vừa khớp khung hình, giữ nguyên tỉ lệ ảnh, có thể mất một phần ảnh, không bị lặp ảnh

background-position: di chuyển ảnh (top, top left/right, left, right, bottom, bottom left/right)

background-position: 0% 0% (giá trị đầu là trục x, giá trị 2 trục y nếu x là âm ảnh dịch chuyển từ trái sang phải, y nếu âm dịch từ trên xuống)

background-postion: 10px 10px (giá trị dương thì x từ trái sang phải còn y thì từ trên xuống)


## Lưu ý cho gradient chỗ dừng màu (có thể lấy màu gradient qua web <https://cssgradient.io/gradient-backgrounds/>)

### 🔴 **Đỏ 0% → 10%**

* Đỏ bắt đầu từ **0% (tính từ dưới đáy)**.
* Khi bạn viết **red 10%**, nghĩa là:

  > “Đỏ lan lên đến đúng vị trí 10% thì dừng.”

=> Vùng 0% → 10% = màu đỏ.


---

### 🔵 **Xanh tại 20%**

* Khi bạn viết **blue 20%**, CSS hiểu rằng:

  > “Tại vị trí 20% tính từ đáy, màu xanh xuất hiện hoàn toàn.”
* Còn từ **10% → 20%**, đó là đoạn CSS **tự pha trộn** giữa đỏ và xanh.

=> Tại đúng vị trí **20%**, toàn bộ màu đã chuyển thành **xanh 100%**.
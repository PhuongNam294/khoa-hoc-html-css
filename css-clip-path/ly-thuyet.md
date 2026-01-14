clip-path: tạo một vùng cắt, nội dung vùng cắt sẽ được hiển thị, nội dung ngoài vùng cắt sẽ bị ẩn đi

circle(): cắt hình tròn (bán kính tính từ tâm)

inset(): cắt hình chữ nhật (cắt theo từng cạnh đối số giống padding và có thể thêm keyword phía sau để bo góc là round)

polygon(): cắt hình đa giác (tính góc theo chiều kim đồng hồ, cặp tọa độ góc theo x, y)

Lưu ý: nếu cắt hình tròn mà đặt width: 200px, height; 200px mà set circle(50%) → thì lấy bán kính 100px còn nếu đặt width: 400px, height; 200px →  thì lấy bán kính là max của width hoặc height là 200px
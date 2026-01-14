* margin-collapse:: là khi hai thuộc tính liền kề nhau theo chiều dọc cùng thiết lập margin (cái nào margin lớn hơn thì nó lấy cái đó) → Cách khắc phục là chọn nhất quán trên xuống dưới hoặc từ dưới lên trên → Cách khắc phục thứ 2 là thêm vào thẻ cha bọc 2 thẻ đó css cho thẻ cha thêm display: flex và flex-derection: column
* Nếu theo chiều ngang sẽ không bị margin bao nhiêu thì nó cộng dồn lại
* Khi set margin cho cha và con thì con sẽ không cách cha và cả 2 đều cách phần tử khác và thằng nào lớn nó lấy thằng đó để cách, nhưng nếu thêm display: flex và flex-derection: column thì sẽ khắc phục được con cách cha và cha cách phần tử khác



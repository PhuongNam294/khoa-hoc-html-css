## position: cho phép điều chỉnh vị trí các phần tử trên trang web

`position: static` → đây là mặc định của position không làm thay đổi vị trí các phần tử

`postion: relative` → định vị so với vị trí ban đầu của nó một khoảng x (left, right, top, bottom) và tuy nhiên không có không gian mới nào chứa các phần tử này vì vậy các phần tử khác vẫn có thể bị che khuất.

`position: absolute` → phần tử sẽ đưa ra khỏi luồng ban đầu, nếu không có tổ tiên position: relative thì phần tử định vị theo sát gốc trên trái của webpage, phần tử được định vị theo tổ tiên gần nhất đặt position: relative

`position: fixed` → fix cứng phần tử theo viewport

`z-index` → dùng để xác định phần tử nào nằm cao hơn phần tử nào chỉ áp dụng được với kiểu vị trí absolute  (ở trạng thái mặc định, chưa set z-index phần tử nào phía sau sẽ nằm trên )

`position: sticky` → dùng tạo hiệu ứng bám dính, khi trong nội dung trong thẻ cha gần nhất có thanh cuộn
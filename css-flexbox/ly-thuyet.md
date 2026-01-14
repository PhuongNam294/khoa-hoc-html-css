Flexbox: sẽ đưa phần tử ra khỏi luồng thông thường bất kể là inline hay block (inline-block sẽ chứa vừa nội dung), tuân theo các quy tắc riêng → với trạng thái display: flex sẽ sinh ra hai trục main axis và cross axis

## Nhóm thuộc tính code vào class cha(flex container):

- [ ] justify-content vs align-items, flex-wrap, dùng để canh nhiều phần tử theo một hàng

* `justify-content: flex-start` → (mặc định) các phần tử đưa về bên trái
* `justify-content: flex-end` → các phần tử đưa về bên phải
* `justify-content: center` → đưa các phần tử vào giữa
* `justify-content: space-between` → hai phần tử đầu và cuối sát lề và các phần tử giữa cách đều
* `justify-content: space-around` → khoảng trắng các phần tử ở giữa là bằng nhau còn phần tử đầu và cuối vẫn cách nhưng ít
* `justify-content: space-evenly` → cách đều nhau và cách cả 2 bên lề

  \

* `align-items: flex-start` → đưa các phần tử đến vị trí trên theo trục dọc
* `align-items: flex-end`→ đưa các phần tử đến vị trí dưới theo trục dọc
* `align-items: center`→ đưa các phần tử vị trí về giữa theo trục dọc
* `align-items: stretch` → (mặc định) các phần tử tràn đều theo trục dọc
* `align-items: baseline` → chữ của các phần tử nằm cùng một đường

  - Lưu ý: các giá trị align-item này chỉ áp dụng nếu có một hàng duy nhất

    \

* `flex-wrap: nowrap` → mặc định các phần tử không xuống hàng khi co vẫn nằm trên một hàng
* `flex-wrap: wrap` → các phần tử sẽ xuống hàng khi không đủ chỗ
* `flex-wrap: wrap-reverse` → giống như wrap nhưng đảo chiều dòng (thay vì từ trên xuống còn khi sử dụng thuộc tính này sẽ đảo người từ dưới lên)
* `flex-direction: row` → (mặc định) Trục chính: **ngang và** Trục phụ: **dọc muốn căn ngang dùng justify-content hoặc căn dọc là align-items**
* `flex-direction: row-reverse`→ theo một hàng ngang nhưng bắt đầu từ phải sang trái (đảo ngược)
  - Lưu ý: nếu đảo ngược thì các thuộc tính căn hàng ngang khác vẫn đảo ngược theo
* `flex-direction: column` → Trục chính: **dọc và** Trục phụ: **ngang muốn căn ngang dùng align-items hoặc căn dọc dùng justify-content**
* `flex-direction: column-reverse`→ đổi chiều main axis theo hướng ngược lại
* `flex-flow:` cú pháp viết tắt flex-wrap vs flex-direction

Lưu ý: nếu đảo ngược thì các thuộc tính căn hàng ngang hoặc hàng dọc khác vẫn đảo ngược theo (thường thì flex-direction: row sẽ đi chung với các thuộc tính justiy-content và flex-direction: column sẽ đi chung với align-items)

- [ ] align-content **Dùng để canh các HÀNG**

* `align-content: stretch` → Các hàng **bị kéo giãn** để **lấp đầy container**
* `align-content: flex-start` → Các hàng **dồn lên trên theo trục phụ**
* `align-content: flex-end` → Các hàng **dồn xuống dưới theo trục phụ**
* `align-content: center` → Các hàng **gom vào giữa theo trục phụ**
* `align-content: space-between` → Các hàng **cách đều nhau**, **không chừa mép theo trục phụ**
* `align-content: space-around` → Các hàng **cách đều nhau**, **có chừa mép theo trục phụ**
  - Lưu ý: các giá trị align-content này chỉ áp dụng 2 hàng trở lên kết hợp với flex-wrap

## Nhóm thuộc tính code vào class con(flex item):

- `align-self: stretch` → Item bị kéo giãn theo trục phụ (nếu không đặt kích thước)
- `align-self: flex-start` → Item dính về đầu trục phụ
- `align-self: flex-end` → Item dính về cuối trục phụ
- `align-self: center` → Item nằm giữa trục phụ
- `align-self: baseline` → Item căn theo đường chữ (baseline)
- `flex-grow:  0 (mặc định) | 1 | 2 | 3 …` **Làm các item giãn ra** để lấp đầy container (Box có số **lớn hơn → giãn nhiều hơn)**

`Phần item nhận = (grow của item / tổng grow) × không gian dư`

- `flex-shrink: 0 | 1 (mặc định) | 2 | 3 … `**Làm các item co lại** khi container không đủ chỗ (Box có `shrink` lớn **co nhiều hơn)**

`flex-basis:` kích thước của một phần tử luôn luôn ăn theo hướng trục main (nếu đổi direction thành colum thì kích thước của một phần tử sẽ tính theo chiều dọc vì trục main đổi)

- `flex` là cú pháp viết tắt của flex-grow và flex-shrink, flex-basis

Độ ưu tiên: content → width → flex-basis → min/max - width (càng về cuối độ ưu tiên càng cao)

Trường hợp mặc định kích thước tối đa của item sẽ bằng chiều dài content và khi co nhỏ lại chiều rộng tối thiểu sẽ bằng kích thước của một từ dài nhất

`max-width:` qui định chiều rộng tối đa mỗi item kể cả trình duyệt còn chỗ trống thì cũng không giãn ra

`min-width:` qui định tối thiểu của một item và không bị co lại

`max-width  > flex-basis = flex-basis`

`max-width < flex-basis = max-width`

Có thể viết tắt `flex-grow, flex-shrink, flexbasis` chung là dùng `flex: 0, 1, 100px` và có thể để flex: 1 → các phần tử có chiều rộng bằng nhau flex-grow: 1 và tự động co lại đến min-width flex-shrink: 1

`order:` mặc định là 0 → đổi thứ tự các item

Cách đưa một phần tử vào giữa trục chính và phụ ngắn gọn nhất ta dùng thuộc tính display: flex cho container và item con dùng margin: auto;

Đặt CSS theo bình thường sẽ có rất nhiều hạn chế trrong một dự án lớn thì số lượng các khối lớn, số lượng phần tử lớn:

* trùng tên class
* nếu css theo cấu trúc xếp tầng nếu di chuyển code CSS đi vị trí khác→ dẫn đến xung đột, ghi đè CSS do thứ tự ưu tiên
* khó bảo trì khi css không được cấu trúc và đặt tên logic → mất nhiều thời gian khi thay đổi giao diện

## BEM (Block Element Modifier)

- [ ] ==Block== là các khối độc lập

* Ví dụ: header, footer, navigation, menu,…

- [ ] ==Element== là phần tử con của BLOCK, được gắn với ngữ nghĩa với block của nó.

* Ví dụ: title, description, image,..

- [ ] ==Modifier== dùng bổ nghĩa cho BLOCK hoặc ELEMENT

* Ví dụ: checked, disabled, small, red, signIn, signUp,…

  \

## Cú pháp BEM:


1. block
   `.header, .footer, .card, .card-list…`
2. element
   `block__element: footer__logo, footer__desc, card__image`
3. modifier

`block__element--modifier: card__image--large, card__image--small`

`block--modifier: modal--custom, modal--fullscreen`


Lưu ý: nếu áp dụng này thì chỉ cần lấy `card__image--small `

ra css luôn không css xếp tầng như trước nữa
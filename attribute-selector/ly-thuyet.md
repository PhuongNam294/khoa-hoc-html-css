==\[attribute\] → \[href\]== : Chọn tất cả các thẻ có thuộc tính (property): href (miễn thẻ nào có thuộc tính này đều ảnh hưởng css)

==\[attribute = “value“\]== → \[target=”\_balck”\]: Chọn tất cả các thuộc tính có chính xác giá trị target=”\_blank”

==\[attribute\~=”value”\]== → \[title\~=”pic”\]: Chọn tất cả thuộc tính title chứa từ pic phải đứng riêng lẻ (vd: nếu pica thì sẽ không nhận)

==\[attribute\*=”value”\]== → \[title\*=”pic”\]: Chọn tất cả thuộc tính title miễn có chứa từ pic là được (vd: pic2131, pica, ádfasdsapic)

==\[attribute|=”value”\]== → \[title|=”pic”\]: Chọn tất cả thuộc tính title có từ duy nhất đứng đầu là pic: pic, pic-123 (vd: nếu muốn nhận được css phải dùng dấu “-“ `(pic-abc-123)` chứ không phải `(pic abc 123)`)

==\[attribute^=”value”\]== → \[title^=”pic”\]: ngược lại so với |= chọn tất cả thuộc tính title có từ đứng đầu là pic (không quan tâm space phía sau như |=)

==\[attribute$=”value”\]== → \[title$=”1”\]: Chọn tất cả các thẻ có thuộc tính: title kết thúc bằng ký tự 1

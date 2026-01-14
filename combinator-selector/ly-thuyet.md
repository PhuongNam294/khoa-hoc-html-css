==\*{}== định dạng màu sắc, bố cục, font ,.. cho tất cả các thẻ trên file html

==element.class==: → vd: ==p.intro== thì chọn tất cả thẻ p có class intro

==element, element==: → vd: ==div, p== chọn tất cả thẻ div, p

==.class1.class2== → ==.name1.name2== chọn tất cả các thẻ đồng thời class name là name1 và name2

==element element== → ==div p== chọn tất cả thẻ p nằm trong div nếu là con thì có css

==element > element== → ==div > p== chọn tất cả các thẻ p là con trực của div vd nếu có div và bên trong có p và thêm một thẻ block bọc p thì p đầu sẽ có css

==element + element== → ==h1 + h2== chọn thẻ h2 đầu tiên được đặt ngay sau phần tử h1 (nếu code h1 xong đến h2 và h3 mà css là h1 + h3{color: red} thì chắc chắn không ăn css vì bị cản bởi h2)

==element1== \~ ==element2== → ==div \~ p== chọn tất cả các thẻ p sau div

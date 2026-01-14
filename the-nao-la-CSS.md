# CSS (Cascading Style Sheet)

* ngôn ngữ để tìm và định dạng lại các thẻ được tạo ra bởi html như: bố cục , màu sắc, thay đổi màu chữ, font chữ,..
* 3 nơi để đặt CSS:

- [ ] Inline(CSS nội tuyến)

<p style="color: blueviolet;">Xin chào!</p>
│  │       │          │
│  │       │          └──► CSS value (giá trị của thuộc tính CSS) → "blueviolet"
│  │       └──────────────► CSS **property** (thuộc tính CSS) → "color"
│  └────────────────────────► HTML attribute name → "style"
└────────────────────────────► HTML tag name → "p"

- [ ] Internal(CSS nội bộ)

<head>
│
├── <style>                     ← Thẻ style (nơi chứa mã CSS)
│
│   h1 {                        ← Selector (vùng chọn)
│     color: blueviolet;        ← property : value;
│     font-style: italic;       ← property : value;
│   }
│
└── </style>

|

|

</head >

- [ ] External(CSS bên ngoài)

Lưu ý: về độ ưu tiên external hay internal viết sau thì sẽ mạnh hơn, còn inline là mạnh nhất cấp đầu

# 

## 
em: kích thước của font chữ hiện tại

TH1: thẻ cha và con không có font-size thì lấy giá trị mặc định font-size của root(html)

```bash
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        .child {
            width: 10rem;
            height: 10rem;
            background-color: blueviolet;
        }
    </style>
</head>

<body>
    <div class="parent">
        <div class="child">em</div>
    </div>
</body>

</html>

// nếu thêm css font-size : 10px vào child thì nó sẽ lấy kích thước chuẩn là 10px thì khi đó sẽ thấy giao diện 100 x 100 px
```

TH2: thẻ cha có font-size tuyệt đối

TH3: thẻ cha và thẻ con đều đặt font-size thì sẽ lấy font-size của chính con (nếu con đặt em và cha đặt em thì lấy cha kế thừa font size gốc rồi con kế thừa nhân lại và còn nếu px cho con và cha thì con sẽ lấy kích thước chuẩn )

TH4: thẻ cha có font-size tương đối : thẻ cha sẽ lấy font-size từ thẻ gốc html và con kế thừa lại từ thẻ cha

```bash
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EM Demo</title>
    <style>
        .parent {
            font-size: 10px;
        }

        .child {
            /*
                font-size: 2em  →  2 × 10px = 20px
                width: 2em      →  2 × 20px = 40px
                height: 2em     →  2 × 20px = 40px
            */
            font-size: 2em;
            width: 2em;
            height: 2em;
            background-color: violet;
        }
    </style>
</head>
<body>

    <div class="parent">
        Parent (font-size: 10px)
        <div class="child">Child</div>
    </div>

</body>
</html>

Lưu ý: do có tính kế thừa nên các thẻ con sẽ kế thừa cha
```



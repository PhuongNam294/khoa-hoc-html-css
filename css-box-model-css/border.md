Border: viền của phần tử có viền nét, đứt,…

- dashed: đứt
- dotted: chấm dot
- double: 2 viền song song

```bash
/* ==========================
   BORDER – VIỀN CƠ BẢN
   ========================== */

/* 4 cạnh */
border: 5px solid #000;

/* Viền trên */
border-top: 5px solid red;

/* Viền phải */
border-right: 5px dashed blue;

/* Viền dưới */
border-bottom: 5px double green;

/* Viền trái */
border-left: 5px dotted orange;

/* Kiểu viền (4 hướng: trên phải dưới trái) */
border-style: dashed double solid dotted;

/* Màu viền (4 hướng) */
border-color: aqua orange purple pink;

/* Độ dày viền (4 hướng) */
border-width: 2px 4px 6px 8px;

/* ==========================
   BORDER-RADIUS – BO GÓC
   ========================== */

/* 4 góc bằng nhau */
border-radius: 10px;

/* Trên trái + Dưới phải / Trên phải + Dưới trái */
border-radius: 10px 20px;

/* Trên trái – Trên phải + Dưới trái – Dưới phải */
border-radius: 10px 20px 30px;

/* Trên trái – Trên phải – Dưới phải – Dưới trái */
border-radius: 10px 20px 30px 40px;

/* Từng góc riêng */
border-top-left-radius: 20px;
border-top-right-radius: 0;
border-bottom-right-radius: 20px;
border-bottom-left-radius: 0;

/* Bo góc elip (ngang / dọc) */
border-radius: 50px / 25px;

/* Bo elip từng góc (X / Y) */
border-radius: 10px 30px 50px 70px / 20px 40px 60px 80px;
```

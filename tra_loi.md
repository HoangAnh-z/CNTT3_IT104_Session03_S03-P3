

### Câu 1 + Câu 2

| Bản | Dự đoán số vùng | Vùng đo được | Trình kiểm: lỗi, cảnh báo | Hình ở 390 px so với bản B |
|---|---|---|---|---|
| A | 0, vì toàn div | Không có | 0 lỗi, 0 cảnh báo | Giống bản B |
| B | 5: banner, navigation, main, complementary, contentinfo | 5 vùng: banner, navigation, main, complementary, contentinfo | 0 lỗi, 0 cảnh báo | Gốc để so |
| C | 3, banner, navigation, main | 3 vùng: banner, navigation, main | 0 lỗi, 0 cảnh báo | Giống bản B |


### 3. Giải thích vì sao bản C ít vùng hơn bản B dù dùng cùng các thẻ, và vì sao trình kiểm không giúp chọn.

- Bản C dùng cùng các thẻ với bản B nhưng đặt ở vị trí khác. 
- Ở bản C: 
  - `aside` nằm trong `article` nên Chrome không còn coi nó là vùng **complementary**.
  - `footer` nằm trong `main` nên chỉ là phần cuối của nội dung chính, không phải contentinfo của cả trang
  
- -Vì vậy bản C mất 2 vùng, chỉ còn 3 so với 5 của bản B.

- Trình kiểm không giúp chọn được vì nó chỉ kiểm tra mã có viết đúng quy tắc HTML hay không. Cả ba bản đều viết hợp lệ nên đều không có lỗi hay cảnh báo.

### 4. Chọn bản giữ lại; sửa bản C thành ban-c-da-sua.html đủ vùng, chỉ di chuyển thẻ, không đổi chữ.

Giữ bản B vì B có đủ 5 vùng.

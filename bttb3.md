# **BÀI TẬP: DỰNG LƯỚI VÀ PHÂN CẤP CHO MÀN HÌNH CHỌN LOẠI XE**

## **Bước 1 – Report: Tính số đo**

**1. Vùng nội dung**

Phép tính: `375 - 16 × 2 = 343px`

Giải thích: Khung màn hình rộng 375px, chừa lề trái và phải mỗi bên 16px để nội dung không sát mép màn hình. Vì vậy, vùng nội dung còn lại là 343px.

**2. Chiều rộng một cột**

Phép tính: `(343 - 16 × 3) / 4 = 73,75px`

Giải thích: Lưới có 4 cột nên có 3 rãnh giữa các cột. Mỗi rãnh rộng 16px. Sau khi trừ tổng chiều rộng các rãnh, phần còn lại được chia đều cho 4 cột.

**3. Chiều rộng ô tên xe (2 cột)**

Phép tính: `73,75 × 2 + 16 = 163,5px`

Giải thích: Tên xe chiếm 2 cột nên phải cộng chiều rộng của 2 cột và rãnh 16px ở giữa. Cách chia này giúp tên xe có đủ không gian hiển thị.

**4. Chiều rộng nút Đặt xe (4 cột)**

Phép tính: `73,75 × 4 + 16 × 3 = 343px`

Giải thích: Nút Đặt xe chiếm toàn bộ 4 cột và 3 rãnh giữa các cột. Nhờ vậy, nút có chiều rộng bằng toàn bộ vùng nội dung, tạo điểm nhấn rõ ràng ở cuối màn hình.

**5. Tổng chiều cao 3 hàng**

Phép tính: `56 × 3 + 8 × 2 = 184px`

Giải thích: Mỗi hàng cao 56px, có 2 khoảng cách giữa 3 hàng, mỗi khoảng cách 8px. Tổng chiều cao là 184px, đủ hiển thị danh sách mà không cần cuộn.

## **Bước 2 – Design: Dựng màn hình**

**1. Thiết lập khung màn hình và lưới**

- Khung màn hình: 375 × 812px.
- Lề trái và phải: 16px.
- Số cột: 4 cột.
- Rãnh giữa các cột: 16px.
- Chiều rộng mỗi cột: 73,75px.
- Vùng nội dung: 343px.

Giải thích: Dựng lưới trước giúp xác định vị trí và kích thước của từng thành phần. Các cột được chia đều để tên xe, thời gian chờ và giá cước luôn nằm đúng vị trí, tránh tình trạng các hàng bị lệch nhau.

**2. Dựng danh sách 3 loại xe**

| Loại xe   | Thời gian chờ | Giá cước |
| --------- | ------------- | -------- |
| Bike      | 3 phút        | 18.000đ  |
| Car 4 chỗ | 5 phút        | 25.200đ  |
| Car 7 chỗ | 7 phút        | 31.200đ  |

Thông số thiết kế:

- Mỗi hàng cao 56px.
- Khoảng cách giữa các hàng: 8px.
- Tên xe chiếm 2 cột, rộng 163,5px.
- Thời gian chờ chiếm 1 cột, rộng 73,75px.
- Giá cước chiếm 1 cột, rộng 73,75px.
- Tên xe: 16px SemiBold.
- Thời gian chờ: 12px Regular.
- Giá cước: 16px Bold.
- Tất cả nội dung hiển thị trên một dòng.
- Tên xe dài hơn sẽ được cắt bằng dấu ba chấm (...).

Giải thích: Chia danh sách thành 3 cột thông tin giúp người dùng dễ so sánh tên xe, thời gian chờ và giá cước. Giá được đặt cố định ở cột cuối để mắt có thể so sánh giá theo chiều dọc nhanh hơn.

**3. Thiết lập trạng thái Selected**

- Loại xe được chọn mặc định: Car 4 chỗ.
- Viền thẻ: đậm 2px.
- Có dấu ✓ và chữ "Đã chọn".
- Không chỉ sử dụng màu sắc để thể hiện trạng thái.

Giải thích: Viền đậm kết hợp dấu xác nhận giúp người dùng nhận ra ngay loại xe đang được chọn. Cách thể hiện này không phụ thuộc hoàn toàn vào màu sắc, tránh gây nhầm lẫn khi người dùng khó phân biệt màu.

**4. Thiết kế nút Đặt xe**

- Vị trí: dưới đáy màn hình.
- Chiều rộng: 343px.
- Chiều cao: 48px.
- Màu nền: #10B981.
- Màu chữ: #0F172A.
- Nội dung: Đặt xe.

Giải thích: Đặt nút ở cuối màn hình giúp người dùng thực hiện hành động sau khi đã so sánh các loại xe. Nút có màu điểm nhấn riêng để nổi bật hơn danh sách và dễ nhận biết là hành động chính.

## **Bước 3 – Report: Kiểm tra phân cấp thị giác**

**1. Kích thước:** Tên xe sử dụng 16px SemiBold, giá sử dụng 16px Bold, thời gian chờ sử dụng 12px Regular và nút Đặt xe cao 48px để phân biệt mức độ quan trọng của thông tin.

Giải thích: Kích thước và độ đậm khác nhau giúp người dùng nhận biết thông tin chính và phụ mà không cần đọc toàn bộ nội dung.

**2. Độ tương phản:** Nút Đặt xe sử dụng nền #10B981 và chữ #0F172A; hàng Car 4 chỗ được chọn có viền đậm và dấu xác nhận.

Giải thích: Sự khác biệt về màu sắc và đường viền giúp nút chính và hàng đang chọn nổi bật so với các thành phần còn lại.

**3. Khoảng trắng:** Các hàng cách nhau 8px, lề màn hình 16px và rãnh giữa các cột 16px.

Giải thích: Khoảng trắng giúp phân tách các nhóm thông tin, hạn chế cảm giác chật chội và giúp người dùng dễ theo dõi từng hàng.

**4. Vị trí:** Danh sách loại xe nằm ở phần trên màn hình, giá cước nằm cố định ở cột thứ tư và nút Đặt xe được đặt dưới đáy.

Giải thích: Cách bố trí này giúp người dùng đọc thông tin theo thứ tự hợp lý, so sánh giá nhanh và dễ tìm thấy nút thực hiện hành động.

**5. Trật tự quét F-Pattern:**

Hàng đầu tiên → trượt dọc mép trái qua các hàng tiếp theo → so sánh dọc cột giá → kết thúc tại nút Đặt xe ở dưới đáy.

Giải thích: Trật tự này giúp người dùng tiếp nhận thông tin theo từng khu vực, ưu tiên hàng đầu tiên, sau đó so sánh các lựa chọn và cuối cùng thực hiện hành động.

## **Bước 4 – Design và Report: Áp dụng cho ứng dụng của bạn**

**Ứng dụng được chọn: ShopeeFood**

**1. Danh sách so sánh món ăn**

| Tên món ăn | Thời gian | Giá     |
| ---------- | --------- | ------- |
| Cơm tấm    | 20 phút   | 35.000đ |
| Phở bò     | 25 phút   | 40.000đ |
| Bún bò     | 30 phút   | 45.000đ |

**2. Thông số thiết kế**

- Khung lưới: 4 cột.
- Lề trái và phải: 16px.
- Rãnh giữa các cột: 16px.
- Chiều rộng vùng nội dung: 343px.
- Tên món ăn: 2 cột, rộng 163,5px.
- Thời gian: 1 cột, rộng 73,75px.
- Giá: 1 cột, rộng 73,75px.
- Chiều cao mỗi hàng: 56px.
- Khoảng cách giữa các hàng: 8px.
- Tổng chiều cao 3 hàng: `56 × 3 + 8 × 2 = 184px`.

Giải thích: Áp dụng cùng hệ thống lưới 4 cột giúp danh sách món ăn có bố cục đồng nhất. Tên món ăn, thời gian chuẩn bị và giá được đặt ở các cột cố định để người dùng dễ so sánh trước khi lựa chọn.

**3. Report – Mình đã áp dụng ở đâu**

Mình đã áp dụng ở đâu: Danh sách món ăn trên ứng dụng ShopeeFood.

Mình đã áp dụng cách chia lưới 4 cột, căn thẳng giá tiền và phân cấp thông tin để người dùng dễ so sánh các món ăn, thời gian chuẩn bị và giá trước khi lựa chọn.# HCM-K26-CNTT1_Session02_BTTB3

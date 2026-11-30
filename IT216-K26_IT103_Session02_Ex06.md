# EX06 

## Phần 1: Nội dung khu vực Report (Copy dán vào FigJam)

### Bước 1: Tìm lỗi (Phân cấp thị giác & Hướng quét mắt)
1. Vùng Góc trên-phải (Tổng tiền 36.000đ): Vi phạm nguyên lý Kích thước và Độ tương phản (chữ chỉ 12px, màu xám nhạt), khiến Tuấn không nhìn thấy ngay số tiền cần trả khi xe vừa dừng.
2. Vùng Góc trên-phải & Bố cục chung (Vị trí Tổng tiền): Vi phạm nguyên lý Vị trí và mô hình quét Z-Pattern (vùng kết thúc hành động chốt đơn phải nằm ở góc dưới-trái/dưới-phải thay vì góc trên-phải), làm mắt Tuấn phải dò tìm ngược lên trên thay vì tự nhiên trôi xuống nút thanh toán.
3. Vùng Giữa màn hình (4 nút: Thanh toán, Đánh giá, Chia sẻ, Hóa đơn): Vi phạm nguyên lý Kích thước, Độ tương phản và Khoảng trắng (4 nút giống hệt nhau về kích thước, màu sắc và chỉ cách nhau 4px — không đạt bội số của 8), khiến Tuấn dễ bấm nhầm sang nút khác khi đang vội xuống xe.
4. Vùng Danh sách (5 chuyến gần đây): Vi phạm mô hình quét F-Pattern và nguyên lý Khoảng trắng (áp dụng sai Z-Pattern cho danh sách và các hàng dính sát nhau 0px thay vì cách nhau bội số của 8), khiến các dòng thông tin dính chùm, khó quét nhanh theo trục dọc bên trái.

---

### Bước 3: Tính tổng chiều cao danh sách
- Thông số: 5 hàng, mỗi hàng cao 56px, khoảng cách giữa các hàng (4 khoảng hở) là 8px.
- Phép tính: (5 × 56) + (4 × 8) = 280 + 32 = 312px.

---

### Bước 4: Thử với ứng dụng của bạn (Ví dụ mẫu: Màn hình Đặt hàng / Thanh toán ShopeeFood hoặc GrabFood)
- Mình đã áp dụng ở đâu: Mình áp dụng cho màn hình Xác nhận đặt đơn trên ứng dụng giao đồ ăn (thông tin ưu tiên cao nhất là Tổng thanh toán 85.000đ, hành động chính là nút Đặt đơn).
- Cách làm nổi bật (dùng 3/4 nguyên lý): Dùng Kích thước và Độ tương phản (Tổng tiền cỡ 24px Bold màu đen đậm #0F172A, nút Đặt đơn cao 48px nền cam/xanh nổi bật #10B981 chữ trắng/đậm), kết hợp Vị trí ở thanh cố định đáy màn hình (vùng kết thúc Z-Pattern) tách biệt hoàn toàn với danh sách món ăn phía trên.

---

## Phần 2: Hướng dẫn dựng nhanh bên khu vực Design trên FigJam
1. Tạo 2 Section lớn: Đặt tên lần lượt là Design và Report.
2. Dựng khung màn hình chính (Bước 2 — Khung 375 x 812px):
   - Kẻ lưới 4 cột mờ (Opacity ~10%): lề trái/phải (Margin) 16px, rãnh (Gutter) 8px hoặc 16px (bội số của 8).
   - Vùng Z-Pattern trên cùng (Cách mép trên 24px):
     * Trên-trái (Điểm 1): Text 6 km (16px, SemiBold, màu #0F172A).
     * Trên-phải (Điểm 2): Huy hiệu (Badge) bo góc nền nhạt, chữ Mưa x1.2 (12px–14px, Medium).
   - Vùng Z-Pattern chốt hành động (Phần thân dưới màn hình chính):
     * Dưới-trái (Điểm 3): Nhãn nhỏ Tổng tiền (12px Regular, xám #64748B) + con số 36.000đ (32px Bold, màu đậm #0F172A).
     * Dưới-phải (Điểm 4): Nút Thanh toán cao 48px, nền #10B981, chữ #0F172A (16px Bold).
   - 3 nút phụ (Đánh giá, Chia sẻ, Hóa đơn): Đặt thành 1 hàng ngang bên dưới hoặc tách cụm riêng cách nút chính ít nhất 16px–24px, kích thước nhỏ hơn (cao 36px hoặc 40px), nền xám nhạt #E2E8F0, chữ xám #475569 (12px–14px), cách nhau 8px.
3. Dựng Danh sách 5 chuyến gần đây (Bước 3):
   - Dựng đúng 5 hàng chữ nhật, mỗi hàng rộng 343px (theo lề 16px), cao 56px, xếp dọc cách nhau 8px (tổng cao 312px).
   - Theo chuẩn F-Pattern: Căn thẳng mép trái tên chuyến đi (1 dòng, nếu dài ghi kèm ... ở cuối, ví dụ: Chuyến 1: Quận 1 → Quận 3... – 14px SemiBold) và thời gian bên dưới (12px Regular); cột giá tiền (42.000đ, 28.000đ...) căn thẳng hàng dọc bên phải của cả 5 hàng.
   - Ghi chú số đo (Annotation): Kéo mũi tên/sticky note cạnh các phần tử ghi rõ kích thước, tên font và mã màu HEX (#10B981, #0F172A).
4. Dựng khung màn hình Bước 4: Vẽ khung 375 x 812px bên cạnh mô phỏng màn hình Xác nhận đặt đơn bằng các khối chữ nhật đơn giản (không dùng logo thật), làm nổi bật khối 85.000đ (24px Bold) và nút Đặt đơn (cao 48px, màu #10B981) ở đáy màn hình kèm ghi chú thông số.
5. Nộp bài: Bấm Share -> Anyone with the link (Can view) -> Copy link dán vào ô nộp bài trên LMS.

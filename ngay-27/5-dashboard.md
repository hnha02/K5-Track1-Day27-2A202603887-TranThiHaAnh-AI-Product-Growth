# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Tô màu bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md), theo đúng ngưỡng đã commit ở `005ec10` (không sửa ngưỡng sau khi thấy số).

- Sản phẩm: Keeply · app AI ghi biên bản họp cho cá nhân
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần 4 của người trả tiền mới · hiện chưa tách được người trả tiền (số gần nhất: W4 của đợt kích hoạt 37% → 34% → 20%) · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần 4 của người trả tiền mới | Chưa tính được: Khối 2 chỉ có W4 của đợt kích hoạt (gồm cả người miễn phí) 37% · 34% · 20%, không tách người trả tiền | ≥ 94,4% / 91,5–94,4% / < 91,5% | TỰ TÍNH | G1 | XÁM |
| BÁO SỚM | L2 | Kích hoạt 7 ngày của tài khoản mới | ≥ 34% (4.080 ÷ 12.000 ghi xong biên bản ngay ngày đầu; chưa có số 7 ngày, chưa lọc cuộc họp < 5 phút) | chưa có mốc | TỰ ĐO | O4 | XÁM |
| VẬN HÀNH | O1 | Chi phí AI mỗi người trả tiền (quy tháng) | Chưa có số tháng đầu (kế hoạch Khối 1: 28.000đ) | ≤ 28.000đ / 28.000–29.000đ / > 29.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ người trả tiền dùng nặng | Chưa có số tháng đầu (Khối 1: nhóm nặng ≤ 10%) | ≤ 10% / 10–11,6% / > 11,6% | TỰ TÍNH | O1 | XÁM |
| VẬN HÀNH | O3 | CAC quảng cáo mỗi người trả tiền mới | Chưa có chi tiêu quảng cáo tháng đầu (kế hoạch Khối 1: 420.000đ) | ≤ 420.000đ / 420.000–426.000đ / > 426.000đ | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O4 | Chuyển đổi miễn phí sang trả tiền trong 30 ngày | 5,1% dùng thử → trả tiền (12.000 × 5,1% ≈ 612, khớp 610 người trả tiền); chưa đúng cửa sổ 30 ngày | chưa có mốc | TỰ ĐO | O3 | XÁM |
| KẾT QUẢ | G1 | Tỷ lệ huỷ tháng của người trả tiền | Chưa có: 610 người trả tiền chưa qua kỳ gia hạn đầu | ≤ 5,6% / 5,6–8,5% / > 8,5% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Lãi gộp của nhóm trả tiền | Chưa có hoá đơn AI tháng đầu (doanh thu 610 × 99.000 = 60.390.000đ) | ≥ 71,7% / 70,7–71,7% / < 70,7% | TỰ TÍNH | | XÁM |

Đọc nhanh: bảng XÁM không phải vì không có gì đáng lo. Hai tín hiệu trong Khối 2 đã nằm ngoài các ô có màu:

- Đợt 3 (sau chiến dịch quảng cáo lớn) chỉ còn 20% ở W4 và 13% ở W6, còn đang dốc xuống; đợt 1 đi ngang ở 35% từ W6. Nếu người trả tiền của đợt 3 đi cùng đường thì L1 sẽ đỏ.
- Chi phí AI của người miễn phí: 9.000 × 2.500 = 22.500.000đ/tháng, bằng 22.500.000 ÷ 60.390.000 ≈ 37% doanh thu trả tiền, tức ≈ 36.900đ trên mỗi người trả tiền. O1 và G2 theo định nghĩa đã commit không đếm khoản này, nên bảng không bắt được nó (xem mục "Chưa đo được").

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 < 91,5% TRONG 2 cohort tuần liên tiếp VÀ mỗi cohort ≥ 50 người trả tiền mới THÌ dừng tăng ngân sách quảng cáo, gọi 10 người bỏ dùng tuần 4, bật email nhắc kết nối lịch ngày 14 KHÔNG THÌ không tăng quảng cáo để bù khách huỷ hay gửi mã giảm giá cho người bỏ dùng.
2. NẾU O1 > 29.000đ TRONG 2 tuần liên tiếp VÀ ≥ 200 tài khoản trả tiền THÌ chuyển tóm tắt cuộc họp > 60 phút sang mô hình rẻ hơn, tắt tóm tắt lại tự động KHÔNG THÌ không tăng giá gói 99.000đ cho mọi người.
3. ⏹ NẾU O2 > 11,6% TRONG 2 tuần liên tiếp VÀ ≥ 200 tài khoản trả tiền THÌ ngừng ghi không giới hạn: trần 20 giờ/tháng cho người mới, mời người vượt trần lên gói dùng nặng KHÔNG THÌ không khoá hay hạ chất lượng âm thầm tài khoản người dùng nặng hiện có.
4. ⏹ NẾU O3 > 426.000đ TRONG 2 tuần liên tiếp VÀ ≥ 30 người trả tiền mới có UTM mỗi tuần THÌ cắt nhóm quảng cáo có CAC cao nhất, dồn tối đa 20% sang nhóm rẻ nhất, tổng chi không tăng KHÔNG THÌ không mở kênh mới hay tăng tổng ngân sách để kéo CAC trung bình xuống.
5. ⏹ NẾU G1 > 8,5% TRONG 2 tháng liên tiếp VÀ ≥ 300 người trả tiền đầu tháng THÌ đóng băng quảng cáo ở 50% tháng trước, chuyển 1 kỹ sư sửa trải nghiệm tuần 2–4 KHÔNG THÌ không chạy khuyến mãi giảm giá gói năm để khoá khách.

- GUARDRAIL: Khi đẩy O1 xuống, L1 của cohort mới không được giảm quá 2 điểm % so với trung bình 2 cohort trước đó; khi đẩy O4 lên, tỷ lệ hoàn tiền trong 7 ngày không được vượt 5% người trả tiền mới.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1, nhưng hôm nay chưa đủ điều kiện vì L1 còn XÁM. Khối 2 cho W4 của đợt kích hoạt 37% → 34% → 20%, đợt 3 sau quảng cáo lớn tụt 17 điểm %. Ngày 21/12/2026 tách được người trả tiền của các đợt đó; nếu 2 đợt liên tiếp (mỗi đợt ≥ 50 người) có L1 < 91,5% thì Luật 1 chạy ngay thứ Hai kế tiếp. Các luật 2–5 cần số chi phí, CAC và huỷ mà Khối 2 không có.

## Cổng 90 ngày

Tính từ 14/12/2026. FIX chỉ dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · giữ chân tuần 4 của người trả tiền mới | Tách được L1 cho ≥ 2 cohort tuần, mỗi cohort ≥ 50 người, và cả 2 cohort ≥ 91,5% (cổng học: L1 có đo được và có thật sự báo trước huỷ không) | File `l1_cohort.csv` xuất từ bảng sự kiện ghép cổng thanh toán, có danh sách user_id ẩn danh và ngày gia hạn | FIX: sửa luồng tuần 1–4 (nhắc kết nối lịch, email ngày 14) theo 10 cuộc gọi của Luật 1, đo lại 2 cohort mới |
| Ngày 60 | O3 · CAC quảng cáo mỗi người trả tiền mới | ≤ 426.000đ trong 4 tuần liên tiếp, tổng chi quảng cáo không tăng | Báo cáo tuần xuất từ trình quản lý quảng cáo ghép người trả tiền có UTM ở cổng thanh toán | PIVOT kênh: dừng nhóm quảng cáo vượt 426.000đ, chuyển ngân sách sang nội dung và giới thiệu từ biên bản được chia sẻ |
| Ngày 90 | G1 · tỷ lệ huỷ tháng của người trả tiền | ≤ 8,5% ở cả tháng 2 và tháng 3, mỗi tháng ≥ 300 người trả tiền đầu tháng | Báo cáo gia hạn / huỷ của cổng thanh toán, tháng 01 và 02/2027 | KILL: dừng toàn bộ quảng cáo trả tiền và dừng bán gói tháng B2C qua quảng cáo |

- KILL CRITERIA: Nếu đến 14/03/2027 tỷ lệ huỷ tháng G1 vẫn > 8,5% trong 2 tháng liên tiếp (LTV/CAC < 2), dừng toàn bộ chi quảng cáo trả tiền và dừng bán gói tháng B2C qua quảng cáo.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Giữ chân tuần 4 của người trả tiền mới | Nối user_id của app với mã khách ở cổng thanh toán, tách đường giữ chân theo ngày thanh toán đầu (Khối 2 chỉ có đợt kích hoạt) | 21/12/2026 |
| L2 · Kích hoạt 7 ngày của tài khoản mới | Gắn thời lượng vào sự kiện `meeting_recorded` để lọc cuộc họp < 5 phút, đếm trong 7 ngày thay vì ngày đầu; 2 cohort tuần để có mốc TỰ ĐO | 04/01/2027 |
| O1 · Chi phí AI mỗi người trả tiền | Xuất log gọi API nhận giọng nói và mô hình ngôn ngữ của tháng đầu theo user_id, lọc tài khoản trả tiền | 18/12/2026 |
| O2 · Tỷ lệ người trả tiền dùng nặng | Cùng bản log của O1, tính chi phí 30 ngày cuốn chiếu từng người, đếm người ≥ 85.000đ | 18/12/2026 |
| O3 · CAC quảng cáo mỗi người trả tiền mới | Chi tiêu tháng đầu từ trình quản lý quảng cáo, nhất là chiến dịch lớn của đợt 3, ghép người trả tiền có UTM | 18/12/2026 |
| O4 · Chuyển đổi miễn phí sang trả tiền trong 30 ngày | Đếm theo cohort đăng ký đủ 30 ngày thay cho tỷ lệ dùng thử → trả tiền 5,1%; 2 cohort để có mốc TỰ ĐO | 26/01/2027 |
| G1 · Tỷ lệ huỷ tháng của người trả tiền | Chờ hết kỳ gia hạn đầu tiên của 610 người trả tiền, lấy báo cáo gia hạn ở cổng thanh toán | 14/01/2027 |
| G2 · Lãi gộp của nhóm trả tiền | Hoá đơn nhà cung cấp mô hình tháng đầu, tách phần của tài khoản trả tiền | 05/01/2027 |
| Chi phí AI người miễn phí trên mỗi người trả tiền (chưa có trên bảng) | Ước từ Khối 1 + Khối 2: 9.000 × 2.500 ÷ 610 ≈ 36.900đ/người trả tiền/tháng; cần log API thật của tài khoản miễn phí. Ngưỡng cho chỉ số này sẽ TỰ TÍNH ở chu kỳ sau, không đặt bây giờ khi đã thấy số | 18/12/2026 |

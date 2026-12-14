# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Khối 1 dùng cho mọi phép tính dưới đây (bài A · Keeply, số của đề): giá 99.000đ/tháng · chi phí AI trung bình 28.000đ/người trả tiền/tháng · 10% dùng nặng nhất 85.000đ/người/tháng · người miễn phí 2.500đ/tháng · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần 4 của người trả tiền mới | ≥ 94,4% | 91,5% – 94,4% | < 91,5% | TỰ TÍNH: xem phép tính L1 (hiệu chỉnh TỰ ĐO: đo 2 cohort từ 14/12/2026, kiểm lại mốc ngày 25/01/2027) | Người không ghi cuộc họp nào ở tuần 4 gần như chắc sẽ không gia hạn, nên tỷ lệ bỏ dùng tuần 4 là mức sàn của tỷ lệ huỷ tháng: nó phải nằm dưới mức huỷ 5,6% (LTV/CAC = 3) và 8,5% (LTV/CAC = 2) của G1 |
| L2 | Kích hoạt 7 ngày của tài khoản mới | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Khối 1 không có số nào nối kích hoạt với doanh thu, và tôi không có benchmark ngành cho đúng định nghĩa "biên bản thật ≥ 5 phút trong 7 ngày", nên đặt số lúc này là đoán |
| O1 | Chi phí AI mỗi người trả tiền (7 ngày cuốn chiếu, quy ra tháng) | ≤ 28.000đ | 28.000đ – 29.000đ | > 29.000đ | TỰ TÍNH: xem phép tính O1 | Trên 29.000đ thì lãi gộp mỗi người không đủ trả CAC 420.000đ trong 6 tháng; 28.000đ là mức kế hoạch của Khối 1, nên khoảng vàng chỉ rộng 1.000đ vì kinh tế đơn vị gần như không còn đệm |
| O2 | Tỷ lệ người trả tiền dùng nặng | ≤ 10% | 10% – 11,6% | > 11,6% | TỰ TÍNH: xem phép tính O2 | Mỗi điểm % người dùng nặng thêm vào kéo chi phí AI trung bình lên khoảng 633đ, nên vượt 11,6% là O1 chạm 29.000đ; 10% là tỷ trọng ở Khối 1 |
| O3 | CAC quảng cáo mỗi người trả tiền mới | ≤ 420.000đ | 420.000đ – 426.000đ | > 426.000đ | TỰ TÍNH: xem phép tính O3 | Trên 426.000đ thì 71.000đ lãi gộp mỗi tháng không hoàn vốn CAC trong 6 tháng; 420.000đ là CAC ở Khối 1 (hoàn vốn 5,9 tháng) |
| O4 | Chuyển đổi miễn phí sang trả tiền trong 30 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ (2 cohort tuần, mỗi cohort đủ 30 ngày) từ 14/12/2026, dự kiến có mốc ngày 26/01/2027 | Khối 1 chỉ cho CAC trên người trả tiền chứ không cho số tài khoản miễn phí cần để ra một người trả tiền, nên chưa suy ngược được mức chuyển đổi tối thiểu |
| G1 | Tỷ lệ huỷ tháng của người trả tiền | ≤ 5,6% | 5,6% – 8,5% | > 8,5% | TỰ TÍNH: xem phép tính G1 | Huỷ ≤ 5,6%/tháng mới giữ LTV/CAC ≥ 3 (mục tiêu công ty); trên 8,5% thì LTV/CAC dưới 2, tức đã mất quá nửa khoảng đệm giữa mục tiêu 3 và hoà vốn 1 |
| G2 | Lãi gộp của nhóm trả tiền | ≥ 71,7% | 70,7% – 71,7% | < 70,7% | TỰ TÍNH: xem phép tính G2 | 71,7% là lãi gộp khi chi phí AI đúng 28.000đ như Khối 1; dưới 70,7% (chi phí AI > 29.000đ) thì hoàn vốn CAC vượt 6 tháng |

## Phép tính TỰ TÍNH

Mỗi bước tự bấm lại bằng máy tính (Python). Làm tròn theo hướng chặt hơn cho xanh.

### G1

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ
- Muốn LTV/CAC ≥ 3 thì LTV ≥ 3 × 420.000 = 1.260.000đ
- Số tháng ở lại tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Tỷ lệ huỷ tối đa = 1 ÷ 17,75 ≈ 5,63% → lấy **5,6%** (kiểm: 71.000 ÷ 0,056 ≈ 1.267.857đ; 1.267.857 ÷ 420.000 ≈ 3,02 ≥ 3)
- Mốc đỏ: LTV/CAC = 2 thì LTV = 2 × 420.000 = 840.000đ; huỷ = 71.000 ÷ 840.000 ≈ 8,45% → **8,5%** (kiểm: 71.000 ÷ 0,085 ÷ 420.000 ≈ 1,99)
- Vì sao chọn 2 làm mốc đỏ: hoà vốn là LTV/CAC = 1, mục tiêu là 3; 2 = (3 + 1) ÷ 2 là điểm giữa. Qua mốc đó là đã tiêu quá nửa khoảng đệm.

### L1

- Giả định (ghi rõ để kiểm lại): người trả tiền không ghi cuộc họp nào trong ngày 22–28 sẽ không gia hạn ở kỳ ngày 30. Nhịp dùng tự nhiên của biên bản họp là hằng tuần, nên một tuần trắng ngay trước kỳ gia hạn là tín hiệu mạnh.
- Khi đó: tỷ lệ huỷ của cohort ≥ tỷ lệ bỏ dùng tuần 4 = 1 − L1
- Muốn huỷ ≤ 5,6% (G1 xanh) thì 1 − L1 ≤ 5,6% → L1 ≥ 1 − 0,056 = 0,944 = **94,4%**
- Muốn huỷ ≤ 8,5% (G1 chưa đỏ) thì L1 ≥ 1 − 0,085 = 0,915 = **91,5%**
- Hiệu chỉnh TỰ ĐO: sau 2 cohort (đo từ 14/12/2026), so tỷ lệ huỷ thật của người bỏ dùng tuần 4 với người còn dùng. Nếu người bỏ dùng tuần 4 chỉ huỷ p < 100% thì nới mốc: L1 ≥ 1 − 0,056 ÷ p. Ngưỡng hôm nay là bản chặt nhất (p = 1).

### O1

- Mục tiêu hoàn vốn CAC ≤ 6 tháng → lãi gộp mỗi người mỗi tháng ≥ 420.000 ÷ 6 = 70.000đ
- Chi phí AI tối đa = 99.000 − 70.000 = **29.000đ**/người/tháng
- Ở Khối 1: chi phí AI 28.000đ → hoàn vốn = 420.000 ÷ (99.000 − 28.000) = 420.000 ÷ 71.000 ≈ 5,92 tháng
- Vậy xanh ≤ 28.000đ (đúng kế hoạch), đỏ > 29.000đ (hoàn vốn > 6 tháng). Khoảng vàng chỉ 1.000đ, đúng bằng phần đệm thật của kinh tế đơn vị.

### O2

- Khối 1: 10% dùng nặng tốn 85.000đ, trung bình chung 28.000đ → chi phí trung bình của 90% còn lại = (28.000 − 0,1 × 85.000) ÷ 0,9 = 19.500 ÷ 0,9 ≈ 21.667đ
- Chi phí trung bình theo tỷ trọng dùng nặng s: O1 = s × 85.000 + (1 − s) × 21.667 = 21.667 + s × 63.333
- Mỗi 1 điểm % s thêm vào: 0,01 × 63.333 ≈ 633đ
- Muốn O1 ≤ 29.000đ: s ≤ (29.000 − 21.667) ÷ 63.333 = 7.333 ÷ 63.333 ≈ 0,1158 → **11,6%**
- Kiểm: 21.667 + 0,10 × 63.333 ≈ 28.000đ (khớp Khối 1, nên xanh ≤ 10%)
- Giới hạn của phép tính: coi nhóm dùng nặng tốn đúng 85.000đ; nếu họ tốn hơn thì mốc đỏ thật thấp hơn 11,6%, nên O1 vẫn là đèn chính cho chi phí.

### O3

- Lãi gộp mỗi người mỗi tháng = 99.000 − 28.000 = 71.000đ
- Hoàn vốn ≤ 6 tháng → CAC ≤ 6 × 71.000 = **426.000đ**
- Ở Khối 1: 420.000 ÷ 71.000 ≈ 5,92 tháng → xanh ≤ 420.000đ
- Lưu ý: với huỷ 5,6%, CAC 426.000đ cho LTV/CAC = 1.267.857 ÷ 426.000 ≈ 2,98, tức vàng của O3 cũng đã chạm mục tiêu LTV/CAC.

### G2

- Lãi gộp % ở Khối 1 = (99.000 − 28.000) ÷ 99.000 = 71.000 ÷ 99.000 ≈ 71,7% → xanh ≥ **71,7%**
- Lãi gộp % khi chi phí AI chạm mức tối đa của O1 = (99.000 − 29.000) ÷ 99.000 = 70.000 ÷ 99.000 ≈ 70,7% → đỏ < **70,7%**

# Nhật ký hỗ trợ AI

Công cụ: Claude Code (model Claude Opus 5.5), chạy trong VS Code trên repo này. Tôi giao việc bằng một câu "làm bài lab này"; AI đọc đề, docs, RUBRIC và script kiểm, rồi soạn bản nháp cả 5 trạm. Các phép tính được bấm lại bằng Python. Phần "Tôi kiểm lại" ở cột cuối là việc tôi làm sau khi đọc bản nháp.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply (B2C) | AI đề xuất, tôi giữ | Lý do: Khối 1 của bài A đủ số (giá, chi phí AI, CAC, mục tiêu LTV/CAC và hoàn vốn) để suy ngược nhiều ngưỡng TỰ TÍNH nhất |
| Trạm 1: câu chốt loại, bảng bộ chỉ số B2C | AI soạn | AI không mở được deck Day 27 trên LMS, nên bảng bộ chỉ số dựa trên thuật ngữ trong docs của repo (kích hoạt, giữ chân, nhịp dùng tự nhiên, nhóm dùng nặng, kinh tế đơn vị). Tôi cần đối chiếu với slide "Bộ chỉ số B2C / B2B / B2B2C" và thêm dòng còn thiếu |
| Trạm 2: chọn 8 chỉ số, viết thẻ đèn | AI soạn | Script kiểm: 2 báo sớm, 4 vận hành, 2 kết quả, có chỉ số chi phí AI (O1, O2). AI tự loại NPS và "số người dùng hoạt động tháng" vì không viết được cột predicts có độ trễ |
| Trạm 3: 6 ngưỡng TỰ TÍNH (L1, O1, O2, O3, G1, G2) | AI tính | Bấm lại bằng Python: 71.000 ÷ 1.260.000 ≈ 5,63%; 71.000 ÷ 840.000 ≈ 8,45%; 99.000 − 420.000 ÷ 6 = 29.000đ; 6 × 71.000 = 426.000đ; (29.000 − 21.667) ÷ 63.333 ≈ 11,58%; 70.000 ÷ 99.000 ≈ 70,7%. Kiểm cả chiều ngược: huỷ 5,6% cho LTV/CAC ≈ 3,02 |
| Ngưỡng NGÀNH (RevenueCat, ICONIQ) | Từ chối | Không có deck để lấy số và ngày kiểm tra; không dùng số benchmark nhớ trong đầu vì không truy được nguồn. L2 và O4 chuyển sang TỰ ĐO. Tôi có thể thêm một ngưỡng NGÀNH từ deck (kèm ngày kiểm tra) để đủ ý 3c |
| Mốc đỏ G1 ở LTV/CAC = 2 | AI đề xuất, tôi cần quyết | Là điểm giữa của mục tiêu 3 và hoà vốn 1, không phải số tính ra từ Khối 1; ghi rõ trong mục phép tính G1 để coach thấy đây là lựa chọn có lý do, không phải số tròn đoán |
| Thứ tự commit | AI | Ngưỡng commit ở `211be9d`, luật ở `b0a6b1b`, rồi mới mở Khối 2 và tô màu ở commit sau. Script in dòng "Thứ tự commit" là ✓ |
| Trạm 4: 5 luật, guardrail | AI soạn | Mỗi vế KHÔNG THÌ chặn phản xạ B2C: đổ thêm quảng cáo, giảm giá, tăng giá cho tất cả. Có 4 luật ⏹. Tôi cần dán 5 luật vào Chat Phản biện bằng prompt red-team ở docs/06 trước khi nộp |
| Tô màu từ Khối 2 | AI, có từ chối | Từ chối tô L1 bằng đường giữ chân của đợt kích hoạt (37% · 34% · 20%): đợt đó gồm cả người miễn phí, còn L1 định nghĩa trên người trả tiền, nên tô ĐỎ là sai định nghĩa. Để XÁM và ghi cách đo ở "Chưa đo được" |
| Phát hiện chi phí AI người miễn phí ≈ 37% doanh thu | AI tính từ Khối 1 + Khối 2 | 9.000 × 2.500 = 22.500.000đ; 610 × 99.000 = 60.390.000đ; tỷ lệ ≈ 37%. Không sửa định nghĩa O1/G2 hay thêm ngưỡng sau khi thấy số; ghi vào "Chưa đo được", đặt ngưỡng ở chu kỳ sau |

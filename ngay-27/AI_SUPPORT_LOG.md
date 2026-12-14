# Nhật ký hỗ trợ AI

Tôi dùng Claude Code (model Claude Opus 5.5) trong VS Code, chạy trực tiếp trên repo này. Tôi giao việc bằng một câu: "làm bài lab này". Claude Code đọc đề, docs, RUBRIC và script kiểm, rồi soạn cả 5 trạm, tự bấm lại các phép tính bằng Python, commit theo đúng thứ tự trạm và chạy `kiem_nop_bai.py`. Việc của tôi gồm: yêu cầu push lên GitHub với tác giả commit là tôi, và quyết định ghi lại nhật ký này cho đúng thực tế. Những dòng "Tôi cần" dưới đây là việc tôi chưa làm tại thời điểm nộp bản này.

| Việc | AI hay tôi? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply (B2C) | AI chọn, tôi đồng ý | Claude chọn bài A vì Khối 1 đủ số (giá, chi phí AI, CAC, mục tiêu LTV/CAC và hoàn vốn) để suy ngược nhiều ngưỡng TỰ TÍNH nhất; tôi giữ lựa chọn này |
| Trạm 1: câu chốt loại, bảng bộ chỉ số B2C | AI soạn | Claude không mở được deck Day 27 trên LMS, nên bảng bộ chỉ số dựa trên thuật ngữ trong docs của repo. Tôi cần đối chiếu với slide "Bộ chỉ số B2C / B2B / B2B2C" và thêm dòng còn thiếu |
| Trạm 2: chọn 8 chỉ số, viết thẻ đèn | AI soạn | Script kiểm: 2 báo sớm, 4 vận hành, 2 kết quả, có chỉ số chi phí AI (O1, O2). Claude loại NPS và "số người dùng hoạt động tháng" vì không viết được cột predicts có độ trễ |
| Trạm 3: 6 ngưỡng TỰ TÍNH (L1, O1, O2, O3, G1, G2) | AI tính, AI kiểm bằng Python | 71.000 ÷ 1.260.000 ≈ 5,63%; 71.000 ÷ 840.000 ≈ 8,45%; 99.000 − 420.000 ÷ 6 = 29.000đ; 6 × 71.000 = 426.000đ; (29.000 − 21.667) ÷ 63.333 ≈ 11,58%; 70.000 ÷ 99.000 ≈ 70,7%; chiều ngược: huỷ 5,6% cho LTV/CAC ≈ 3,02. Tôi cần tự bấm máy tính lại các phép này |
| Ngưỡng NGÀNH (RevenueCat, ICONIQ) | AI từ chối | Không có deck để lấy số và ngày kiểm tra, nên Claude không dùng số benchmark nhớ sẵn vì không truy được nguồn; L2 và O4 chuyển sang TỰ ĐO. Tôi cần thêm một ngưỡng NGÀNH từ deck, kèm ngày kiểm tra |
| Mốc đỏ G1 ở LTV/CAC = 2 | AI đề xuất, tôi quyết giữ | Là điểm giữa của mục tiêu 3 và hoà vốn 1, là một lựa chọn có lý do chứ không tính ra từ Khối 1; đã ghi rõ ở mục phép tính G1. Tôi đọc lại và quyết giữ nguyên mốc 2 |
| Thứ tự commit | AI | Ngưỡng commit ở `211be9d`, luật ở `b0a6b1b`, rồi mới mở Khối 2 và tô màu ở commit sau; script in dòng "Thứ tự commit" là ✓ |
| Trạm 4: 5 luật, guardrail | AI soạn | Mỗi vế KHÔNG THÌ chặn một phản xạ sai của B2C: đổ thêm quảng cáo, giảm giá, tăng giá cho tất cả; có 4 luật ⏹. Chưa chạy prompt red-team ở docs/06; tôi cần dán 5 luật vào Chat Phản biện |
| Tô màu từ Khối 2 | AI tô, tôi quyết giữ L1 XÁM | Claude từ chối tô L1 bằng đường giữ chân của đợt kích hoạt (37% · 34% · 20%): đợt đó gồm cả người miễn phí, còn L1 chỉ tính người trả tiền, nên tô ĐỎ là sai định nghĩa. L1 để XÁM, cách đo ghi ở mục "Chưa đo được". Tôi quyết giữ L1 XÁM: không coi "đợt" trong Khối 2 là cohort người trả tiền, vì Khối 2 không nói rõ đợt gồm ai |
| Phát hiện chi phí AI của người miễn phí ≈ 37% doanh thu | AI tính từ Khối 1 + Khối 2 | 9.000 × 2.500 = 22.500.000đ; 610 × 99.000 = 60.390.000đ; tỷ lệ ≈ 37%. Không sửa định nghĩa O1, G2 hay thêm ngưỡng sau khi thấy số; ghi vào "Chưa đo được", đặt ngưỡng ở chu kỳ sau |
| Ô "Lớp" ở README | Tôi | Claude đoán "AI20K K5 · Track 1" từ tên repo; tôi sửa thành lớp thật: "Track 1" |
| Tác giả commit, push lên GitHub | Tôi yêu cầu, AI làm | Tôi yêu cầu chỉ để tên tôi làm tác giả commit; Claude bỏ dòng đồng tác giả khỏi 3 commit chưa push, rồi push và chạy lại script kiểm |

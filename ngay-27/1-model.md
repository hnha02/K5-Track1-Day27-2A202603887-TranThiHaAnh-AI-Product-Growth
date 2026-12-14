# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Từng cá nhân tự bấm thanh toán gói tháng 99.000đ trong app, bằng thẻ hoặc ví của chính họ. Hôm nay không có hợp đồng doanh nghiệp nào, cũng không có đối tác chia doanh thu.
- Ai dùng: Chính người trả tiền: họ tự cài app, tự bật ghi cho cuộc họp của mình và tự đọc biên bản. Người trả tiền và người dùng là một người.
- Chạm người dùng cuối: Không có trung gian. Chúng tôi chạm người dùng trực tiếp qua app Keeply (đăng ký, ghi âm, biên bản, thông báo, email) và có toàn bộ dữ liệu dùng của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ từng cá nhân tự trả gói tháng, người trả tiền cũng là người mở app ghi cuộc họp mỗi tuần, và không có bên trung gian nào đứng giữa: chúng tôi chạm họ trực tiếp qua app và có dữ liệu dùng của họ.

## Bộ chỉ số của mô hình: đo được hay chưa

Bộ chỉ số B2C theo slide "Bộ chỉ số B2C / B2B / B2B2C" (đường giữ chân, kích hoạt, chuyển đổi, nhóm dùng nặng, kinh tế đơn vị). Vai: người vận hành Keeply, hỏi "số này nằm ở hệ thống nào". Chưa mở Khối 2.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt 7 ngày (tài khoản mới tạo xong biên bản thật đầu tiên) | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `meeting_recorded` (có thời lượng) và `summary_created` vào bảng sự kiện của app, lọc tài khoản nội bộ, file demo; chạy 2 cohort tuần |
| Giữ chân theo cohort (tuần 1 / tuần 4 / tháng 3) | Đo được hôm nay | Bảng sự kiện của app (`meeting_recorded`) ghép với ngày thanh toán đầu ở cổng thanh toán; cohort theo tuần |
| Nhịp dùng tự nhiên (số cuộc họp ghi mỗi tuần mỗi người) | Đo được hôm nay | Bảng sự kiện của app: đếm `meeting_recorded` theo người theo tuần |
| Chuyển đổi miễn phí → trả tiền (trong 30 ngày) | Chưa đo được, làm được trong 2 tuần | Cổng thanh toán có ngày trả tiền, nhưng cần nối `user_id` của app với mã khách ở cổng thanh toán; cohort cần đủ 30 ngày mới có số |
| Tỷ lệ huỷ tháng của người trả tiền | Đo được hôm nay | Cổng thanh toán: lượt gia hạn thất bại / huỷ gia hạn theo tháng |
| Doanh thu định kỳ tháng (MRR) và ARPU | Đo được hôm nay | Cổng thanh toán (giá gói 99.000đ ở Khối 1) |
| Chi phí AI mỗi người trả tiền | Đo được hôm nay | Khối 1: trung bình 28.000đ/tháng; hằng ngày lấy từ log gọi API nhận giọng nói và mô hình ngôn ngữ, gắn theo `user_id`; đối chiếu hoá đơn nhà cung cấp mô hình cuối tháng |
| Tỷ lệ người dùng nặng và chi phí AI của họ | Đo được hôm nay | Khối 1: 10% dùng nặng nhất tốn 85.000đ/tháng mỗi người; hằng ngày lấy từ cùng log API, xếp hạng theo chi phí 30 ngày cuốn chiếu |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1: 2.500đ/tháng; log API lọc tài khoản chưa trả tiền |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1: 420.000đ; hằng tuần = chi tiêu trong trình quản lý quảng cáo ÷ người trả tiền mới có UTM quảng cáo |
| LTV/CAC và thời gian hoàn vốn CAC | Đo được hôm nay | Tính từ giá, chi phí AI, CAC (Khối 1) và tỷ lệ huỷ tháng (cổng thanh toán); tháng đầu chỉ là ước tính vì chưa có đường giữ chân dài |
| Lan truyền / giới thiệu tự nhiên (hệ số K) | Chưa biết cách đo | App chưa có link mời hay mã giới thiệu; người dùng chia sẻ biên bản qua email/chat ngoài app nên không biết ai đến từ biên bản được chia sẻ. Chưa rõ cách gắn nguồn mà không đọc nội dung biên bản |

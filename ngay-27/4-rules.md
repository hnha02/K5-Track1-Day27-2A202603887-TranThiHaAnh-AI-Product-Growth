# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Phản xạ sai của B2C mà các vế KHÔNG THÌ phải chặn: thấy số xấu thì đổ thêm quảng cáo để "bù" khách, hoặc giảm giá để giữ khách.

## Luật 1 · L1 ⏹
- NẾU: L1 (giữ chân tuần 4 của người trả tiền mới) < 91,5%
- TRONG: 2 cohort tuần liên tiếp
- VÀ: mỗi cohort ≥ 50 người thanh toán lần đầu (dưới 50 người thì 1 người bỏ dùng đã làm lệch 2 điểm %)
- THÌ: Dừng mọi đợt tăng ngân sách quảng cáo, giữ chi tiêu ở mức tuần gần nhất; trong tuần đó PM gọi 10 người trả tiền không ghi cuộc họp nào ở tuần 4 để hỏi họ đã dùng gì thay Keeply, và bật email nhắc "kết nối lịch" vào ngày 14 cho cohort kế tiếp
- KHÔNG THÌ: Không tăng ngân sách quảng cáo để bù số người trả tiền sẽ huỷ, và không gửi mã giảm giá cho người bỏ dùng: cả hai đều làm đầy phễu trên một cái xô thủng

## Luật 2 · O1
- NẾU: O1 (chi phí AI mỗi người trả tiền, quy tháng) > 29.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: ≥ 200 tài khoản trả tiền hiệu lực
- THÌ: Chuyển bước tóm tắt của cuộc họp dài hơn 60 phút sang mô hình ngôn ngữ rẻ hơn đã thử nội bộ, và tắt chế độ "tóm tắt lại" tự động mỗi lần người dùng mở biên bản (chỉ chạy khi người dùng bấm)
- KHÔNG THÌ: Không tăng giá gói 99.000đ cho mọi người trả tiền để bù chi phí: phần lớn người dùng nhẹ không gây ra khoản tăng này và sẽ huỷ

## Luật 3 · O2 ⏹
- NẾU: O2 (tỷ lệ người trả tiền dùng nặng) > 11,6%
- TRONG: 2 tuần liên tiếp
- VÀ: ≥ 200 tài khoản trả tiền hiệu lực
- THÌ: Ngừng mức ghi không giới hạn của gói 99.000đ: đặt trần 20 giờ ghi mỗi tháng cho người đăng ký mới từ thứ Hai tới, và gửi người đang vượt trần lời mời lên gói dùng nặng riêng
- KHÔNG THÌ: Không khoá hay hạ chất lượng âm thầm tài khoản của người dùng nặng hiện có: họ là người dùng trung thành nhất; áp trần cho người mới trước và báo trước 30 ngày cho người cũ

## Luật 4 · O3 ⏹
- NẾU: O3 (CAC quảng cáo mỗi người trả tiền mới) > 426.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: ≥ 30 người trả tiền mới có UTM quảng cáo mỗi tuần
- THÌ: Cắt ngân sách của nhóm quảng cáo có CAC cao nhất (nhóm chiếm phần chi tiêu lớn nhất trong số đang vượt 426.000đ), dồn tối đa 20% ngân sách tuần đó sang nhóm có CAC thấp nhất, tổng chi không tăng
- KHÔNG THÌ: Không mở kênh quảng cáo mới hay tăng tổng ngân sách để "kéo CAC trung bình xuống": chi thêm khi CAC đã vượt mức hoàn vốn chỉ làm lỗ nhanh hơn

## Luật 5 · G1 ⏹
- NẾU: G1 (tỷ lệ huỷ tháng của người trả tiền) > 8,5%
- TRONG: 2 tháng liên tiếp
- VÀ: ≥ 300 người trả tiền đầu mỗi tháng
- THÌ: Đóng băng toàn bộ ngân sách quảng cáo trả tiền ở mức 50% tháng trước, chuyển 1 kỹ sư sang sửa trải nghiệm tuần 2–4 (nhắc lịch họp, chất lượng biên bản tiếng Việt) theo 10 cuộc gọi của Luật 1
- KHÔNG THÌ: Không chạy khuyến mãi giảm giá gói năm để "khoá" khách ở lại: giảm giá che tỷ lệ huỷ một năm nhưng không sửa lý do họ bỏ dùng, và làm lãi gộp G2 rơi xuống dưới mốc 70,7%

## Guardrail

- Khi đẩy O1 xuống (đổi mô hình rẻ hơn ở Luật 2, đặt trần ở Luật 3), L1 của cohort mới không được giảm quá 2 điểm % so với trung bình 2 cohort ngay trước thay đổi; giảm quá 2 điểm % thì khôi phục cấu hình cũ, khoản tiết kiệm đó không tính là thắng.
- Khi đẩy O4 (chuyển đổi miễn phí sang trả tiền) lên bằng nhắc nhở hay ưu đãi, tỷ lệ hoàn tiền trong 7 ngày không được vượt 5% người trả tiền mới của cohort đó; vượt thì thay đổi đó không tính là thắng.

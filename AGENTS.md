# Báo cáo trong repository

Repository này lưu nhiều báo cáo. Mỗi báo cáo có một thư mục riêng trong `reports/` và bộ skill riêng trong thư mục đó.

Khi người dùng yêu cầu làm LPC monthly report, đọc `reports/lpc monthly report/skills/lpc-monthly-report/SKILL.md` và các tài liệu được dẫn trong đó trước khi thực hiện.

Khi người dùng yêu cầu làm Pelican monthly report, đọc `reports/pelican monthly report/skills/monthly-report-pelican/SKILL.md` và các tài liệu được dẫn trong đó. Pelican có quy trình PowerPoint riêng; không dùng skill LPC cho Pelican.

Lưu đầu ra theo tháng, giữ nguyên các báo cáo cũ. Không tự suy đoán dữ liệu, định nghĩa chỉ số hoặc quy trình từ những cuộc trò chuyện không có trong ngữ cảnh hiện tại. Không lưu mật khẩu hoặc API key vào repository.

Mỗi báo cáo mới phải có thư mục riêng `reports/<tên báo cáo>/`, với skill, context, mẫu, dữ liệu, mã và đầu ra nằm trong thư mục đó. Chỉ áp dụng skill LPC cho LPC monthly report; không dùng quy tắc hoặc dữ liệu LPC cho báo cáo khác. Hướng dẫn ở gốc chỉ dùng để định tuyến và quy ước chung.

Khi người dùng yêu cầu Jason weekly report, đọc `reports/Jason weekly report/skills/jason-weekly-report/SKILL.md`. Đây là báo cáo tuần cho Jason gồm Ballistix, Automate IT và Larson Packaging. LPC monthly report và Pelican monthly report thuộc Larson Packaging, nhưng vẫn có skill và mẫu riêng; không tự áp dụng quy tắc báo cáo tháng cho báo cáo tuần.

Khi làm SKB monthly report, đọc `reports/skb monthly report/skills/monthly-report-skb/SKILL.md`. Bộ lọc tên campaign Google Ads là `SKB` cho cả hai kỳ.

## Quy tắc chung sau bàn giao mọi báo cáo

Đọc và áp dụng `skills/report-delivery-cleanup/SKILL.md` khi làm bất kỳ báo cáo nào. Sau khi bàn giao bản final, hỏi người dùng báo cáo đã xong chưa. Khi người dùng xác nhận xong, rà soát và khai báo các file phát sinh (nháp, raw data tải về, file tạm và các file khác), kèm đường dẫn thư mục lưu và dung lượng nếu có, để người dùng chọn giữ hoặc xóa. Xác nhận xong không phải quyền xóa; chỉ xóa các file người dùng lựa chọn rõ ràng. Giữ bản final và các tài nguyên tái sử dụng không được chỉ định xóa. Quy tắc này áp dụng cả các loại báo cáo thêm sau này.

## Campaign có chi tiêu trong kỳ — quy tắc chung

- Xét Cost trong đúng khoảng ngày báo cáo. Mọi campaign thuộc phạm vi báo cáo có **Cost > 0** phải được thể hiện trong dữ liệu báo cáo, bất kể trạng thái: enabled/active, paused, ended/completed, removed/archived hoặc trạng thái khác.
- Không lọc chỉ campaign đang chạy. Mở phạm vi trạng thái đầy đủ, kể cả campaign đã dừng, kết thúc hoặc bị gỡ/lưu trữ nếu nền tảng cung cấp lịch sử; lọc theo chi tiêu trong kỳ, không theo trạng thái hiện tại. Nếu không truy cập được phần lịch sử có chi tiêu, báo thiếu dữ liệu thay vì bỏ qua âm thầm.
- Campaign có chi tiêu phải được đưa vào các bảng campaign được yêu cầu và tổng/KPI tương ứng. Với báo cáo dùng biểu đồ hoặc bảng tổng hợp, tính đủ đóng góp của campaign; vẫn giữ quy tắc top/Other và giới hạn bảng keyword riêng, không tự thêm bảng mới vào mẫu.
- Quy tắc này không đổi phạm vi công ty, tài khoản hoặc phần báo cáo: Pelican vẫn chỉ campaign tên chứa Pelican; các phần LPC yêu cầu loại subscriber vẫn loại subscriber. Không lấy campaign ngoài phạm vi để bù tổng. Trong phạm vi được phép, trạng thái không phải lý do loại campaign có chi tiêu.
- Áp dụng cho mọi nền tảng (Google, LinkedIn, X, OpenAI Ads...) và kỳ so sánh. Kiểm tra các campaign có Cost > 0 trong nguồn đã được phản ánh đầy đủ trong phạm vi báo cáo. Giữ dữ liệu gốc và cập nhật tham chiếu/tổng khi danh sách campaign thay đổi.

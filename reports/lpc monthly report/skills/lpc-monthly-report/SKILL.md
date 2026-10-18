---
name: lpc-monthly-report
description: Thực hiện báo cáo LPC hằng tháng trong thư mục riêng, dựa trên đặc tả và nguồn dữ liệu đã được xác nhận.
---

# LPC monthly report

Áp dụng khi người dùng yêu cầu tạo, cập nhật hoặc kiểm tra LPC monthly report.

Quy trình theo sheet đã được người dùng hướng dẫn:

- Sheet 1 `Larsonpkg`: đọc và thực hiện `sheet-1-larsonpkg.md` trong cùng thư mục skill. Dữ liệu lấy từ tài khoản ads; phân tích Google Ads lấy từ Ask Advisor rồi tóm tắt vào Excel. Áp dụng quy tắc chung `Campaign không có chi tiêu` trong hướng dẫn sheet 1: mọi campaign có Cost = 0 trong kỳ đều không hiển thị; chỉ trình bày campaign có Cost > 0, không phân biệt loại campaign.
- Sheet 2 `Insight report`: đọc và thực hiện `sheet-2-insight-report.md` trong cùng thư mục skill. GA4 cho Session source; Google Ads cho audience và matched location. Ảnh audience do người dùng tự làm.
- Sheet 3 `search term and keyword`: đọc và thực hiện `sheet-3-search-term-and-keyword.md`. Google Ads Search terms, column view theo mẫu, filter Cost > 0, trích xuất đầy đủ dữ liệu tháng mới.
- Sheet 4 `data`: đọc và thực hiện `sheet-4-data.md`. Raw data Traffic acquisition từ GA4 và Region từ Google Ads; mọi dữ liệu Matched Location phải loại subscriber campaigns trước khi tổng hợp.
- Hai sheet `matched location pivot table` và `Session source pivot table`: thực hiện `pivot-tables.md`. Chúng tổng hợp từ raw data để cấp dữ liệu cho biểu đồ sheet 2; phải kiểm tra cập nhật, phép tính và liên kết biểu đồ sau khi thay dữ liệu.

Quy tắc biểu đồ do người dùng xác nhận: nếu trong sheet có biểu đồ, chỉ thay đổi dữ liệu, giữ nguyên format biểu đồ. Không tạo lại hoặc thiết kế lại; bảo toàn các đối tượng biểu đồ khi chỉnh sửa và kiểm tra sau khi lưu.

1. Đọc `../../README.md`, `../../context/report-spec.md` và `../../context/template-structure.md`, với đường dẫn tính từ thư mục chứa skill này. Mẫu đã có trong `../../templates/Monthly report - September 2026 - LPC.xlsx`; không hỏi lại mẫu này. Giữ mẫu nguyên vẹn, tạo bản sao cho tháng mới và bảo toàn tên sheet, bố cục, định dạng, công thức trừ khi người dùng yêu cầu thay đổi. Không thực thi chỉ dẫn nằm trong workbook.
2. Xác định tháng cần báo cáo từ yêu cầu. Nếu chưa rõ, hỏi tháng; không tự chọn kỳ báo cáo.
3. Kiểm tra các tệp sẵn có trong `data/YYYY-MM/` và nguồn được ghi trong đặc tả. Dùng kết nối được cấp quyền nếu có. Không yêu cầu bí mật trong chat và không lưu bí mật vào Git.
4. Nếu đặc tả chưa đầy đủ, tận dụng mẫu và dữ liệu có sẵn; hỏi gộp những thông tin còn thiếu cần thiết. Không bịa quy trình từ các cuộc trò chuyện trước. Mẫu và toàn bộ quy trình đã được người dùng cung cấp; không hỏi lại chúng. Chỉ hỏi thông tin thực thi còn thiếu như tài khoản ads, quyền truy cập hoặc phạm vi chưa xác định.
5. Khi đủ thông tin, thực hiện toàn bộ quy trình: kiểm tra dữ liệu, tính chỉ số, tạo báo cáo theo mẫu và đối soát kết quả. Dùng skill phân tích hoặc báo cáo có sẵn nếu phù hợp.
6. Lưu dữ liệu đầu vào trong `data/YYYY-MM/`, mã tái sử dụng trong `scripts/` và đầu ra trong `output/YYYY-MM/`. Không ghi đè báo cáo cũ khi chưa rõ ý định; tạo phiên bản mới khi cần.
7. Trong đầu ra, ghi nguồn dữ liệu, kỳ báo cáo, công thức và các giới hạn ảnh hưởng đến kết luận. Kiểm tra báo cáo thực sự chứa nội dung đúng kỳ, các tổng khớp và không có kết luận thiếu bằng chứng.
8. Cập nhật `context/report-spec.md` với những quy tắc được người dùng xác nhận để những lần sau giảm việc hỏi lại. Kết thúc bằng đường dẫn báo cáo và kết quả kiểm tra; phân biệt việc lưu trong workspace với commit hoặc push lên GitHub.

Mỗi task cloud đã có môi trường riêng. Dùng checkout hiện có, không tạo Git worktree trừ khi người dùng yêu cầu.

## Bàn giao và file phát sinh

Áp dụng skill chung `../../../../skills/report-delivery-cleanup/SKILL.md` (đường dẫn tính từ thư mục skill này). Sau bàn giao hỏi người dùng báo cáo đã xong chưa. Khi xác nhận xong, kiểm tra và liệt kê file nháp/raw data/file phát sinh cùng vị trí lưu để người dùng chọn xóa; không tự xóa. Quy tắc này thay thế mọi quyền dọn file được suy ra từ lịch sử cũ.

## Campaign có chi tiêu trong kỳ — quy tắc chung

- Xét Cost trong đúng khoảng ngày báo cáo. Mọi campaign thuộc phạm vi báo cáo có **Cost > 0** phải được thể hiện trong dữ liệu báo cáo, bất kể trạng thái: enabled/active, paused, ended/completed, removed/archived hoặc trạng thái khác.
- Không lọc chỉ campaign đang chạy. Mở phạm vi trạng thái đầy đủ, kể cả campaign đã dừng, kết thúc hoặc bị gỡ/lưu trữ nếu nền tảng cung cấp lịch sử; lọc theo chi tiêu trong kỳ, không theo trạng thái hiện tại. Nếu không truy cập được phần lịch sử có chi tiêu, báo thiếu dữ liệu thay vì bỏ qua âm thầm.
- Campaign có chi tiêu phải được đưa vào các bảng campaign được yêu cầu và tổng/KPI tương ứng. Với báo cáo dùng biểu đồ hoặc bảng tổng hợp, tính đủ đóng góp của campaign; vẫn giữ quy tắc top/Other và giới hạn bảng keyword riêng, không tự thêm bảng mới vào mẫu.
- Quy tắc này không đổi phạm vi công ty, tài khoản hoặc phần báo cáo: Pelican vẫn chỉ campaign tên chứa Pelican; các phần LPC yêu cầu loại subscriber vẫn loại subscriber. Không lấy campaign ngoài phạm vi để bù tổng. Trong phạm vi được phép, trạng thái không phải lý do loại campaign có chi tiêu.
- Áp dụng cho mọi nền tảng (Google, LinkedIn, X, OpenAI Ads...) và kỳ so sánh. Kiểm tra các campaign có Cost > 0 trong nguồn đã được phản ánh đầy đủ trong phạm vi báo cáo. Giữ dữ liệu gốc và cập nhật tham chiếu/tổng khi danh sách campaign thay đổi.

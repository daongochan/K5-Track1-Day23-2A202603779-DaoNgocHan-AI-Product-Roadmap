# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | — | Ước lượng nhanh chi phí mô hình, hạ tầng, giá trị mỗi lượt nhắc việc thành công và biên lợi nhuận ở NV3 mục B (để mức tự tin thấp 0,5); lập mô hình kinh tế đơn vị cho thử nghiệm ở tầng Bây giờ |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [Day 17 README](https://github.com/daongochan/K5-Track1-Day17-3Gigawatts/blob/main/README.md) (3 phỏng vấn P01–P03: 1 ca quên việc khi về nhà ở P02, 2/3 tìm ảnh trong vài giây, 3/3 dùng kênh nhắc ngoài); [Day 19 Design Sheet](https://github.com/ttkien0710/K5-Track1-Day19-3Gigawatts/blob/main/three-option-design-sheet.md) và [Feedback P01](https://github.com/ttkien0710/K5-Track1-Day19-3Gigawatts/blob/main/prototype-feedback-2A202603779.md) (3 phương án A/B/C theo phổ tự trị; phiên P01 dài 13:39 chọn Option B, hỏi 9 lần, bấm nhầm Duyệt thẻ biên lai lỗi cài sẵn 450.000 đ) | Dùng làm nguồn viết danh sách việc và giả thuyết ở NV1 (sửa lỗi thẻ nối tiếp Option B, phân loại ảnh nhiễu/cá nhân, chặn ảnh nhạy cảm), thiết kế 4 mức tự động khớp phổ A/B/C ở NV3 và kiểm chứng tần suất quên khi chuyển bối cảnh ở NV4 |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | — | Ghi thành việc chìm ở tầng Bây giờ: lập bộ bằng chứng chạy thử thực tế gồm danh sách rủi ro (bỏ sót việc, báo nhầm biên lai đã thanh toán, lộ mật khẩu/OTP, thiên lệch bấm Duyệt theo quán tính như ca P01) và báo cáo chạy thử trên tối thiểu 30 người dùng thật trong 4 tuần |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | — | Ghi thành việc chìm ở tầng Bây giờ: xây bộ đề chuẩn tối thiểu 200 ảnh chụp màn hình tổng hợp/ẩn danh phủ 5 nhóm (giao việc có hạn tương đối, lịch hẹn, biên lai đã thanh toán, ảnh giải trí/mua sắm, ảnh chứa mật khẩu/OTP/STK), 2 người chấm khớp ≥ 90% và chốt báo cáo đánh giá trước khi lên Mức 1 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | — | Ghi thành việc chìm ở tầng Bây giờ (xong trước khi lên Mức 2): phân loại rủi ro theo Luật Trí tuệ nhân tạo (Điều 9), gắn thông báo đang tương tác với AI từ Mức 0 (Điều 11), quy trình xin đồng ý xử lý ảnh chụp màn hình có dữ liệu cá nhân/bên thứ ba và cơ chế chặn trích xuất ảnh mật khẩu, OTP, số tài khoản |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | — | Dùng lịch rà soát mẫu 30/60/90 và 4 sự kiện ở NV4 (ngay-23/4-ra-soat.md); gắn ghi nhận các sự kiện lõi (duyệt/sửa/bỏ qua thẻ gợi ý, mở thông báo nhắc, xác nhận hoàn thành việc) trong bản thử nghiệm tầng Bây giờ |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số đầu việc trích từ ảnh chụp màn hình được người dùng mở lại qua lời nhắc và xác nhận hoàn thành trước hạn mỗi tuần (đơn vị: lượt việc hoàn thành trước hạn/tuần).
- Chỉ số đầu vào 1: Tỷ lệ AI phân loại và trích xuất đúng đầu việc, người giao và hạn chót mà không báo nhầm ảnh nhiễu hoặc biên lai đã thanh toán (% trên tổng số ảnh chụp màn hình được xử lý).
- Chỉ số đầu vào 2: Tỷ lệ thẻ gợi ý việc được người dùng bấm Duyệt giữ nguyên không cần sửa và không duyệt nhầm ca lỗi cài sẵn (% trên tổng số thẻ gợi ý hiển thị).
- Chỉ số đầu vào 3: Tỷ lệ lời nhắc gửi vào thời điểm chuyển bối cảnh (ví dụ khi rời chỗ làm hoặc 20:00 tối) được người dùng mở xem ảnh gốc và bắt đầu xử lý thay vì gạt bỏ (% trên tổng số lời nhắc đã gửi).

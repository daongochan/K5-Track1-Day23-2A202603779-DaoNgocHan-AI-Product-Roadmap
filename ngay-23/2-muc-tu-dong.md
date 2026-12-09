# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Lọc bỏ qua ảnh nhạy cảm (mật khẩu, OTP, số tài khoản) rồi đọc ảnh vừa chụp để soạn thẻ gợi ý việc (tên việc, người giao, hạn chót, căn cứ độ tự tin và cảnh báo link bị cắt); không tự lưu hay tự đặt nhắc | Đọc, sửa nếu sai và quyết định bấm Duyệt hoặc Bỏ qua trên mọi thẻ gợi ý; QA nội bộ rà soát mẫu log ẩn danh giai đoạn thử nghiệm | Không cần: điểm xuất phát | Dữ liệu: 3 kịch bản mẫu Day 19 và khởi tạo bộ đề 200 ảnh ẩn danh. Hạ tầng: nhật ký lượt gợi ý và nút hoàn tác 5 giây. Tuân thủ: gắn nhãn báo người dùng đang tương tác với AI (Luật AI Điều 11), bộ lọc on-device chặn mật khẩu/OTP/STK và xin đồng ý xử lý ảnh. Con người: hướng dẫn người dùng duyệt từng thẻ và phân công QA trực log | 100% | Người dùng cuối duyệt từng thẻ; QA sản phẩm đối soát toàn bộ lượt kiểm thử ẩn danh giai đoạn đầu |
| Mức 1 · Hỗ trợ có duyệt | Tự động tạo nhắc nháp cho nhóm ảnh có ngày giờ rõ ràng và độ tự tin cao (lịch thi, lịch họp); đẩy ảnh hạn tương đối mơ hồ, biên lai chuyển khoản hoặc độ tự tin thấp sang hàng chờ duyệt riêng | Duyệt toàn bộ ca AI không chắc (biên lai, hạn mơ hồ) và duyệt kiểm tra mẫu 20% ca tự động kèm ca lỗi bẫy cài sẵn để chống bấm Duyệt theo quán tính | 0 lỗi trích xuất ảnh nhạy cảm trên ≥ 500 ca kiểm thử (chứng minh lỗi thật < 0,6% theo quy tắc 3 ÷ 500); tỷ lệ thẻ gợi ý phải sửa < 15% trên ≥ 500 ca và tỷ lệ bắt đúng ca lỗi bẫy ≥ 90%; trưởng nhóm sản phẩm xác nhận kèm ngày và phiên bản bộ đề (có đường lùi về Mức 0) | Dữ liệu: bộ đề chuẩn ≥ 200 ca ẩn danh có 2 người chấm khớp ≥ 90% và quyền dùng log ẩn danh. Hạ tầng: hàng chờ riêng cho thẻ độ tự tin thấp, cơ chế cài sẵn 5% ca lỗi bẫy và bảng theo dõi tỷ lệ sửa. Tuân thủ: hoàn tất hồ sơ phân loại rủi ro theo Luật AI (Điều 9) và công tắc rút quyền/xoá dữ liệu trích xuất. Con người: QA duyệt mẫu 20% và người có thẩm quyền tắt về Mức 0 | 30% | Người dùng cuối duyệt các ca độ tự tin thấp; QA sản phẩm kiểm mẫu 20% ca ẩn danh và chấm ca bẫy |
| Mức 2 · Tự động một phần | Chạy ngầm phân loại 3 nhóm ảnh (giao việc, lịch hẹn, ảnh nhiễu/biên lai đã xong), tự đặt nhắc cho ca độ tự tin cao và gom vào Bản tin việc buổi tối 20:00; đẩy ca mơ hồ sang mục "Cần bạn xác nhận" và giữ vùng mở xem ảnh đã bỏ qua | Chỉ xử lý các ca chuyển sang mục "Cần bạn xác nhận", hoàn tác hoặc chuyển "Đây là việc" nếu cần; QA kiểm tra ngẫu nhiên 5% tổng lượt để phát hiện trôi mô hình | Tỷ lệ phân loại và trích xuất đúng ≥ 97% trên ≥ 500 ca bộ đề mở rộng; 0 lỗi nghiêm trọng (lọt ảnh mật khẩu/OTP/STK hoặc tự tạo nhắc sai trên biên lai đã thanh toán) trên ≥ 1.000 ca (chứng minh lỗi thật < 0,3% theo quy tắc 3 ÷ 1.000); tỷ lệ bỏ sót việc < 2% và tỷ lệ khiếu nại < 1% trên ≥ 500 lượt Mức 1; trưởng nhóm sản phẩm và phụ trách tuân thủ xác nhận (có đường lùi về Mức 1) | Dữ liệu: bộ đề chuẩn ≥ 500 ca phủ đủ biên lai/hạn tương đối và tập giữ kín chống trôi mô hình. Hạ tầng: đường ống gom bản tin 20:00, vùng mở xem ảnh bỏ qua, nút "Hoàn tác tất cả" và cảnh báo khi hoàn tác tăng. Tuân thủ: rà soát định kỳ hồ sơ rủi ro Luật AI (Điều 9), lưu vết quyết định tự động và cam kết không xoá ảnh/không thao tác tài chính. Con người: trực xử lý khiếu nại hàng ngày, kiểm ngẫu nhiên 5% và luyện duy trì kỹ năng phát hiện lỗi cho QA | 10% | Người dùng cuối xử lý ca chuyển lên ở bản tin 20:00; QA sản phẩm kiểm ngẫu nhiên 5% ca ẩn danh |
| Mức 3 · Tự động có giám sát | Tự động tạo, cập nhật giờ nhắc theo bối cảnh rời chỗ làm/về nhà và đồng bộ lịch cho các đầu việc đã cấp quyền trong phạm vi an toàn (không xoá ảnh, không gửi tin, không thao tác tiền hay đọc mật khẩu/OTP) | Không duyệt trước; chỉ xem cảnh báo xung đột lịch/hạn hoặc bấm hoàn tác khi cần; kỹ sư và quản lý sản phẩm theo dõi bảng số liệu và xử lý ngoại lệ | Thử nghiệm đối chứng trên ≥ 1.000 lượt cho thấy tỷ lệ hoàn thành việc trước hạn tăng ≥ 10% so với Mức 2, tỷ lệ khiếu nại < 0,5% và tỷ lệ hoàn tác < 2%; 0 lỗi nghiêm trọng (lộ dữ liệu nhạy cảm, sai lệch lịch hoặc tự thao tác ngoài phạm vi) trên ≥ 3.000 ca (chứng minh lỗi thật < 0,1% theo quy tắc 3 ÷ 3.000); giám đốc sản phẩm và trưởng nhóm kỹ thuật xác nhận (có nút dừng lùi về Mức 2) | Dữ liệu: bộ đề hồi quy ≥ 1.000 ca cập nhật hằng tháng từ ca lỗi đã ẩn danh. Hạ tầng: bảng giám sát thời gian thực (tỷ lệ lỗi, khiếu nại, độ trễ), tích hợp lịch an toàn và nút ngắt khẩn cấp về Mức 2. Tuân thủ: kiểm toán định kỳ 6 tháng về bảo vệ dữ liệu cá nhân và phạm vi quyền hạn AI. Con người: kỹ sư và quản lý sản phẩm trực ngoại lệ kèm quyền dừng hệ thống ngay | 3% | Đội vận hành và kỹ sư trực xử lý ngoại lệ/cảnh báo; người dùng cuối xử lý khi có xung đột lịch |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 120 đ
- Chi phí hạ tầng, công cụ khác mỗi việc: 180 đ
- Số phút mỗi lần duyệt: 1
- Chi phí một giờ của người duyệt: 72.000 đ
- Doanh thu hoặc giá trị mỗi việc: 1.250 đ
- Nguồn các số trên: Ước lượng của nhóm (chưa có file CS9 ở NV0): một "việc" là 1 lượt ảnh chụp màn hình có đầu việc được xử lý và gửi nhắc; chi phí mô hình VLM cỡ nhỏ khoảng 120 đ/việc (đã tính hệ số lọc kèm ~3 ảnh nhiễu/1 ảnh việc); hạ tầng lưu log ẩn danh, hàng chờ và đẩy thông báo khoảng 180 đ/việc; chi phí kiểm soát chất lượng/duyệt mẫu của QA nội bộ là 1 phút/lượt × 72.000 đ/giờ (giả định thao tác duyệt nhanh trên màn hình của người dùng cuối là chi phí ma sát trải nghiệm, không tính vào chi phí lương trực tiếp của đội); doanh thu quy đổi từ gói Pro dự kiến 45.000 đ/tháng chia cho 36 việc/tháng ≈ 1.250 đ/việc. Toàn bộ là ước lượng sơ bộ, sẽ đo lại bằng dữ liệu thật ở Việc 4.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.500 | -20% |
| Mức 1 | 30% | 660 | 47% |
| Mức 2 | 10% | 420 | 66% |
| Mức 3 | 3% | 336 | 73% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ vượt ngưỡng mục tiêu ≥ 60% từ Mức 2 (đạt 66%, chi phí 420 đ/việc) và tối ưu hơn ở Mức 3 (73%, 336 đ/việc). Mức 0 bị lỗ (−20%, 1.500 đ/việc) và Mức 1 mới đạt 47% (660 đ/việc), nên Mức 0–1 phải giữ quy mô thử nghiệm nhỏ và thời gian ngắn chỉ để tích lũy bộ đề và vượt cổng; Mức 2 là đích kinh tế tối thiểu trước khi mở rộng đại trà.

# 5 · Case study 3 — Đánh giá độ chính xác và an toàn của các ứng dụng kiểm tra triệu chứng số (*BMJ Open*, 2020)

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nhóm **8** ứng dụng kiểm tra triệu chứng số thương mại (Ada, Babylon, Buoy, K Health, Mediktor, Symptomate, WebMD, Your.MD) được đánh giá độc lập trong nghiên cứu trên *BMJ Open* [1] |
| 2. Thời gian, địa điểm / bối cảnh | Công bố ngày 16/12/2020 · Thử nghiệm trên các tình huống lâm sàng chuẩn hóa tại Anh/chăm sóc sức khỏe ban đầu nhằm đối chiếu ứng dụng kiểm tra triệu chứng với bác sĩ đa khoa (GPs) [1] |
| 3. AI được dùng để làm gì | Tiếp nhận mô tả triệu chứng của người dùng để gợi ý danh sách chẩn đoán bệnh có khả năng nhất và khuyến nghị mức độ khẩn cấp cần đi khám (triage / urgency advice) [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nguy cơ được phân tích qua thực nghiệm đối chứng: độ chính xác gợi ý chẩn đoán của đa số ứng dụng thấp hơn nhiều so với bác sĩ đa khoa, phạm vi bao phủ bệnh khác nhau đáng kể và một số ứng dụng đưa ra lời khuyên mức độ khẩn cấp chưa đạt chuẩn an toàn [1] |
| 5. Số liệu có nguồn | Đánh giá **8** ứng dụng cùng **7** bác sĩ đa khoa trên **200** tình huống lâm sàng chuẩn hóa (*clinical vignettes*): độ chính xác chẩn đoán top-3 trung bình của bác sĩ đạt **82,1%**, trong khi các ứng dụng chỉ đạt từ **23,5% đến 70,5%** (riêng Babylon đạt **32,0%** với độ phủ gợi ý bệnh **51,5%**); về mức độ an toàn của lời khuyên khẩn cấp, bác sĩ đạt trung bình **97,0%**, Babylon đạt **95,1%**, trong khi K Health đạt **81,3%** và Buoy đạt **80,0%** — *"How accurate are digital symptom assessment apps for suggesting conditions and urgency advice? A clinical vignettes comparison to GPs"*, *BMJ Open*, 16/12/2020 [1] |
| 6. Nguồn | [1] Gilbert S., Mehl A., Baluch A. và cộng sự · "How accurate are digital symptom assessment apps for suggesting conditions and urgency advice? A clinical vignettes comparison to GPs" · *BMJ Open* · 16/12/2020 · https://bmjopen.bmj.com/content/10/12/e040269 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo [1]): trên 200 tình huống chuẩn hóa, không có ứng dụng nào vượt qua bác sĩ đa khoa về độ chính xác gợi ý bệnh (23,5%–70,5% so với 82,1%) và có sự chênh lệch lớn về độ an toàn phân luồng khẩn cấp (một số ứng dụng ở mức 80,0%–81,3% so với 97,0% của bác sĩ). **Nhận định của tôi:** khoảng cách độ chính xác dễ khiến người dùng bình thường đánh giá sai mức độ nghiêm trọng của bệnh hoặc bỏ qua việc đi khám kịp thời nếu giao diện hiển thị kết quả thiếu cảnh báo giới hạn. **Chưa có bằng chứng:** nghiên cứu dùng tình huống mô phỏng (*vignettes*), chưa đo tỷ lệ tai biến hay chậm trễ điều trị thực tế phát sinh trên người bệnh ngoài đời thực khi tự dùng các ứng dụng này. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Thời điểm người bệnh tự nhập triệu chứng tại nhà và nhận danh sách bệnh gợi ý cùng khuyến nghị mức độ khẩn cấp (tự chăm sóc, hẹn khám hay đi cấp cứu) mà chưa có bác sĩ kiểm tra |
| 2. Stakeholder bị ảnh hưởng | Người dùng tự kiểm tra triệu chứng; bác sĩ và cơ sở tiếp nhận cấp cứu (không trực tiếp vận hành app lúc người dùng tra cứu nhưng chịu áp lực xử lý ca muộn hoặc quá tải khám nhầm); đơn vị phát triển ứng dụng |
| 3. Failure mode | **Lời khuyên gây hại (Harmful advice)** và nguy cơ **Tin AI quá mức (Over reliance)** — có căn cứ tại [1]: một số ứng dụng chỉ đạt độ an toàn phân loại khẩn cấp **80,0%–81,3%** (so với **97,0%** của bác sĩ đa khoa) và độ chính xác chẩn đoán top-3 đạt **23,5%–70,5%** (so với **82,1%** của bác sĩ) |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu về thuật toán bên trong của cả 8 ứng dụng thương mại. **Giả thuyết:** lớp **Model** (năng lực suy luận y khoa và phạm vi tri thức bệnh lý còn hạn chế như độ phủ 51,5% của một ứng dụng tại [1]) kết hợp lớp **Giao diện (UX)** nếu không làm nổi bật giới hạn độ tin cậy để ngăn người dùng tin tuyệt đối |
| 5. Harm xảy ra là gì? | **Người dùng bệnh lý:** có nguy cơ tự xử trí sai hoặc đi khám muộn đối với ca bệnh nặng khi nhận chẩn đoán sai hay phân luồng khẩn cấp thấp hơn thực tế (nguy cơ, chưa ghi nhận ca tổn hại thực tế trực tiếp trong thiết kế mô phỏng [1]).<br>**Bác sĩ/cơ sở y tế:** có nguy cơ tiếp nhận bệnh nhân đến viện muộn hơn hoặc phát sinh tâm lý lo âu không cần thiết (nguy cơ).<br>**Đơn vị phát triển:** rủi ro trách nhiệm sản phẩm và tuân thủ quy định thiết bị y tế (nguy cơ). |
| 6. Harm lens | Misinformation · Injury risk (chậm trễ điều trị) |
| 7. Severity | **Trung bình đến Cao (nguy cơ):** [1] cho thấy tỷ lệ phân loại khẩn cấp an toàn của một số ứng dụng chỉ đạt 80,0%–81,3% (so với 97,0% ở bác sĩ), tạo nguy cơ bỏ sót hoặc đánh giá thấp mức độ cấp thiết ở các ca bệnh nặng |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Nghiên cứu [1] đo hiệu năng trên bộ 200 tình huống lâm sàng chuẩn hóa trong môi trường kiểm thử, không thống kê tổng số người dùng thực tế ngoài cộng đồng bị ảnh hưởng, xác suất người dùng làm theo lời khuyên sai hoặc tần suất biến cố xảy ra ngoài đời thực |

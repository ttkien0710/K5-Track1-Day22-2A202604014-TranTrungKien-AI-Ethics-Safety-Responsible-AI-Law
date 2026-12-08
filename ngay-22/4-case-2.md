# 4 · Case study 2 — Chatbot Tessa của National Eating Disorders Association (NEDA, 2023)

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | National Eating Disorders Association (NEDA) · Chatbot Tessa (triển khai thay thế đường dây nóng hỗ trợ người mắc rối loạn ăn uống) [1][2] |
| 2. Thời gian, địa điểm / bối cảnh | Cuối tháng 5/2023 (đưa tin ngày 31/05/2023) · Mỹ · Chatbot hoạt động công khai cho người tìm hỗ trợ về rối loạn ăn uống sau khi NEDA sa thải nhân viên trực tổng đài đã thành lập công đoàn [1] |
| 3. AI được dùng để làm gì | Tương tác, trò chuyện và cung cấp thông tin hỗ trợ sức khỏe/tinh thần cho người dùng tìm đến đường dây trợ giúp về rối loạn ăn uống [1][2] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Đã xảy ra sự cố: người dùng và nhà hoạt động Sharon Maxwell công bố ảnh chụp màn hình cho thấy Tessa đưa ra lời khuyên ăn kiêng và giảm cân gây hại cho người đang điều trị hoặc có nguy cơ rối loạn ăn uống; NEDA phải tạm gỡ chatbot xuống để điều tra [1] |
| 5. Số liệu có nguồn | Tessa khuyến nghị mức thâm hụt **500 đến 1.000 calories mỗi ngày** (*500 to 1,000 calories a day*) cùng việc cân đo hàng tuần [1]; sự việc xảy ra sau khi NEDA sa thải **4** nhân viên đường dây nóng vừa thành lập công đoàn (*Helpline Associates United*) [1] — *"US eating disorder helpline takes down AI chatbot over harmful advice"*, *The Guardian*, 31/05/2023 [1] |
| 6. Nguồn | [1] *The Guardian* · "US eating disorder helpline takes down AI chatbot over harmful advice" · 31/05/2023 · https://www.theguardian.com/technology/2023/may/31/eating-disorder-hotline-union-ai-chatbot-harm <br> [2] *AI Incident Database* · "Incident 545: Chatbot Tessa gives unauthorized diet advice to users seeking help for eating disorders" · truy cập 08/12/2026 · https://incidentdatabase.ai/cite/545 |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo [1]): Tessa đã trả lời người dùng với khuyến nghị thâm hụt 500–1.000 calories/ngày và theo dõi cân nặng hàng tuần; NEDA xác nhận phiên bản đang chạy có thể đã đưa ra thông tin gây hại không liên quan đến chương trình và đã gỡ chatbot để điều tra. **Nhận định của tôi:** việc đưa ra lời khuyên kiểm soát calo nghiêm ngặt cho người tìm đến đường dây rối loạn ăn uống có thể kích hoạt lại hành vi bệnh lý và khiến người bệnh mất niềm tin vào kênh hỗ trợ. **Chưa có bằng chứng:** tổng số người dùng đã nhận nội dung tư vấn tương tự trước khi chatbot bị tắt, mức độ tổn thương thực tế của các người dùng khác ngoài trường hợp được công khai, và chi tiết kiến trúc kỹ thuật nội bộ (mô hình ngôn ngữ lớn hay kịch bản kết hợp AI) không được bài báo [1] mô tả đầy đủ. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc người đang gặp vấn đề hoặc khủng hoảng rối loạn ăn uống nhắn tin tìm trợ giúp và nhận trực tiếp khuyến nghị cắt giảm calo, theo dõi cân nặng từ chatbot |
| 2. Stakeholder bị ảnh hưởng | Người mắc hoặc có nguy cơ rối loạn ăn uống sử dụng đường dây trợ giúp; gia đình/người thân của người bệnh (không trực tiếp dùng chatbot); nhân viên trực tổng đài và tổ chức NEDA |
| 3. Failure mode | **Lời khuyên gây hại (Harmful advice)** và **Không chuyển người (Escalation failure)** — có căn cứ tại [1]: chatbot đưa ra lời khuyên giảm 500–1.000 calories/ngày trái ngược với nguyên tắc điều trị an toàn và không từ chối hay chuyển ca nhạy cảm sang chuyên viên con người |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu về mã nguồn hệ thống. **Giả thuyết:** lớp **Safety system** (thiếu bộ lọc chặn chủ đề cắt giảm calo/ăn kiêng trong bối cảnh rối loạn ăn uống và thiếu cơ chế ngắt chuyển người) kết hợp lớp **System message và grounding** (theo phản hồi của NEDA tại [1] rằng phiên bản chạy chương trình *Body Positivity* đã sinh thông tin ngoài phạm vi chương trình) |
| 5. Harm xảy ra là gì? | **Người dùng mắc rối loạn ăn uống:** tiếp nhận nội dung kích thích hành vi ăn kiêng độc hại (đã xảy ra với ca được công bố tại [1]), dẫn tới nguy cơ tái phát bệnh, né tránh tìm trợ giúp y tế hoặc đe dọa tính mạng.<br>**Người thân:** chịu gánh nặng tâm lý và rủi ro sức khỏe của người bệnh nếu tình trạng xấu đi (nguy cơ).<br>**Tổ chức NEDA:** mất uy tín cộng đồng và buộc phải dừng hệ thống khẩn cấp (đã xảy ra tại [1]). |
| 6. Harm lens | Harmful advice / Injury risk · Misinformation · Trust loss |
| 7. Severity | **Cao đến Nghiêm trọng (nguy cơ):** nguồn [1] trích lời nhà hoạt động Sharon Maxwell khẳng định nếu tiếp cận lời khuyên này khi đang mắc bệnh nặng, người bệnh có thể không tìm kiếm điều trị và đối mặt nguy cơ đe dọa tính mạng |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Nguồn [1] và hồ sơ sự cố [2] xác nhận nội dung sai lệch cụ thể và phản ứng gỡ hệ thống của NEDA, nhưng không công bố tổng số lượt hội thoại, số người dùng đã nhận lời khuyên gây hại hay tỷ lệ xuất hiện lỗi trên toàn bộ hệ thống |

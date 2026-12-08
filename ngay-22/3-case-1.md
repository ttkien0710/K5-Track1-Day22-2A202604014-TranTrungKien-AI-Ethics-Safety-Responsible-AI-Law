# 3 · Case study 1 — Thuật toán dự báo rủi ro quản lý sức khỏe dân số (Obermeyer và cộng sự, *Science* 2019)

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Thuật toán dự báo rủi ro sức khỏe thương mại dùng trong quản lý chăm sóc sức khỏe dân số (được đánh giá trong nghiên cứu của Obermeyer và cộng sự, đăng trên tạp chí *Science*) [1] |
| 2. Thời gian, địa điểm / bối cảnh | Công bố ngày 25/10/2019 · Mỹ · Hệ thống y tế sử dụng thuật toán thương mại để sàng lọc và chọn bệnh nhân có nhu cầu phức tạp vào chương trình quản lý chăm sóc tăng cường [1] |
| 3. AI được dùng để làm gì | Dự báo mức độ rủi ro sức khỏe của bệnh nhân dựa trên dữ liệu y tế nhằm xác định ai đủ điều kiện nhận hỗ trợ chăm sóc y tế bổ sung [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Thuật toán bộc lộ thiên lệch chủng tộc nghiêm trọng (đã xảy ra trong vận hành thực tế): ở cùng một mức điểm rủi ro, bệnh nhân da đen có tình trạng bệnh lý chưa được kiểm soát nặng hơn đáng kể so với bệnh nhân da trắng, nhưng lại bị đánh giá ngang mức nhu cầu do mô hình lấy chi phí y tế làm biến đại diện cho mức độ bệnh tật [1] |
| 5. Số liệu có nguồn | Nếu khắc phục chênh lệch biến đại diện (chuyển từ dự báo chi phí sang nhu cầu bệnh tật), tỷ lệ bệnh nhân da đen được nhận hỗ trợ chăm sóc bổ sung tăng từ **17,7%** lên **46,5%**; mô hình tương tự được dùng trên quy mô ảnh hưởng **hàng triệu bệnh nhân** (*affecting millions of patients*) — *"Dissecting racial bias in an algorithm used to manage the health of populations"*, *Science* (PubMed), 25/10/2019 [1] |
| 6. Nguồn | [1] Obermeyer Z., Powers B., Vogeli C., Mullainathan S. · "Dissecting racial bias in an algorithm used to manage the health of populations" · *Science* (lưu trữ tóm tắt mở trên PubMed, PMID 31649194) · 25/10/2019 · https://pubmed.ncbi.nlm.nih.gov/31649194/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo [1]): ở cùng mức điểm rủi ro, bệnh nhân da đen bệnh nặng hơn bệnh nhân da trắng; nguyên nhân do thuật toán dự báo chi phí y tế thay vì bệnh tật trong khi khả năng tiếp cận chăm sóc không đồng đều làm chi phí chi cho bệnh nhân da đen thấp hơn; sửa lỗi biến đại diện làm tỷ lệ bệnh nhân da đen được hỗ trợ tăng từ 17,7% lên 46,5%. **Nhận định của tôi:** khi đội ngũ y tế và nhà quản lý dựa vào danh sách xếp hạng của thuật toán mà không kiểm tra phân bổ theo nhóm dân số, bệnh nhân da đen có thể bị bỏ sót dù tình trạng bệnh tiến triển nặng. **Chưa có bằng chứng:** bản tóm tắt mở [1] không nêu tên thương mại cụ thể của nhà cung cấp phần mềm, tổng cỡ mẫu chi tiết của bệnh viện tham gia hay thiệt hại sức khỏe cụ thể trên từng hồ sơ bệnh nhân ngoài đời thực. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Thời điểm thuật toán tính điểm rủi ro và lập danh sách bệnh nhân đủ điều kiện vào chương trình quản lý chăm sóc tăng cường trước khi đội ngũ y tế phân bổ nguồn lực |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân da đen cần chăm sóc tăng cường (không trực tiếp vận hành công cụ); bác sĩ và điều phối viên chăm sóc; hệ thống y tế và đơn vị cung cấp thuật toán |
| 3. Failure mode | **Thiên lệch (Bias / fairness)** — có căn cứ tại [1]: thuật toán dùng biến đại diện (chi phí y tế) phản ánh bất bình đẳng tiếp cận chăm sóc sẵn có, làm sai lệch kết quả xếp hạng giữa nhóm bệnh nhân da đen và da trắng |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu về kiến trúc nội bộ từ bản tóm tắt [1]. **Giả thuyết:** lớp **Model** (cụ thể là hàm mục tiêu và dữ liệu huấn luyện), vì [1] xác định rõ nguyên nhân đến từ việc thiết kế mô hình dự báo biến chi phí y tế làm đại diện cho mức độ bệnh tật |
| 5. Harm xảy ra là gì? | **Bệnh nhân da đen:** bị đánh giá thấp mức độ ưu tiên trong hệ thống phân bổ hiện hành (đã xảy ra trong dữ liệu vận hành theo [1]), dẫn đến mất cơ hội nhận chăm sóc tăng cường (tỷ lệ chỉ đạt 17,7% thay vì 46,5%) và có nguy cơ bệnh nền diễn tiến nặng hơn.<br>**Bác sĩ/điều phối viên:** phân bổ nguồn lực sai đối tượng cần ưu tiên nhất mà không nhận ra (nguy cơ).<br>**Hệ thống y tế/đơn vị phát triển:** suy giảm công bằng điều trị và rủi ro pháp lý, uy tín (nguy cơ). |
| 6. Harm lens | Opportunity loss (mất cơ hội tiếp cận chăm sóc) · Equity / unfairness · Health risk |
| 7. Severity | **Cao:** [1] chỉ ra ở cùng mức điểm rủi ro, bệnh nhân da đen có biểu hiện bệnh chưa được kiểm soát nặng hơn rõ rệt và tỷ lệ được đưa vào nhóm chăm sóc tăng cường bị thu hẹp hơn một nửa (17,7% so với 46,5%) |
| 8. Scale | **Rộng (quy mô ngành hàng triệu bệnh nhân theo [1]):** [1] nêu thuật toán tương tự ảnh hưởng tới hàng triệu bệnh nhân (*affecting millions of patients*), trong đó tỷ lệ bệnh nhân da đen được đưa vào chương trình chăm sóc bổ sung chỉ đạt **17,7%** thay vì **46,5%**; chưa công bố tổng số ca cá nhân bị từ chối trong thực tế |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Bản tóm tắt [1] nêu rõ mức độ nghiêm trọng qua khoảng cách 17,7% lên 46,5% và mô tả phạm vi ảnh hưởng ở mức hàng triệu bệnh nhân, nhưng không công bố tổng số bệnh nhân cụ thể bị từ chối chăm sóc ngoài đời thực, xác suất bị bỏ sót theo từng nhóm bệnh hay tần suất lặp lại theo thời gian |

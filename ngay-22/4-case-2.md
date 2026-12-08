# 4 · Case study 2 — Thiên lệch trong thuật toán ưu tiên chăm sóc của Optum

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Optum · phần mềm dự báo chi phí để ưu tiên bệnh nhân cho chương trình quản lý chăm sóc. Bài nghiên cứu không nêu tên nhà cung cấp, nhưng Optum xác nhận phần mềm của họ là đối tượng nghiên cứu trong bản tin AP [1][2]. |
| 2. Thời gian, địa điểm / bối cảnh | Nghiên cứu dữ liệu bệnh nhân của một bệnh viện học thuật lớn tại Hoa Kỳ, giai đoạn 2013–2015; công bố ngày 25/10/2019 [1]. |
| 3. AI được dùng để làm gì | Tạo điểm rủi ro dự báo chi phí chăm sóc tương lai để xác định bệnh nhân có nhu cầu phức tạp và ưu tiên tham gia chương trình hỗ trợ [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Nghiên cứu phát hiện cùng một điểm rủi ro, bệnh nhân da đen có gánh nặng bệnh cao hơn bệnh nhân da trắng. Dùng chi phí chăm sóc làm đại diện cho nhu cầu sức khỏe tạo ra thiên lệch trong khâu ưu tiên [1]. |
| 5. Số liệu có nguồn | Mẫu phân tích chính gồm 6.079 bệnh nhân da đen và 43.539 bệnh nhân da trắng [1]. Ở ngưỡng điểm rủi ro thuộc bách phân vị 97, nhóm tự động được nhận vào chương trình có 17,7% bệnh nhân da đen; mô phỏng loại bỏ thiên lệch cho tỷ lệ 46,5% [1]. Cùng ngưỡng điểm này, bệnh nhân da đen có trung bình 4,8 bệnh mạn tính, so với 3,8 ở bệnh nhân da trắng [1]. |
| 6. Nguồn | [1] Ziad Obermeyer và cộng sự, “Dissecting racial bias in an algorithm used to manage the health of populations”, Science, 25/10/2019, https://pubmed.ncbi.nlm.nih.gov/31649194/ ; bản toàn văn của chính bài nghiên cứu: https://www.ftc.gov/system/files/documents/public_events/1548288/privacycon-2020-ziad_obermeyer.pdf <br> [2] The Associated Press, “Racial bias in health care software aids whites over blacks”, MPR News, 25/10/2019, https://www.mprnews.org/story/2019/10/25/racial-bias-in-health-care-software-aids-whites-over-blacks |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** nguồn ghi nhận thiên lệch theo chủng tộc ở cùng điểm rủi ro và cho kết quả mô phỏng 17,7% so với 46,5% tại ngưỡng nêu trên [1]. **Nhận định của tôi:** nếu danh sách ưu tiên chỉ dựa vào điểm này, người có nhu cầu chăm sóc cao có thể bị bỏ qua. **Chưa có bằng chứng:** bài không nêu danh tính bệnh nhân nào bị từ chối chương trình hay hậu quả sức khỏe của một cá nhân; 46,5% là kết quả mô phỏng, không phải tỷ lệ đã xảy ra sau khi sửa hệ thống [1]. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi điểm rủi ro vượt hoặc không vượt ngưỡng tự động đưa bệnh nhân vào chương trình quản lý chăm sóc, trước lúc nhân viên y tế xem xét nhu cầu thực [1]. |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân da đen có nhu cầu chăm sóc cao, kể cả người không dùng thuật toán; các bệnh nhân khác được xếp ưu tiên; bác sĩ và nhân viên điều phối chăm sóc; hệ thống y tế. |
| 3. Failure mode | Thiên lệch (bias / fairness). Căn cứ: ở cùng điểm rủi ro, bệnh nhân da đen bệnh nặng hơn; mô hình dùng chi phí chăm sóc làm mục tiêu dự báo thay cho nhu cầu sức khỏe [1]. |
| 4. Layer bắt đầu lỗi | **Model / định nghĩa mục tiêu dự báo**, có căn cứ từ [1]: thuật toán được huấn luyện để dự báo chi phí, một đại diện không tương đương với mức bệnh. Chi tiết kiến trúc, tham số và giao diện không được nguồn công bố; không quy lỗi cụ thể cho các phần đó. |
| 5. Harm xảy ra là gì? | **Đã quan sát:** điểm rủi ro thể hiện nhu cầu chăm sóc không đồng đều giữa bệnh nhân da đen và da trắng [1]. **Nguy cơ với bệnh nhân da đen:** mất cơ hội được tự động ưu tiên dù bệnh nặng hơn; **nguy cơ với các bệnh nhân khác:** phân bổ nguồn lực không khớp nhu cầu; **nguy cơ với nhân viên điều phối:** ra quyết định từ danh sách đã lệch; **nguy cơ với hệ thống y tế:** duy trì bất bình đẳng chăm sóc. Nguồn không xác nhận tổn hại lâm sàng của từng người do thuật toán. |
| 6. Harm lens | Opportunity loss (mất cơ hội tiếp cận chăm sóc) · dignity loss (bất bình đẳng đối xử). |
| 7. Severity | Cao ở mức **nguy cơ mất cơ hội chăm sóc**: nguồn chứng minh tại cùng điểm rủi ro, nhóm bệnh nhân da đen có gánh nặng bệnh cao hơn và tỷ lệ được tự động ưu tiên thấp hơn so với kịch bản mô phỏng đã sửa thiên lệch [1]. Không khẳng định đã có thương tích cụ thể. |
| 8. Scale | Phạm vi được kiểm trong mẫu chính: 6.079 bệnh nhân da đen và 43.539 bệnh nhân da trắng [1]. Đây là cỡ mẫu khảo sát, **không phải** số người được chứng minh đã mất quyền lợi. |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | [1] cho biết cỡ mẫu, khác biệt bệnh mạn tính và kết quả mô phỏng ở ngưỡng ưu tiên; điều này đủ để xác nhận thiên lệch và phạm vi nghiên cứu. Bài không cho tỷ lệ một bệnh nhân cụ thể mất chăm sóc do thuật toán, cũng không cho số lần tổn hại xảy ra theo đơn vị thời gian, nên không chấm Probability và Frequency. |

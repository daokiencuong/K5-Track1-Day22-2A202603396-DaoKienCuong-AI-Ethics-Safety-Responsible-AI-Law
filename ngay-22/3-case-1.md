# 3 · Case study 1 — Đánh giá độc lập Epic Sepsis Model tại Michigan Medicine

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Epic Systems · Epic Sepsis Model (ESM), được nhóm Michigan Medicine đánh giá độc lập. |
| 2. Thời gian, địa điểm / bối cảnh | Michigan Medicine, Ann Arbor, Hoa Kỳ. Nghiên cứu hồi cứu các lượt nhập viện từ 06/12/2018 đến 20/10/2019; công bố trực tuyến 21/06/2021 [1]. |
| 3. AI được dùng để làm gì | Dự đoán nguy cơ khởi phát nhiễm khuẩn huyết ở bệnh nhân nội trú để hỗ trợ nhận diện ca cần bác sĩ đánh giá. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Khi áp dụng ngưỡng điểm cảnh báo trong phân tích hồi cứu, mô hình bỏ sót nhiều ca nhiễm khuẩn huyết và tạo nhiều cảnh báo, cho thấy nguy cơ bỏ sót bệnh và quá tải cảnh báo. Nghiên cứu không chứng minh những cảnh báo giả định này đã trực tiếp gây hại cho bệnh nhân [1]. |
| 5. Số liệu có nguồn | 38.455 lượt nhập viện của 27.697 bệnh nhân trong đoàn hệ nghiên cứu [1]. Có 2.552 lượt nhiễm khuẩn huyết; với ngưỡng điểm từ 6, mô hình không nhận diện 1.709 lượt, tương đương 67% số lượt nhiễm khuẩn huyết [1]. Ngưỡng này tạo cảnh báo giả định cho 6.971 trong 38.455 lượt nhập viện, tương đương 18% [1]. |
| 6. Nguồn | [1] Andrew Wong và cộng sự, “External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients”, JAMA Internal Medicine, công bố trực tuyến 21/06/2021, https://pubmed.ncbi.nlm.nih.gov/34152373/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** trong đoàn hệ hồi cứu, mô hình bỏ sót 1.709 trong 2.552 lượt nhiễm khuẩn huyết ở ngưỡng nghiên cứu [1]. **Nhận định của tôi:** nếu một cơ sở dùng điểm này như bộ lọc duy nhất, bệnh nhân có thể được nhận diện chậm; nhiều cảnh báo cũng có thể gây mệt mỏi cảnh báo. **Chưa có bằng chứng:** nghiên cứu này không xác nhận ca bệnh cụ thể nào bị điều trị chậm hay bị hại do cảnh báo của ESM; các cảnh báo được mô phỏng trong phân tích, không phát thực tế trong giai đoạn khảo sát [1]. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi điểm ESM dưới ngưỡng cảnh báo tại thời điểm bệnh nhân nội trú đang diễn tiến nhiễm khuẩn huyết, trước khi nhân viên y tế quyết định cần kiểm tra thêm hay không. |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân nội trú, kể cả người không biết mình được chấm điểm; người thân; bác sĩ và điều dưỡng trực; cơ sở y tế. |
| 3. Failure mode | Không chuyển người (escalation failure) **trong kịch bản cảnh báo được khảo sát**: mô hình không kích hoạt cảnh báo ở 1.709 lượt đã có nhiễm khuẩn huyết tại ngưỡng điểm nghiên cứu [1]. Đây là lỗi của cảnh báo giả định trong phân tích hồi cứu, không phải bằng chứng bệnh nhân đã bị bỏ qua trong vận hành thực tế. |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu để xác định nguyên nhân kỹ thuật. **Giả thuyết: Model**, vì độ phân biệt của mô hình trong đánh giá độc lập thấp; **giả thuyết: Giao diện (UX)** nếu cảnh báo thiếu ngữ cảnh và gây quá tải. Nguồn đo hiệu năng, không xác định được chính xác lỗi bắt đầu ở lớp nào [1]. |
| 5. Harm xảy ra là gì? | **Đã quan sát trong nghiên cứu:** mô hình bỏ sót ca theo tiêu chuẩn nghiên cứu và tạo nhiều cảnh báo giả định [1]. **Nguy cơ với bệnh nhân:** nhận diện và điều trị chậm nếu phụ thuộc điểm AI; **nguy cơ với người thân:** chịu hậu quả khi chăm sóc chậm; **nguy cơ với bác sĩ, điều dưỡng:** quá tải hoặc mất chú ý vì cảnh báo; **nguy cơ với cơ sở y tế:** chất lượng chăm sóc giảm. Nghiên cứu không xác nhận các hậu quả lâm sàng này đã xảy ra do mô hình. |
| 6. Harm lens | Injury (nguy cơ tổn hại sức khỏe) · workload burden (nguy cơ tăng gánh nặng cảnh báo cho nhân viên y tế). |
| 7. Severity | Cao **nếu** ca nhiễm khuẩn huyết bị nhận diện chậm; đây là đánh giá về mức độ nguy cơ lâm sàng, dựa trên việc mô hình bỏ sót 1.709 lượt có nhiễm khuẩn huyết trong đoàn hệ [1], không phải bằng chứng đã có thương tích do AI. |
| 8. Scale | Trong đoàn hệ nghiên cứu, 1.709 trong 2.552 lượt nhiễm khuẩn huyết không được mô hình nhận diện ở ngưỡng khảo sát [1]. Đây là số lượt dự đoán sai, **không phải** số bệnh nhân đã bị hại. |
| 9. Probability | Tỷ lệ bỏ sót có điều kiện trong đoàn hệ là 67% trong các lượt **đã có** nhiễm khuẩn huyết ở ngưỡng điểm khảo sát [1]; không suy rộng thành xác suất bệnh nhân bất kỳ bị hại. |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | [1] cho biết số ca bỏ sót, mẫu nghiên cứu và ngưỡng cảnh báo, nên có thể mô tả phạm vi và tỷ lệ bỏ sót trong đoàn hệ. Nghiên cứu hồi cứu không phát cảnh báo thật trong giai đoạn khảo sát; thiếu số lần lỗi gây tác động lâm sàng theo thời gian, nên chưa đánh giá được tần suất tổn hại. |

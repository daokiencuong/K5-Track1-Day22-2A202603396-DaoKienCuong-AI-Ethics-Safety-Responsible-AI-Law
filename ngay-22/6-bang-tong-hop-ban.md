# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Không có số bàn (cùng bàn, lớp K5 Track 1)
- Thành viên và ngành: Đào Kiên Cường — Y tế; Hải Anh — HR / tuyển dụng; Lê Quang Huy (2A202603470) — Content creator.

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế (Đào Kiên Cường) | Cao: nguy cơ bỏ sót bệnh và mất cơ hội nhận chăm sóc | Nguy cơ tổn hại sức khỏe; mất cơ hội tiếp cận chăm sóc | Epic: model hoặc giao diện là giả thuyết; thuật toán ưu tiên: mục tiêu dự báo chi phí thay cho nhu cầu sức khỏe có căn cứ từ nguồn | Bác sĩ hoặc điều dưỡng kiểm kết quả cùng dữ liệu lâm sàng trước quyết định điều trị; nhân viên điều phối rà ca sát ngưỡng trước khi chốt danh sách ưu tiên |
| HR / tuyển dụng (Hải Anh) | Cao: lọc hồ sơ tác động trực tiếp tới cơ hội việc làm | Opportunity loss; dignity loss | Giao diện (UX) và system message / grounding là **giả thuyết** trong case của Hải Anh; nguồn không công bố kiến trúc ATS | Chuyên viên tuyển dụng xem lại hồ sơ bị loại trước khi chốt quyết định, nhất là ca định dạng khác chuẩn hoặc có khoảng trống việc làm |
| Content creator (Lê Quang Huy) | Cao: ảnh, video và giọng nói do AI tạo có thể lan truyền rộng, ảnh hưởng danh dự, quyền hình ảnh, an toàn và sinh kế; người bị ảnh hưởng có thể không biết kịp để phản đối | Dignity loss và opportunity loss trong case Stable Bias; privacy loss và dignity loss trong case kiểm toán LAION-5B | Stable Bias: **giả thuyết** ở model và dữ liệu huấn luyện; kiểm toán LAION-5B: dữ liệu huấn luyện có liên kết tới nội dung bị nghi là bất hợp pháp, còn điểm yếu của safety system là **giả thuyết** | Đội an toàn dữ liệu rà soát tập dữ liệu trước huấn luyện và có quyền tạm gỡ khi có sự cố; nhà sáng tạo hoặc biên tập viên kiểm độ chính xác, định kiến, bản quyền và gắn nhãn AI trước khi đăng |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả ba ngành đều cao nhưng khác loại hậu quả: Y tế có nguy cơ ảnh hưởng trực tiếp tới sức khỏe; Content creator có thể gây tổn hại danh dự và riêng tư trên quy mô rộng; HR ảnh hưởng cơ hội việc làm. | Đánh giá Epic Sepsis Model (Đào Kiên Cường — Y tế); kiểm toán LAION-5B (Lê Quang Huy — Content creator); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR) |
| Harm nào hay lặp lại? | Mất cơ hội xuất hiện ở cả ba ngành: cơ hội nhận chăm sóc, cơ hội việc làm và cơ hội được thể hiện công bằng trong hình ảnh nghề nghiệp. Tổn hại phẩm giá cũng xuất hiện ở HR và Content creator. | Thuật toán ưu tiên chăm sóc của Optum (Đào Kiên Cường — Y tế); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR); Stable Bias (Lê Quang Huy — Content creator) |
| Layer nào hay bắt đầu lỗi? | Model hoặc dữ liệu đầu vào là điểm cần kiểm tra lặp lại: mục tiêu dự báo chi phí ở case Y tế có căn cứ trong nguồn, dữ liệu huấn luyện có vấn đề ở case LAION-5B có căn cứ trong kiểm toán. Layer model trong Stable Bias và layer UX/grounding của HR vẫn là giả thuyết; chưa đủ căn cứ để kết luận một layer chung cho mọi case. | Thuật toán ưu tiên chăm sóc của Optum (Đào Kiên Cường — Y tế); kiểm toán LAION-5B và Stable Bias (Lê Quang Huy — Content creator); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần bác sĩ kiểm trước quyết định chăm sóc vì hậu quả sức khỏe có thể khó đảo ngược. Content creator cần rà dữ liệu trước huấn luyện và kiểm nội dung trước đăng vì nội dung có thể lan rộng; HR cần người xem lại hồ sơ bị AI loại. | Đánh giá Epic Sepsis Model (Đào Kiên Cường — Y tế); kiểm toán LAION-5B và Stable Bias (Lê Quang Huy — Content creator); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR) |

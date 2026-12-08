# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Không có số bàn (cùng bàn, lớp K5 Track 1)
- Thành viên và ngành: Đào Kiên Cường — Y tế; Hải Anh — HR / tuyển dụng.

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế (Đào Kiên Cường) | Cao: nguy cơ bỏ sót bệnh và mất cơ hội nhận chăm sóc | Nguy cơ tổn hại sức khỏe; mất cơ hội tiếp cận chăm sóc | Epic: model hoặc giao diện là giả thuyết; thuật toán ưu tiên: mục tiêu dự báo chi phí thay cho nhu cầu sức khỏe có căn cứ từ nguồn | Bác sĩ hoặc điều dưỡng kiểm kết quả cùng dữ liệu lâm sàng trước quyết định điều trị; nhân viên điều phối rà ca sát ngưỡng trước khi chốt danh sách ưu tiên |
| HR / tuyển dụng (Hải Anh) | Cao: lọc hồ sơ tác động trực tiếp tới cơ hội việc làm | Opportunity loss; dignity loss | Giao diện (UX) và system message / grounding là **giả thuyết** trong case của Hải Anh; nguồn không công bố kiến trúc ATS | Chuyên viên tuyển dụng xem lại hồ sơ bị loại trước khi chốt quyết định, nhất là ca định dạng khác chuẩn hoặc có khoảng trống việc làm |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Y tế có hậu quả tiềm tàng nặng hơn vì bỏ sót bệnh có thể ảnh hưởng sức khỏe; HR cũng high stakes vì ảnh hưởng cơ hội việc làm. | Đánh giá Epic Sepsis Model (Đào Kiên Cường — Y tế); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR) |
| Harm nào hay lặp lại? | Mất cơ hội tiếp cận một nguồn lực quan trọng: chương trình chăm sóc ở Y tế và vòng phỏng vấn ở HR. | Thuật toán ưu tiên chăm sóc của Optum (Đào Kiên Cường — Y tế); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR) |
| Layer nào hay bắt đầu lỗi? | Chưa thấy một layer bắt đầu lỗi chung được chứng minh ở cả hai ngành. Nghiên cứu Y tế chỉ ra vấn đề ở mục tiêu dự báo của model; phân tích HR mới nêu giả thuyết về giao diện và quy tắc lọc. | Thuật toán ưu tiên chăm sóc của Optum (Đào Kiên Cường — Y tế); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR, layer giả thuyết) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần kiểm soát chặt hơn tại điểm sàng lọc và điều trị vì bỏ sót ca bệnh có thể khó đảo ngược; HR cũng cần người xem lại hồ sơ bị lọc trước khi từ chối. | Đánh giá Epic Sepsis Model (Đào Kiên Cường — Y tế); ATS/AI lọc CV “chặn cửa” (Hải Anh — HR) |

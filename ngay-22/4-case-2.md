# 4 · Case study 2 — Thuật toán chuẩn hóa điểm A-level ở England năm 2020

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Ofqual và các hội đồng thi · phương pháp chuẩn hóa điểm A-level (calculated grades). Đây là thuật toán thống kê, không phải AI tạo sinh. |
| 2. Thời gian, địa điểm / bối cảnh | England, kỳ thi mùa hè 2020 bị hủy vì COVID-19. Điểm tính toán được công bố ngày 13/08; ngày 17/08 học sinh được cấp điểm cuối cùng là mức cao hơn giữa điểm tính toán và điểm giáo viên đề xuất. [1] |
| 3. AI được dùng để làm gì | Chuẩn hóa điểm giáo viên đề xuất dựa trên thứ hạng học sinh, thành tích lịch sử của trường và kết quả học tập trước đó của học sinh. [1] |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Điểm tính toán thấp hơn điểm giáo viên đề xuất ở 39% số môn/entries A-level. Kết quả gây lo ngại về độ tin cậy; cuối cùng điểm được điều chỉnh theo nguyên tắc lấy mức cao hơn. Chênh lệch này không chứng minh điểm nào đúng hơn cho từng học sinh. [1] |
| 5. Số liệu có nguồn | 39% entries có điểm giáo viên đề xuất cao hơn điểm tính toán; 10,3% thí sinh có tổng điểm tính toán thấp hơn điểm giáo viên đề xuất ít nhất 3 bậc; 68% thí sinh được tăng ít nhất một môn trong điểm cuối cùng. [1] |
| 6. Nguồn | [1] Philip Noden và cộng sự · “Grading gaps in summer 2020: who was affected by differences between centre assessment grades and calculated grades?” · Ofqual / GOV.UK · cập nhật 02/08/2021 · https://www.gov.uk/government/publications/evaluation-of-centre-assessment-grades-and-grading-gaps-in-summer-2020/grading-gaps-in-summer-2020-who-was-affected-by-differences-between-centre-assessment-grades-and-calculated-grades |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Phương pháp tính dùng dữ liệu trường và thứ hạng; các tỷ lệ ở mục 5; điểm cuối cùng được cấp lại theo mức cao hơn. **Nhận định của tôi:** Việc nhận điểm thấp hơn ban đầu có thể gây lo lắng và làm kế hoạch học tiếp bất định trong thời gian chờ sửa. **Chưa có bằng chứng:** Điểm nào từng thí sinh sẽ đạt nếu thi thật, và có trường hợp cụ thể nào bị mất cơ hội nhập học hay không. [1] |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Học sinh nhận điểm tính toán ngày 13/08, trước khi điểm được điều chỉnh ngày 17/08. |
| 2. Stakeholder bị ảnh hưởng | Học sinh dự thi; giáo viên và trường; Ofqual và các hội đồng thi. |
| 3. Failure mode | **Bias/fairness — nguy cơ cần xem xét:** điểm bị điều chỉnh theo thứ hạng và thành tích lịch sử trường; 39% entries thấp hơn đánh giá của giáo viên. Chênh lệch này tự nó chưa chứng minh có thiên lệch hoặc điểm nào sai. [1] |
| 4. Layer bắt đầu lỗi | Phương pháp tính/model chuẩn hóa; nguồn cho biết kết quả phụ thuộc vào thứ hạng, thành tích lịch sử của trường và kết quả học tập trước đó. [1] |
| 5. Harm xảy ra là gì? | **Học sinh:** đã xảy ra việc nhận điểm tính toán thấp hơn điểm giáo viên đề xuất; nguồn cho rằng nhiều học sinh có thể đã bị căng thẳng (“may have experienced distress”), còn mất chỗ học đại học là nguy cơ chưa được xác nhận. **Giáo viên và trường:** đã xảy ra việc điểm đề xuất bị phương pháp chuẩn hóa hạ xuống; mất niềm tin vào quy trình chấm là nguy cơ. **Ofqual và các hội đồng thi:** đã xảy ra việc phải đổi cách cấp điểm cuối cùng ngày 17/08; tổn hại uy tín là nguy cơ. [1] |
| 6. Harm lens | Mất cơ hội học tập (nguy cơ) · căng thẳng tâm lý · bất công |
| 7. Severity | Trung bình: nguồn viết “a large number of A level students may have experienced distress arising from differences between CAGs and calculated grades in summer 2020”; hậu quả lâu dài chưa đo được vì điểm cuối cùng được cấp lại theo mức cao hơn. [1] |
| 8. Scale | 39% entries có điểm giáo viên cao hơn điểm tính; 10,3% thí sinh có chênh ít nhất 3 bậc tổng cộng. Đây là số liệu của cohort năm 2020. [1] |
| 9. Probability | Chưa đủ dữ liệu để đánh giá xác suất cho từng học sinh; 39% là tỷ lệ entries có chênh lệch, không phải xác suất cá nhân. [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. Nguồn chỉ xét kỳ hè 2020, không cho biết tần suất lặp lại qua nhiều năm. [1] |
| 11. Vì sao? | Severity dựa trên câu nguồn nói về khả năng học sinh bị căng thẳng, Scale dựa trên các tỷ lệ chênh lệch đo được [1]. Probability và Frequency thiếu dữ liệu: nguồn không đưa xác suất cho từng cá nhân, chỉ xét kỳ hè 2020, không xác định điểm đúng cho từng người hay ảnh hưởng nhập học cụ thể. [1] |

# 3 · Case study 1 — Vanderbilt tắt tính năng AI Detection của Turnitin

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Vanderbilt University · tính năng AI writing detection của Turnitin |
| 2. Thời gian, địa điểm / bối cảnh | Turnitin giới thiệu tính năng vào tháng 4/2023. Vanderbilt dùng thử và đánh giá trong vài tháng, rồi thông báo tắt tính năng vào ngày 16/08/2023. |
| 3. AI được dùng để làm gì | Phân tích bài nộp để ước tính phần nội dung có thể do AI tạo ra. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Vanderbilt lo ngại về độ tin cậy, cách công cụ hoạt động thiếu minh bạch và vấn đề riêng tư; trường quyết định tắt công cụ. Vanderbilt ước tính khoảng 750 bài có thể bị gắn nhãn sai nếu áp dụng tỷ lệ false positive Turnitin công bố cho 75.000 bài đã nộp năm 2022. Đây là ước tính giả định, không phải số bài thực tế đã bị gắn nhãn sai. [1] |
| 5. Số liệu có nguồn | Turnitin công bố tỷ lệ false positive 1%. Vanderbilt nhận 75.000 bài qua Turnitin trong năm 2022 và ước tính khoảng 750 bài có thể bị gắn nhãn sai nếu công cụ được áp dụng. Ước tính 750 là giả định, không phải số ca đã xác nhận. [1] |
| 6. Nguồn | [1] “Guidance on AI Detection and Why We’re Disabling Turnitin’s AI Detector” · Vanderbilt University · 16/08/2023 · https://www.vanderbilt.edu/brightspace/2023/08/16/guidance-on-ai-detection-and-why-were-disabling-turnitins-ai-detector/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Vanderbilt thông báo tắt detector sau vài tháng thử nghiệm; trường nêu 75.000 bài năm 2022 và dẫn tỷ lệ false positive 1% do Turnitin công bố. **Nhận định của tôi:** Nếu giáo viên xem nhãn “AI viết” như bằng chứng chắc chắn, học sinh có thể bị nghi oan, phải giải trình hoặc bị ảnh hưởng điểm. Đây là nguy cơ tôi suy ra, không phải hậu quả mà bài Vanderbilt xác nhận đã xảy ra. **Chưa có bằng chứng:** Bài Vanderbilt không cho biết có bao nhiêu học sinh thực sự bị gắn cờ sai hay bị phạt. [1] |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Giáo viên xem kết quả detector của bài nộp và cân nhắc dùng kết quả đó khi đánh giá hoặc xử lý học sinh. |
| 2. Stakeholder bị ảnh hưởng | Học sinh có bài bị gắn cờ; giáo viên phải xem xét kết quả; Vanderbilt vận hành công cụ trong môi trường học tập. |
| 3. Failure mode | **Over reliance (nguy cơ):** coi nhãn detector là kết luận thay vì tín hiệu cần kiểm tra. Vanderbilt cho rằng công cụ không hiệu quả/đáng tin để dùng đánh giá bài; nguồn không xác nhận trường đã kết luận hay kỷ luật học sinh chỉ dựa vào detector. [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: model/phương pháp phát hiện có thể phân loại nhầm; Vanderbilt nói Turnitin chưa giải thích chi tiết cách detector xác định bài do AI viết. [1] |
| 5. Harm xảy ra là gì? | **Đều là nguy cơ, nguồn không xác nhận đã xảy ra.** **Học sinh:** có thể bị nghi oan, phải giải trình hoặc bị ảnh hưởng điểm nếu nhãn bị tin quá mức; bài nộp được xử lý qua một công ty bên thứ ba nên có lo ngại về riêng tư. **Giáo viên:** có thể tốn công kiểm tra thêm và đánh giá sai nếu dựa vào nhãn. **Vanderbilt:** có thể bị khiếu nại và mất niềm tin của người học nếu dùng một công cụ chưa rõ cách hoạt động. [1] |
| 6. Harm lens | Mất cơ hội học tập · tổn hại danh dự · mất riêng tư |
| 7. Severity | Chưa đủ dữ liệu để đánh giá hậu quả thực tế với học sinh Vanderbilt. |
| 8. Scale | Vanderbilt ước tính khoảng 750 bài có thể bị gắn nhãn sai trong khối lượng 75.000 bài nếu tỷ lệ 1% được áp dụng; đây không phải số ca đã xác nhận. [1] |
| 9. Probability | Turnitin công bố tỷ lệ false positive 1%, theo bài của Vanderbilt. Đây là số liệu do nhà cung cấp công bố, không phải kết quả kiểm định độc lập được bài viết trình bày. [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá tần suất theo thời gian. |
| 11. Vì sao? | Nguồn nêu tỷ lệ do Turnitin công bố và quy mô bài nộp để ước tính rủi ro tiềm tàng. Nguồn không cung cấp số bài thực tế bị gắn cờ sai, hậu quả học tập hay tần suất xảy ra. [1] |

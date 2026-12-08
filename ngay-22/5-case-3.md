# 5 · Case study 3 (nếu có) — Nghiên cứu Stanford về GPT detectors

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nhóm nghiên cứu Stanford đánh giá 7 công cụ GPT detector công khai; nghiên cứu không kết luận riêng về Turnitin. |
| 2. Thời gian, địa điểm / bối cảnh | Nghiên cứu năm 2023 so sánh 91 bài TOEFL do người học tiếng Anh viết với 88 bài của học sinh lớp 8 ở Mỹ. |
| 3. AI được dùng để làm gì | Các detector ước tính liệu văn bản do AI hay con người viết. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Detector gắn nhãn AI cho nhiều bài do người học tiếng Anh viết; nghiên cứu cảnh báo điều này có thể gây bất công nếu dùng trong đánh giá học tập. [1][2] |
| 5. Số liệu có nguồn | Trong 91 bài TOEFL, 89 bài (97,80%) bị ít nhất một trong 7 detector gắn nhãn AI; 18 bài (19,78%) bị cả 7 detector cùng gắn nhãn; tỷ lệ false positive trung bình là 61,22%. Đây là kết quả trên bộ mẫu nghiên cứu, không phải tỷ lệ của mọi học sinh. [1] |
| 6. Nguồn | [1] Weixin Liang và cộng sự · “GPT detectors are biased against non-native English writers” · arXiv · nộp 06/04/2023, bản cập nhật 10/07/2023 · https://arxiv.org/abs/2304.02819 · toàn văn có các số liệu: https://arxiv.org/html/2304.02819v3 <br> [2] Andrew Myers · “AI-Detectors Biased Against Non-Native English Writers” · Stanford HAI · 15/05/2023 · https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Kết quả thử nghiệm trên 91 bài và 7 công cụ. **Nhận định của tôi:** Nếu giáo viên dùng nhãn detector làm bằng chứng gian lận, học sinh có thể bị nghi oan hoặc phải giải trình. **Chưa có bằng chứng:** Nghiên cứu không ghi nhận học sinh nào thực tế bị phạt, và kết quả không thể gán riêng cho Turnitin. [1][2] |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Giáo viên xem nhãn detector cho bài luận của học sinh và cân nhắc dùng nó khi chấm điểm hoặc xử lý nghi ngờ gian lận. |
| 2. Stakeholder bị ảnh hưởng | Người học tiếng Anh; giáo viên; trường học. |
| 3. Failure mode | **Bias/fairness:** trong bộ thử nghiệm, detector gắn nhãn sai nhiều bài TOEFL của người học tiếng Anh; nghiên cứu so sánh với bài học sinh Mỹ. [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu để xác định cho từng sản phẩm. Giả thuyết: model/cách chấm của detector; nghiên cứu liên hệ lỗi với đặc điểm ngôn ngữ như perplexity, nhưng không công bố kiến trúc từng detector. [1] |
| 5. Harm xảy ra là gì? | **Đều là nguy cơ; nghiên cứu không theo dõi hậu quả thực tế.** **Người học tiếng Anh:** có thể bị nghi gian lận, phải giải trình hoặc bị ảnh hưởng điểm. **Giáo viên:** có thể kết luận sai và tốn công xác minh nếu tin nhãn detector. **Trường học:** có thể bị khiếu nại, mất uy tín và đối xử bất công với người không dùng tiếng Anh bản ngữ. [1][2] |
| 6. Harm lens | Mất cơ hội học tập · tổn hại danh dự · bất công |
| 7. Severity | Trung bình (nguy cơ): Stanford cảnh báo khả năng bị buộc tội hoặc phạt oan; nghiên cứu không đo hậu quả thực tế với học sinh. [2] |
| 8. Scale | 89/91 bài TOEFL trong mẫu bị ít nhất một detector gắn nhãn AI (97,80%); chỉ áp dụng cho mẫu thử nghiệm này. [1] |
| 9. Probability | Tỷ lệ false positive trung bình 61,22% trên 7 detector trong mẫu TOEFL; không nên hiểu là xác suất chung cho mọi học sinh. [1] |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá. Nghiên cứu là một đợt thử nghiệm, không đo tần suất theo thời gian. [1] |
| 11. Vì sao? | Nghiên cứu cung cấp tỷ lệ lỗi trên bộ mẫu cụ thể, nhưng không theo dõi việc dùng detector trong lớp hay kết quả kỷ luật/học tập. [1] |

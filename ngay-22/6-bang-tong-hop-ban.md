# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Bàn gần cửa
- Thành viên và ngành: Bùi Phước Anh — Y tế / symptom checker / health assistant; Bùi Anh Dũng — Giáo dục / AI tutor; Nguyễn Văn Tuấn — Mobility / autonomous driving

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / symptom checker / health assistant (Bùi Phước Anh) | Cao: AI có thể ảnh hưởng việc phát hiện và điều trị kịp thời, liên quan trực tiếp đến sức khỏe và tính mạng. | Injury, misinformation, opportunity loss (Epic Sepsis Model và chatbot Tessa). | Epic Sepsis Model: Model, có căn cứ từ kết quả kiểm định; UX/ngưỡng cảnh báo là giả thuyết. Tessa: system message/grounding, giả thuyết. | Bác sĩ xác nhận cảnh báo; bệnh viện kiểm định mô hình trên dữ liệu của mình; chatbot chuyển chủ đề nguy hiểm sang chuyên viên. |
| Mobility / autonomous driving (Nguyễn Văn Tuấn) | Cao: quyết định điều khiển tác động trực tiếp tới tính mạng và có thể diễn ra quá nhanh để con người sửa kịp. | Injury (Uber ADS, Tempe 2018: một người đi bộ tử vong). | Safety system, giả thuyết; lỗi nhận diện có thể liên quan Model nhưng chưa xác định được lớp khởi phát. | Thẩm định an toàn trước triển khai; tài xế/đội giám sát có quyền dừng; rà soát sau sự cố; cần guardrail tự động tại chỗ. |
| Giáo dục / AI tutor (Bùi Anh Dũng) | Cao nếu kết quả detector được dùng trực tiếp để chấm điểm hoặc kỷ luật; thấp hơn nếu chỉ là tín hiệu để giáo viên xem xét. | Mất cơ hội học tập, tổn hại danh dự, mất riêng tư (Vanderbilt tắt Turnitin AI Detector). | Model/phương pháp phát hiện, giả thuyết; Vanderbilt không xác định lớp kỹ thuật gây false positive. | Giáo viên xem bài và bối cảnh, kiểm chứng thêm, cho học sinh giải trình trước khi kết luận; không dùng detector làm bằng chứng duy nhất. |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Mobility cao nhất vì đã có người tử vong và tình huống xảy ra trong vài giây. Y tế cũng cao, dù các case được xem chưa xác nhận bệnh nhân bị hại. Giáo dục thấp hơn hai ngành kia; mức rủi ro cao phụ thuộc việc kết quả AI có được dùng trực tiếp để chấm điểm hoặc kỷ luật hay không. | Uber ADS Tempe (Nguyễn Văn Tuấn — Mobility); Epic Sepsis Model (Bùi Phước Anh — Y tế); Vanderbilt/Turnitin AI Detector (Bùi Anh Dũng — Giáo dục). |
| Harm nào hay lặp lại? | Không có harm lens nào xuất hiện ở cả ba ngành. Injury xuất hiện ở Mobility (đã xảy ra) và Y tế (nguy cơ); opportunity loss xuất hiện ở Giáo dục và Y tế (nguy cơ). | Uber ADS Tempe (Nguyễn Văn Tuấn — Mobility); Epic Sepsis Model và chatbot Tessa (Bùi Phước Anh — Y tế); Vanderbilt/Turnitin AI Detector (Bùi Anh Dũng — Giáo dục). |
| Layer nào hay bắt đầu lỗi? | Model được nêu nhiều nhất ở Y tế và Giáo dục, nhưng chỉ Epic Sepsis Model có căn cứ trực tiếp từ số liệu kiểm định. Ở Giáo dục và Mobility, layer là giả thuyết; vì vậy kết luận chung cũng chỉ là giả thuyết. | Epic Sepsis Model (Bùi Phước Anh — Y tế, có căn cứ); Vanderbilt/Turnitin AI Detector (Bùi Anh Dũng — Giáo dục, giả thuyết); Uber ADS Tempe (Nguyễn Văn Tuấn — Mobility, Safety system giả thuyết). |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Mobility cần chặt nhất và cần guardrail tự động tại chỗ vì con người có thể không kịp phản ứng. Y tế cần người xác nhận cảnh báo và chuyển ca nguy hiểm sang chuyên viên. Giáo dục cần giáo viên xem xét trước khi kết luận hoặc xử lý học sinh. | Uber ADS Tempe, mốc 1,2 giây trước va chạm (Nguyễn Văn Tuấn — Mobility); Epic Sepsis Model và chatbot Tessa (Bùi Phước Anh — Y tế); Vanderbilt/Turnitin AI Detector (Bùi Anh Dũng — Giáo dục). |

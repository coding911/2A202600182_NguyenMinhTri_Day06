# Individual reflection — Nguyễn Minh Trí (2A202600182)

## 1. Role
ROI Strategist. Phụ trách tính toán mô hình tài chính, dự báo hiệu quả vận hành và xây dựng bộ tiêu chí dừng dự án.

## 2. Đóng góp cụ thể
- Xây dựng bảng giả định dựa trên thực tế vận hành của đội tuyển sinh (tần suất câu hỏi, tỷ lệ câu trùng lặp).
- Tính toán chi phí vận hành chi tiết bao gồm: chi phí Token, retrieval và lưu trữ log.
- Định lượng hóa lợi ích thu được khi dùng sản phẩm.
- Thiết kế bộ chỉ số kill criteria thực tế (kết hợp giữa hiệu năng kỹ thuật và hiệu quả kinh tế).

## 3. SPEC mạnh/yếu
- Mạnh nhất: phần failure modes, nhóm đã xác định được rủi ro "outdated policy" là nguy hiểm nhất và đưa ra giải pháp "Retrieval-first" kết hợp gắn nhãn hiệu lực nguồn rất thực tế.
- Yếu nhất: phần eval metrics, các chỉ số hiện tại mới tập trung vào hiệu năng của mô hình AI mà chưa đo lường giá trị thực tế cho phụ huynh. Có thể thêm các chỉ số quan trọng như mức độ hài lòng của phụ huynh hoặc tỷ lệ phụ huynh phải hỏi lại do AI trả lời chưa rõ ý.

## 4. Đóng góp khác
- Rà soát tính logic giữa phần ROI và phần Canvas để đảm bảo các con số tiết kiệm 18-130 giờ công khớp với pain point quá tải 120 câu hỏi/ngày ban đầu.

## 5. Điều học được
Trước đây nghĩ ROI chỉ là những con số tài chính khô khan. Qua buổi hackathon, nhận ra ROI trong AI Product là một quyết định chiến lược. Nó giúp đội ngũ biết có nên triển khai sản phẩm hay không (dựa trên lợi nhuận ròng trong các trường hợp), khi nào nên tiếp tục đầu tư và khi nào nên dừng lại.

## 6. Nếu làm lại
Sẽ dành thêm thời gian khảo sát sâu hơn về chi phí của một lần trả lời sai. Nếu định lượng được thiệt hại tài chính khi mất một học sinh tiềm năng do tư vấn sai, bảng ROI sẽ có sức thuyết phục mạnh mẽ hơn nhiều đối với Ban giám hiệu hoặc Nhà đầu tư.

## 7. AI giúp gì / AI sai gì
- Giúp: Sử dụng Gemini để gợi ý chi phí ẩn, tra cứu nhanh các benchmark về lương tư vấn viên và chi phí API để làm giả định thực tế hơn.
- Sai/mislead: AI ban đầu gợi ý mô hình tự động hóa 100% để tối ưu ROI cao nhất. Tuy nhiên, sau khi phân tích rủi ro, nhóm nhận ra điều này cực kỳ nguy hiểm cho mảng giáo dục. Bài học: AI luôn ưu tiên tối ưu hóa nhưng con người phải giữ vai trò kiểm soát rủi ro.
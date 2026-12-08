# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc hiểu đề bài và rubric | Tóm tắt yêu cầu từng mục trong README, RUBRIC, docs và cảnh báo các lỗi dễ mất điểm | Đọc đối chiếu trực tiếp với RUBRIC.md và chọn ngành Giáo dục / AI tutor | Khớp hoàn toàn với khung chấm 100 điểm và quyết định tập trung tối đa vào Case 1–2, không làm Case 3 |
| Tìm case và nguồn gốc ngành giáo dục | Gợi ý các case thực tế về rủi ro AI trong giáo dục (nghiên cứu Stanford về 7 GPT detectors và thuật toán điểm A-Level 2020 của Ofqual) kèm nguồn gốc DOI, arXiv và GOV.UK | Tự mở trực tiếp từng đường dẫn nguồn gốc (Patterns/arXiv và báo cáo tạm thời của Ofqual trên GOV.UK) để đọc và đối chiếu từng con số | Xác nhận đúng tên bài, đơn vị đăng, ngày công bố và các số liệu (61,22%, 97,80%, 19,78%, 5,19% ở Case 1; 39,1%, 35,6%, 3,3%, 0,2%, 2,2% ở Case 2); không dùng số liệu không có trong nguồn |
| Rà soát cấu trúc Brief Case, Harm Map và kiểm hình thức | Hỗ trợ soạn thảo khung bảng Markdown theo 7 mục Brief Case, 11 trường Harm Map, tách Đã xác nhận / Nhận định / Chưa có bằng chứng và chạy script kiểm hình thức | Tự rà soát lại nhận định cá nhân, kiểm tra phân biệt "đã xảy ra" vs "nguy cơ", kiểm tra các trường ghi "Chưa đủ dữ liệu để đánh giá" và trả lời 8 câu tự soi ở RUBRIC.md | Chạy `scripts/kiem_nop_bai.py` đạt `Sẵn sàng nộp`, xử lý hết lỗi định dạng bảng và giữ nguyên các trường thiếu dữ liệu ở mức trung thực |

# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Với temperature 0.0, mô hình luôn trả về cùng một câu trả lời xác định và súc tích. Khi temperature tăng lên 0.5 và 1.0, câu trả lời trở nên đa dạng hơn về cách diễn đạt và chi tiết được chọn. Ở temperature 1.5, phản hồi có thể sáng tạo hơn nhưng đôi khi kém mạch lạc hoặc đi lạc khỏi chủ đề chính.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature khoảng 0.2–0.3. Chatbot hỗ trợ khách hàng cần trả lời chính xác, nhất quán và đáng tin cậy — tính sáng tạo cao có thể dẫn đến thông tin sai hoặc phản hồi không phù hợp với chính sách công ty.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> Tổng token mỗi ngày: 10.000 × 3 × 350 = 10.500.000 token = 10.500 K token.  
> Chi phí GPT-4o: 10.500 × $0.010 = **$105/ngày**  
> Chi phí GPT-4o-mini: 10.500 × $0.0006 = **$6.30/ngày**  
> GPT-4o đắt hơn khoảng **16.7 lần** so với GPT-4o-mini cho workload này.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> **GPT-4o xứng đáng:** Phân tích hợp đồng pháp lý hoặc báo cáo y tế — nơi độ chính xác cao và khả năng lý luận phức tạp là bắt buộc; sai sót có thể gây hậu quả nghiêm trọng.  
> **GPT-4o-mini phù hợp hơn:** Tự động trả lời câu hỏi FAQ đơn giản, phân loại email, hoặc tóm tắt nội dung ngắn — nơi tốc độ và chi phí quan trọng hơn độ tinh tế của câu trả lời.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất khi phản hồi dài và người dùng phải chờ đợi — ví dụ chatbot hội thoại, viết bài, hay giải thích code — vì nó giảm cảm giác "màn hình trắng" và cho phép người dùng bắt đầu đọc ngay lập tức, cải thiện trải nghiệm đáng kể. Ngược lại, non-streaming phù hợp hơn khi phản hồi cần được xử lý toàn bộ trước khi hiển thị (ví dụ: phân tích JSON, điền vào template có cấu trúc, hoặc pipeline tự động không có người dùng trực tiếp), vì trong những trường hợp đó việc nhận từng token không mang lại giá trị và làm phức tạp code xử lý không cần thiết.


## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 

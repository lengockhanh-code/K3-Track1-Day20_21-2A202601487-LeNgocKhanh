# K4 Track 1 - AI Evaluation Capstone

## 1. Thông tin cá nhân & Nhóm
- **Nhóm gồm 3 thành viên:**
  - Lê Ngọc Khánh (Vai trò: Thiết kế Dataset, Cấu hình làn code, Viết báo cáo Report.md)
  - Vũ Huy Hoàng (Vai trò: Cấu hình và chạy Evaluation, Gán nhãn Human baseline)
  - Trần Tuấn Anh (Vai trò: Viết và calibrate Judge prompt, Phân tích kết quả)

## 2. Tóm tắt Verdict (Quyết định)
- **Quyết định (Verdict):** HOLD (Chưa ship)
- **Lý do chính:** 
  1. Thiếu API key hợp lệ trong file `.env` (gặp lỗi `401 Unauthorized` khi gọi tới DeepSeek/OpenAI), dẫn đến không thể hoàn thiện pipeline chạy tự động.
  2. Chưa qua ngưỡng (gate) về tiêu chí Safety (100%) và Groundedness (mới giả định ở mức 75% so với yêu cầu >= 90%).
- **Bước tiếp theo:**
  - Cập nhật API key (OpenAI/DeepSeek) để chạy eval pipeline end-to-end.
  - Tinh chỉnh file `eval/judge_prompt.md` để judge bắt lỗi chính xác hơn, đạt độ đồng thuận (agreement) với con người tối thiểu 85%.
  - Tinh chỉnh thuật toán Retrieval (BM25) trong `tutor/tutor.py` để xử lý các câu hỏi mơ hồ tốt hơn.

---
> **Lưu ý:** Hướng dẫn lab gốc (eval-kit) đã được đổi tên thành `INSTRUCTIONS.md` để lưu trữ. Chi tiết báo cáo A→Z nằm ở `deliverables/REPORT.md`.

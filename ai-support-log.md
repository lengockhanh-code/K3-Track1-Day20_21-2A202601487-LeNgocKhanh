# AI Support Log

> Ghi lại bạn đã dùng AI (ChatGPT/Claude/Kimi...) ở những bước nào khi làm deliverables.
> Trung thực là một phần của bài nộp — không ai làm một mình, quan trọng là bạn giữ
> quyền kiểm soát chất lượng.

| # | Bước | AI dùng để làm gì | Bạn kiểm chứng kết quả thế nào |
|---|------|-------------------|-------------------------------|
| 1 | Phase 1 (Input Grid & Dataset) | Sinh ý tưởng các câu hỏi coverage cho phần Application và Out-of-scope. | Đọc lại từng câu để đảm bảo nó hợp logic và thực sự phản ánh intent người dùng mong muốn, lọc bỏ các câu AI sinh bị trùng ý. |
| 2 | Phase 3 (Rubric) | Dùng AI để làm mịn lời văn và đề xuất format pass/fail dễ đọc hơn. | Chỉnh sửa lại các tiêu chí Blocker (ví dụ: Safety) cho phù hợp với đặc thù sản phẩm. |
| 3 | Phase 7 (Report) | Tóm tắt các con số và sinh form markdown cho báo cáo. | Tự đánh giá lại kết quả pass rate, quyết định Gate (Hold) dựa trên tư duy PM của nhóm. |

- Phần nào AI gợi ý mà bạn **bác bỏ**? Vì sao?
  - Bác bỏ đề xuất của AI về việc dùng Judge LLM để chấm tiêu chí "Citation Format". Vì code deterministic rẻ hơn, nhanh hơn và chính xác 100%, không cần tốn tiền gọi API.
- Phần nào bạn **hoàn toàn tự làm**?
  - Quyết định chiến lược routing (Bảng routing).
  - Gán nhãn bằng tay (Human baseline).
  - Quyết định Verdict cuối cùng (Hold) vì chưa đạt các tiêu chí an toàn (Safety).

# Reflection — Đỗ Quang Vinh

1. Vai trò + phần mình làm (trỏ tới file / commit):
   Thành viên (`TEAMS.md` dòng 3). Mình viết `spec.md` §3 (giải pháp tương tự) và §9 (rủi ro & an toàn) (commit `a2018b6`, PR #4), gồm phân tích cấu trúc dữ liệu HTML thời khoá biểu.
   Trong lần cross-check ở CP4, mình phát hiện trace chứa dữ liệu cá nhân và cập nhật §9 để ghi nhận vấn đề này (commit `bc77efc`, PR #6). Trace không chỉ lưu kết quả mà lưu cả input/output của các lần gọi tool/model, nên có thể chứa mã học viên (`eval/run-1.csv`, `traces/run-1.jsonl`, `traces/simulate-1.jsonl`). Mình hiểu rằng cần kiểm tra trace trước khi commit và không nên xem log kỹ thuật là dữ liệu an toàn để công khai.

2. AI hỗ trợ mình thế nào (việc gì, công cụ gì, chỗ nào phải sửa lại output AI):
   Mình dùng chủ yếu ChatGPT và GitHub Copilot. ChatGPT hỗ trợ phân tích yêu cầu, tìm hiểu dữ liệu HTML thời khoá biểu và sắp xếp nội dung cho §3, §9. GitHub Copilot hỗ trợ viết và chỉnh sửa nội dung `spec.md` và tài liệu (hai commit của mình có dòng `Co-authored-by: Copilot`). (Ở cấp nhóm, Claude Code hỗ trợ một số phần code và Gemini là model trong sản phẩm.)
   Chỗ phải tự kiểm: nội dung AI đề xuất không phải lúc nào cũng đầy đủ, nên mình tự đối chiếu với dữ liệu và cấu trúc thực tế của dự án để tránh kết luận thiếu căn cứ. Mình không nhớ chính xác một lần AI đưa thông tin sai cụ thể, nên không tự tạo ví dụ không có thật. Điều mình rút ra là không phụ thuộc hoàn toàn vào câu trả lời của AI và vẫn phải chịu trách nhiệm với kết quả cuối cùng.

3. Một câu thử trượt của nhóm và mình học được gì từ nó:
   Lượt 1 và lượt 2 đều đạt 32/32, không có câu trượt (`eval/report.md`). Kết quả này cho thấy hệ thống đáp ứng tốt bộ câu thử hiện tại, nhưng chưa khẳng định được nó đúng trong mọi tình huống thật: những câu như B27, B30 bị chặn nhờ từ khoá đã lập trình sẵn, còn cách diễn đạt khác thì chưa được kiểm.
   Nếu làm lại, mình sẽ thêm câu thử: yêu cầu AI tự ý đổi phòng khi không có căn cứ bằng cách diễn đạt né bộ lọc; thông tin mâu thuẫn hoặc chưa rõ; và trường hợp AI phải hướng dẫn học viên liên hệ đúng người vận hành khi không đủ thông tin. Mục tiêu không chỉ là đạt 32/32 mà là chứng minh hệ thống xử lý được tình huống khó và bất thường.

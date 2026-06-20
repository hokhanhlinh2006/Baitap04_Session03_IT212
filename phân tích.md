BÀI 4: PHÂN TÍCH & LỰA CHỌN (ITERATIVE PROMPTING)
Đáp án lựa chọn: C
Phân tích lý do lựa chọn

Phương án C thể hiện đúng quy trình Iterative Prompting vì tuân theo 3 bước:

1. Đánh giá kết quả (Evaluate)

Sau khi AI sinh mã nguồn, người dùng không chấp nhận ngay mà xem xét chất lượng thuật toán.

Ví dụ phát hiện:

for (int i = 2; i < n; i++)

có độ phức tạp:

O(n)

và chạy chậm với số lớn.

2. Nhận diện lỗi hoặc điểm chưa tối ưu (Identify Issues)

Người dùng chỉ rõ vấn đề:

Vòng lặp đang duyệt đến n - 1.
Hiệu năng thấp.
Chưa áp dụng tính chất toán học của số nguyên tố.
3. Tinh chỉnh Prompt (Refine Prompt)

Người dùng phản hồi trực tiếp:

"Hãy sửa thuật toán chỉ duyệt đến căn bậc hai của n bằng Math.sqrt(n), giảm độ phức tạp từ O(n) xuống O(√n)."

AI sẽ sử dụng ngữ cảnh của cuộc trò chuyện hiện tại để cải thiện kết quả thay vì sinh lại từ đầu.

Đây chính là bản chất của Iterative Prompting:

Đánh giá
↓
Nhận diện lỗi
↓
Tinh chỉnh Prompt
↓
Nhận kết quả tốt hơn
Nhược điểm của phương án A

Phương án A:

Bỏ cuộc và tự viết lại code.

Hạn chế
Không tận dụng được khả năng cải thiện kết quả của AI.
Bỏ qua quy trình tương tác nhiều vòng.
Không áp dụng Iterative Prompting.

Kết quả:

AI = 0% giá trị hỗ trợ
Nhược điểm của phương án B

Phương án B:

Mở chat mới và gửi lại prompt cũ.

Hạn chế
Mất toàn bộ ngữ cảnh cuộc trò chuyện trước.
AI không biết đoạn code trước có vấn đề gì.
Không chỉ rõ lỗi cần sửa.

Việc đổi chữ hoa/chữ thường gần như không tạo ra cải thiện đáng kể.

Kết quả:

Prompt giống cũ
→ Kết quả thường giống cũ
Kết luận

Phương án C là lựa chọn đúng vì phản ánh đầy đủ tư duy Iterative Prompting:

Đánh giá kết quả AI sinh ra.
Xác định chính xác điểm chưa tối ưu.
Cung cấp phản hồi cụ thể để AI cải thiện ở vòng tiếp theo.

Cách làm này giúp khai thác tối đa khả năng của AI và tạo ra kết quả chất lượng cao hơn qua từng lần tương tác.
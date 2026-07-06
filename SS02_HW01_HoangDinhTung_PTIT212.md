### BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

**1. Đáp án lựa chọn:** Phương án C

**2. Phân tích chi tiết tại sao phương án C là tối ưu nhất:**
Phương án C thể hiện tư duy sử dụng công cụ dựa trên khả năng hiểu biết ngữ cảnh (Context Window) và tối ưu hóa chuyển đổi ngữ cảnh (Context Switching), phân bổ đúng công cụ cho đúng việc:

- **Tài liệu API (Dùng Web Chat):** Các tác vụ thiên về lập luận ngôn ngữ, tư duy logic thiết kế không quá rạch ròi vào từng chi tiết thư mục dự án rất phù hợp với Web Chat (ngốn ít tác vụ môi trường IDE).
- **Tái cấu trúc (Dùng Agentic/Repository-wide Assistant):** Khi thay đổi `Book` dẫn tới thay đổi trên `BookService`, `BookController`, `BookRepository`, ta cần một công cụ có giới hạn ngữ cảnh (Context Window) đủ bao quát toàn bộ dự án để nhận phán đoán và chỉnh sửa đồng thời trên cả 4 file mà không bị thiết sót.
- **Sửa lỗi nhỏ (Dùng Inline completion):** Khi đang mở sẵn file bị lỗi dấu chấm phẩy, việc tận dụng Trợ lý gợi ý tại chỗ dưới dạng Inline cho phép fix nhanh lỗi ngay trên luồng suy nghĩ hiện hành, vì thế hạn chế được tối đa việc phải chuyển đổi góc nhìn (Context Switching) ra chỗ khác.

**3. Nhược điểm và giới hạn của 2 phương án còn lại:**

- **Phương án A (Chỉ dùng Web Chat):** Bắt buộc lập trình viên phải copy-paste mã nguồn qua lại liên tục giữa IDE và trình duyệt. Điều này tạo ra **Context Switching cực kỳ nặng nề**, làm gián đoạn mạch tập trung và tiêu tốn thời gian. Hơn nữa, việc nhồi nhét mã của 4-5 file vào một Text Prompt của Web Chat có thể làm phình to giới hạn Context Window, khiến AI bắt đầu đưa ra ảo giác (Hallucination) hoặc trả về mã không đầy đủ.
- **Phương án B (Chỉ dùng Trợ lý Inline):** Các công cụ Inline Assistant truyền thống thường bị thiết lập để có **Context Window rất nhỏ** (chủ yếu tập trung ở file đang mở và các tab lân cận). Do đó, nó rất xuất sắc ở Quick Fix, nhưng hoàn toàn bất lực trong việc hiểu sâu móc nối kiến trúc giữa hàng loạt các file (Controller, Service, Repository) để tái cấu trúc. Bắt nó viết hẳn một tài liệu hướng dẫn dài cũng không phải là điểm mạnh.

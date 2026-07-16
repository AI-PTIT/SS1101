## BÀI 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

### 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất để yêu cầu AI sinh mã nguồn chính xác và tuân thủ chuẩn của dự án.

---

### 2. Phân tích lý do Phương án B tối ưu nhất
Phương án B phát huy tối đa hiệu quả nhờ việc áp dụng kỹ thuật Prompt Engineering theo **cấu trúc 5 thành phần cốt lõi**, giúp định hình tư duy của AI một cách chặt chẽ:

*   **Vai trò (Role) - "Đóng vai Senior Java Developer":** Thiết lập tiêu chuẩn cao cho mã nguồn đầu ra. AI sẽ tự động áp dụng các Best Practices của ngôn ngữ Java (như Clean Code, tối ưu hiệu năng, đặt tên biến chuẩn hóa) thay vì viết code theo kiểu nghiệp dư.
*   **Mục tiêu (Goal) - "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng":** Xác định rõ ràng, trực diện nhiệm vụ cốt lõi cần thực hiện, tránh việc AI đi lạc đề.
*   **Ngữ cảnh (Context) - "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán":** Cung cấp bức tranh tổng thể để AI hiểu luồng dữ liệu. Việc biết code này nằm trước một API thanh toán giúp AI nhận thức được tầm quan trọng của tính chính xác và an toàn dữ liệu.
*   **Ràng buộc (Constraints) - "Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException...":** Đây là phần quan trọng nhất để kiểm soát "bẫy dữ liệu". Việc ép phiên bản (Java 17), thuật toán (Luhn) và cách xử lý Edge Cases (ném ngoại lệ khi thẻ rỗng/chứa chữ) giúp mã nguồn sinh ra tương thích 100% với hệ thống hiện tại mà không cần sửa tay.
*   **Định dạng đầu ra (Format) - "Chỉ trả về mã nguồn Java trong một code block, không giải thích":** Tiết kiệm thời gian cho lập trình viên, loại bỏ hoàn toàn các phần văn bản dông dài không cần thiết, giúp dễ dàng copy-paste trực tiếp vào IDE.

---

### 3. Phân tích lỗ hổng và rủi ro của các phương án còn lại

*   **Phương án A (Thiếu chặt chẽ & Bẫy "Code ngắn gọn"):**
    *   *Lỗ hổng ngữ cảnh:* Prompt quá mơ hồ, thiếu hoàn toàn cấu trúc 5 thành phần (không Vai trò, không Ngữ cảnh, không Ràng buộc kỹ thuật). AI sẽ không biết hệ thống đang dùng Java phiên bản nào (8, 11 hay 17) để áp dụng cú pháp phù hợp.
    *   *Rủi ro ảo tưởng (Hallucination):* Ràng buộc "Code ngắn gọn thôi nhé" là một cái bẫy lớn. Để tối ưu độ dài, AI rất có thể sẽ cắt xén các bước kiểm tra dữ liệu đầu vào (Validation) hoặc viết thuật toán Luhn một cách sơ sài, bỏ qua các trường hợp số thẻ có khoảng trắng, ký tự đặc biệt, dẫn đến lỗi crash hệ thống khi chạy thực tế.
*   **Phương án C (Lan man nghiệp vụ - Scope Creep & Rủi ro bảo mật):**
    *   *Lỗ hổng logic (Scope Creep):* Yêu cầu bị phình to một cách vô lý. Mục tiêu ban đầu của dự án chỉ là viết một Class Logic (`PaymentValidator`), nhưng prompt lại đòi hỏi sinh thêm cả Database SQL, kết nối JDBC và hướng dẫn cài đặt. Sự lan man này làm loãng ngữ cảnh nghiêm trọng, khiến AI dễ bị "ảo giác" và sinh ra đống code chắp vá, không bộ phận nào đạt chất lượng.
    *   *Rủi ro bảo mật nghiêm trọng:* Việc yêu cầu AI thiết kế database để "lưu thông tin thẻ tín dụng" bằng JDBC thuần mà không có ngữ cảnh mã hóa hay tuân thủ chuẩn an toàn dữ liệu PCI-DSS là một sai lầm nghiêm trọng về kiến trúc bảo mật, dễ dẫn đến lỗ hổng rò rỉ thông tin thẻ của khách hàng.
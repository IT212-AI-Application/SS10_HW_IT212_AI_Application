# BÀI TẬP VỀ NHÀ - SESSION 10

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS10_HW01_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (Dạng Phân tích)

### 1. Đáp án lựa chọn
👉 **Phương án tối ưu nhất là: Phương án B**

---

### 2. Phân tích chi tiết lý do chọn Phương án B

Phương án B là phương án phát huy tối đa sức mạnh cốt lõi của việc lập chỉ mục toàn diện không gian làm việc (**Workspace-level Indexing**) và tư duy tác nhân hệ thống nâng cao trong Session 10:

* **Quản lý ngữ cảnh toàn diện không gian làm việc (Full-Workspace Context Management):**
  * Trong các dự án lớn như `Guai-api`, luồng nghiệp vụ thanh toán (Checkout Flow) không bao giờ nằm tập trung. Nó bắt đầu từ bộ lọc bảo mật (`JWT Security Filter`), đi qua các lớp kiểm soát API (`Controller`), xử lý các logic tính toán nghiệp vụ (`Service`) và cuối cùng tương tác với cơ sở dữ liệu (`Repository`).
  * Phiên bản Antigravity (1.23+) sở hữu khả năng xây dựng cây cú pháp trừu tượng (AST) và lập chỉ mục toàn bộ thư mục gốc. Khi nhận được Prompt, AI không chỉ đọc từng file đơn lẻ mà có thể "vẽ" ra một bản đồ liên kết tương tác (Call Graph) giữa các lớp, từ đó hiểu được chính xác cách thức các thành phần truyền thông tin và dữ liệu cho nhau.
* **Xác lập vai trò Chuyên gia phân tích nghiệp vụ chuẩn xác:**
  * Việc áp dụng kỹ thuật gán vai trò (*"Act as a System Analyst"*) định hướng AI sử dụng đúng hệ ngôn ngữ và định dạng đặc tả nghiệp vụ. Bản tài liệu SRS sinh ra sẽ đảm bảo chuẩn hóa cấu trúc công nghiệp gồm:
    * **Pre-conditions (Tiền điều kiện):** Ví dụ như người dùng phải được xác thực qua JWT, sản phẩm trong giỏ hàng phải hợp lệ.
    * **Main flow (Luồng xử lý chính):** Các bước xử lý tuần tự từ Controller -> Service -> Repository.
    * **Exceptions (Ngoại lệ):** Cách hệ thống phản hồi khi JWT hết hạn, thanh toán thất bại hoặc hết hàng.
* **Tối ưu hóa hiệu suất và giảm thiểu sai sót của con người:**
  * Người dùng chỉ cần viết một Prompt chất lượng cao duy nhất. Toàn bộ khâu đọc hiểu, xâu chuỗi, phân tích và định dạng tài liệu được AI thực hiện tự động trong vài giây, loại bỏ hoàn toàn rủi ro sai sót hoặc hiểu sai luồng code khi con người tự tổng hợp thủ công.

---

### 3. Phân tích lý do loại trừ và rủi ro của các phương án còn lại

#### ❌ Phương án A (Bôi đen code từng file bằng GitHub Copilot Chat):
* **Rủi ro thất thoát ngữ cảnh nghiêm trọng (Severe Context Fragmentation):**
  * GitHub Copilot Chat trong chế độ bôi đen thông thường chỉ có thể tiếp cận ngữ cảnh của **đoạn code đang được chọn** hoặc tối đa là file hiện tại. Nó hoàn toàn "mù thông tin" về các file khác trong hệ thống.
  * *Ví dụ:* Khi bôi đen code trong `CheckoutController`, Copilot giải thích cách API nhận Request nhưng không hề biết `JWT Security Filter` đã giải mã Token như thế nào trước đó, hoặc `CheckoutService` sẽ xử lý nghiệp vụ ra sao phía sau.
* **Tốn thời gian và tăng tải nhận thức (Cognitive Load):**
  * Người lập trình phải đóng vai trò "trình biên dịch chạy bằng cơm" để tự đọc hiểu hàng chục câu trả lời vụn vặt của Copilot, sau đó tự tay chắp vá, liên kết lại thành một tài liệu hoàn chỉnh. Điều này cực kỳ tốn công sức và dễ dẫn đến viết sai đặc tả hệ thống.

#### ❌ Phương án C (Copy thủ công 5 file dán vào ChatGPT/Gemini Web):
* **Giới hạn biên ngữ cảnh nhân tạo (Artificial Context Boundary):**
  * Việc lựa chọn 5 file code Java là do người dùng tự suy đoán. Trong các dự án lớn, luồng nghiệp vụ có thể bị ảnh hưởng trực tiếp bởi các file cấu hình ngầm định (Spring Security Config), các lớp xử lý lỗi chung (Global Exception Handler) hoặc các tiện ích bổ trợ (Utility Classes) mà người dùng vô tình bỏ sót khi copy-paste.
* **Thất lạc thông tin về cấu trúc thư mục:**
  * Khi dán code thô vào Web UI, AI mất đi thông tin cấu trúc phân cấp gói (Package structure) và các liên kết import vật lý giữa các file. Điều này khiến AI gặp khó khăn lớn trong việc dựng lại bản đồ tương tác chuẩn của dự án.
* **Rủi ro về bảo mật thông tin (IP Leakage/Security Issue):**
  * Việc sao chép trực tiếp mã nguồn doanh nghiệp dán lên các công cụ Web AI công cộng (không có tài khoản doanh nghiệp bảo mật chuyên dụng) vi phạm nghiêm trọng chính sách bảo mật mã nguồn của hầu hết các công ty công nghệ lớn, có nguy cơ làm rò rỉ tài sản trí tuệ ra bên ngoài.

---
*Kết luận: Chỉ có Phương án B tận dụng được tối đa sức mạnh phân tích tự động trên toàn không gian làm việc (Workspace-level AI Agent), đem lại một tài liệu đặc tả SRS chính xác, chuyên nghiệp và an toàn nhất.*
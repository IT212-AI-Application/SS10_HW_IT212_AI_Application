# BÀI TẬP VỀ NHÀ - SESSION 10

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS10_HW02_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng (Dạng Tối ưu Prompt)

### 1. Nội dung Prompt tối ưu (Tích hợp 5 thành phần & Bẫy dữ liệu Edge Cases)

```text
Vai trò: Hãy đóng vai trò là một Chuyên gia phân tích nghiệp vụ phần mềm (Senior Business Analyst) kiêm Kiến trúc sư Bảo mật (Security Architect) cho dự án thương mại điện tử Shop AI.

Bối cảnh: Hệ thống Shop AI đang xây dựng tài liệu đặc tả yêu cầu cho phân hệ Authentication & Authorization, áp dụng chuẩn bảo mật stateless JWT (JSON Web Token) kết hợp với phân quyền dựa trên vai trò RBAC (Role-Based Access Control). Tôi cần một tài liệu yêu cầu chức năng (Functional Requirements) có độ khắt khe cực kỳ cao để đội ngũ QC và Developer có thể đối chiếu trực tiếp làm tài liệu kiểm thử và lập trình.

Nhiệm vụ: Hãy phân tích nghiệp vụ và viết tài liệu yêu cầu chức năng hoàn chỉnh cho module "Đăng nhập hệ thống (User Login Flow)" của Shop AI.

Ràng buộc đặc tả kỹ thuật & Nghiệp vụ (Bắt buộc phải xử lý):
Tài liệu phải chỉ định chính xác logic nghiệp vụ xử lý của 3 kịch bản ngoại lệ (Exceptions/Edge Cases) sau:
1. Trường hợp người dùng nhập sai mật khẩu quá 5 lần liên tiếp: Hệ thống phải tự động khóa tài khoản tạm thời trong vòng 15 phút bằng Redis, ghi nhận log sự cố bảo mật bảo vệ chống Brute-force, trả về HTTP status code tương ứng và gửi email cảnh báo cho người dùng.
2. Trường hợp token JWT (Access Token) hết hạn trong lúc phiên làm việc đang diễn ra: Đặc tả luồng kiểm tra và tự động làm mới (Silent Refresh) bằng Refresh Token (lưu trong HttpOnly, Secure, SameSite Cookie). Nếu Refresh Token cũng hết hạn, lập tức chấm dứt phiên, xóa token và chuyển hướng về trang /login kèm thông báo.
3. Trường hợp tài khoản đang ở trạng thái khóa (Inactive/Blocked) cố tình đăng nhập: Hệ thống phải phát hiện ngay lập tức ở bước validate trạng thái người dùng trong DB (trước khi sinh JWT), chặn đăng nhập, trả về lỗi nghiệp vụ rõ ràng và ghi log cảnh báo xâm nhập.

Định dạng đầu ra:
Hãy trình bày tài liệu chuẩn hóa theo cấu trúc:
1. Tổng quan yêu cầu (Introduction) & Các Actor liên quan.
2. Tiền điều kiện (Pre-conditions) & Hậu điều kiện (Post-conditions).
3. Luồng xử lý chính thành công (Happy Path / Main Flow).
4. Luồng xử lý ngoại lệ chi tiết (Exception Flows) cho 3 kịch bản cài cắm ở trên (biểu diễn dạng bảng hoặc gạch đầu dòng phân cấp kỹ thuật).
```

---

### 2. Tài liệu Functional Requirements do AI sinh ra từ Prompt tối ưu

```markdown
# TÀI LIỆU ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)
## MODULE: XÁC THỰC VÀ PHÂN QUYỀN (AUTHENTICATION & AUTHORIZATION) - USER LOGIN FLOW

### 1. Tổng quan yêu cầu & Các Actor liên quan
* **Mô tả chức năng:** Cho phép người dùng đăng nhập vào hệ thống Shop AI bằng thông tin định danh (Email/Password). Sau khi xác thực thành công, hệ thống sẽ cấp quyền truy cập dạng Stateless Token (JWT) và phân bổ quyền hạn dựa trên vai trò (RBAC).
* **Các Actor liên quan:**
  * **Guest (Khách vãng lai):** Người dùng chưa đăng nhập, muốn truy cập hệ thống.
  * **User/Admin (Người dùng/Quản trị viên):** Người dùng đã đăng ký tài khoản hợp lệ trên Shop AI.
  * **System (Hệ thống Shop AI):** Hệ thống xử lý logic, truy vấn CSDL và điều phối bảo mật.

### 2. Tiền điều kiện & Hậu điều kiện
* **Tiền điều kiện (Pre-conditions):**
  * Người dùng có tài khoản tồn tại trên cơ sở dữ liệu của Shop AI.
  * Thiết bị của người dùng có kết nối mạng internet và truy cập được vào cổng đăng nhập hợp lệ.
* **Hậu điều kiện (Post-conditions):**
  * **Đăng nhập thành công:** Hệ thống cấp phát cặp Token (Access Token và Refresh Token). Trạng thái phiên làm việc được thiết lập. Người dùng điều hướng thành công vào Dashboard tương ứng với vai trò của mình.
  * **Đăng nhập thất bại:** Hệ thống giữ nguyên giao diện đăng nhập, hiển thị thông báo lỗi trực quan và ghi vết (audit logging) lịch sử truy cập.

---

### 3. Luồng xử lý chính thành công (Main Flow - Happy Path)
* **Bước 1 (User):** Người dùng nhập thông tin Email, Password tại màn hình Login và nhấn nút "Đăng nhập".
* **Bước 2 (System):** Hệ thống thực hiện kiểm tra tính hợp lệ dữ liệu thô tại Client (Format email chuẩn, mật khẩu không trống).
* **Bước 3 (System):** API Gateway chuyển tiếp Request POST `/api/v1/auth/login` về Authentication Service.
* **Bước 4 (System):** Service truy vấn DB theo Email để lấy thông tin tài khoản:
  * Kiểm tra tài khoản có tồn tại hay không.
  * Đối khớp mật khẩu đã mã hóa bằng thuật toán BCrypt.
  * Kiểm tra trạng thái hoạt động của tài khoản (Trạng thái phải là `ACTIVE`).
* **Bước 5 (System):** Xác thực thành công. Hệ thống truy vấn vai trò (Role) và các quyền đi kèm (Permissions) của tài khoản trong bảng phân quyền (RBAC schema).
* **Bước 6 (System):** Tạo cặp Token JWT:
  * **Access Token:** Chứa payload (UserId, Email, Roles, Permissions). Thời gian sống (TTL): 15 phút. Trả về trong Response Body.
  * **Refresh Token:** Chứa payload mã hóa tối giản. Thời gian sống (TTL): 7 ngày. Lưu trực tiếp vào **HttpOnly, Secure, SameSite Cookie** của trình duyệt.
* **Bước 7 (User):** Trình duyệt lưu trữ Access Token vào bộ nhớ tạm (Memory/State) và tự động chuyển hướng người dùng vào trang chủ tương ứng với quyền hạn của họ.

---

### 4. Luồng xử lý ngoại lệ chi tiết (Exception Flows - Edge Cases)

#### EX-01: Người dùng nhập sai mật khẩu liên tiếp quá 5 lần (Brute-Force Protection)
* **Mô tả hành vi:** Người dùng nhập đúng Email nhưng nhập sai mật khẩu nhiều lần nhằm cố tình dò quét thông tin đăng nhập.
* **Luồng xử lý kỹ thuật:**
  1. Mỗi lần kiểm tra BCrypt thất bại, hệ thống tăng giá trị đếm lỗi (Login Attempts) trong Redis với Key: `login_attempt:{email}` (được cấu hình thời gian hết hạn TTL là 15 phút).
  2. Khi bộ đếm đạt giá trị **5**, hệ thống tự động thực hiện các thao tác:
     * Cập nhật trạng thái tài khoản tạm thời trong Redis thành `TEMP_LOCKED` trong vòng 15 phút.
     * Ghi nhận một bản ghi Audit Log bảo mật: `[SECURITY-WARN] Đăng nhập sai vượt ngưỡng tại Email: {email} | IP: {client_ip}`.
     * Gửi một Email cảnh báo tự động đến hòm thư người dùng thông báo về việc tài khoản bị khóa tạm thời do nhập sai mật khẩu nhiều lần, cung cấp đường link đổi mật khẩu khẩn cấp.
  3. Hệ thống chặn đứng các truy vấn đăng nhập tiếp theo của Email này, trả về HTTP Status Code: **423 Locked** kèm mã lỗi: `ERR_ACCOUNT_TEMPORARILY_LOCKED` và thông báo tiếng Việt: *"Tài khoản của bạn đã bị khóa tạm thời 15 phút do nhập sai mật khẩu quá 5 lần. Vui lòng kiểm tra email để được hướng dẫn."*

#### EX-02: Token JWT (Access Token) hết hạn trong lúc phiên làm việc đang diễn ra (Silent Refresh Flow)
* **Mô tả hành vi:** Phiên làm việc của người dùng vẫn đang hoạt động nhưng Access Token (TTL 15 phút) đã hết hạn.
* **Luồng xử lý kỹ thuật:**
  1. Khi client gửi một Request kèm Access Token đã hết hạn lên API Gateway, JWT Security Filter sẽ từ chối và ném ra lỗi HTTP **410 Gone** hoặc **401 Unauthorized** kèm thông điệp `TOKEN_EXPIRED`.
  2. Phía Client (Frontend) có bộ interceptor (ví dụ: Axios Interceptor) bắt lấy mã lỗi `TOKEN_EXPIRED`, tạm dừng request hiện tại và tự động thực hiện một cuộc gọi ngầm (Silent POST Request) đến endpoint `/api/v1/auth/refresh`.
  3. Hệ thống tại Endpoint `/refresh` sẽ đọc Refresh Token từ HttpOnly Cookie:
     * **Trường hợp Refresh Token còn hạn:** Hệ thống xác thực tính toàn vẹn của Refresh Token, tạo mới một Access Token mới (với TTL 15 phút mới) và trả về cho Client. Client cập nhật Access Token trong memory và thực thi lại request bị tạm dừng ở bước 1. Tiến trình diễn ra hoàn toàn mượt mà (Seamless), người dùng không hề nhận ra sự gián đoạn.
     * **Trường hợp Refresh Token đã hết hạn (hoặc bị thu hồi/invalid):** Hệ thống lập tức hủy bỏ phiên làm việc, xóa sạch Cookie chứa Refresh Token, trả về HTTP **401 Unauthorized** với mã lỗi `SESSION_EXPIRED`. Client xóa sạch Access Token khỏi bộ nhớ trong và chuyển hướng người dùng về màn hình `/login` kèm thông báo: *"Phiên đăng nhập của bạn đã hết hạn. Vui lòng đăng nhập lại."*

#### EX-03: Đăng nhập bằng tài khoản đang ở trạng thái Khóa (Inactive/Blocked)
* **Mô tả hành vi:** Người dùng có thông tin Email và Mật khẩu chính xác, nhưng tài khoản của họ đã bị Ban/Khóa bởi Quản trị viên từ trước (Status trong DB là `INACTIVE` hoặc `BLOCKED`).
* **Luồng xử lý kỹ thuật:**
  1. Sau bước xác thực mật khẩu BCrypt thành công, Authentication Service truy cập đối tượng User từ Database và kiểm tra thuộc tính trạng thái `status`.
  2. Hệ thống phát hiện thuộc tính trạng thái `status == 'BLOCKED'` hoặc `status == 'INACTIVE'`:
     * Hệ thống lập tức dừng tiến trình đăng nhập tại đây, tuyệt đối **không sinh cặp Token JWT (Access Token / Refresh Token)** để bảo vệ tài nguyên hệ thống.
     * Ghi nhận log cảnh báo xâm nhập: `[SECURITY-ALERT] Cố gắng đăng nhập trái phép vào tài khoản đang bị Khóa. Email: {email} | IP: {client_ip}`.
     * Trả về HTTP Status Code: **403 Forbidden** kèm mã lỗi: `ERR_ACCOUNT_DISABLED` và thông báo tiếng Việt: *"Tài khoản của bạn đã bị khóa hoặc ngừng hoạt động. Vui lòng liên hệ với bộ phận CSKH để được hỗ trợ."*
```
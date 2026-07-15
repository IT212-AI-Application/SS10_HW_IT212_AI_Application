# BÀI TẬP VỀ NHÀ - SESSION 10

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS10_HW03_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống (Mức độ: Giỏi)

### 1. Nội dung Prompt thiết kế đưa vào Antigravity (Lập chỉ mục mã nguồn)

```text
Vai trò: Hãy đóng vai là một Chuyên gia phân tích nghiệp vụ hệ thống (Principal System Analyst) kiêm Kiến trúc sư giải pháp (Solution Architect).

Ngữ cảnh: Hệ thống đã lập chỉ mục (index) toàn bộ mã nguồn của dự án 'Guai-api', bao gồm cả file xử lý nghiệp vụ 'CartService.java' thuộc module Giỏ hàng (Cart Module).

Nhiệm vụ: Hãy thực hiện đồng thời 2 tác vụ phân tích và thiết kế tài liệu đặc tả sau:

Tác vụ 1: Phân tích & Chỉ ra các lỗ hổng logic nghiêm trọng (Logic Flaws & Edge Cases) trong phương thức 'addToCart' hiện tại của 'CartService.java'. Giải thích chi tiết rủi ro nghiệp vụ và hậu quả kỹ thuật nếu đưa đoạn code này lên Production mà không sửa đổi.

Tác vụ 2: Thiết kế và xuất ra danh sách "Quy tắc nghiệp vụ (Business Rules)" theo chuẩn đặc tả tài liệu SRS (Software Requirement Specification). Các quy tắc này phải vá triệt để các lỗ hổng đã chỉ ra ở Tác vụ 1, làm căn cứ kỹ thuật chính xác cho bộ phận Developer viết code và bộ phận QC thiết kế Test Cases kiểm thử.

Ràng buộc định dạng tài liệu SRS:
- Liệt kê các quy tắc nghiệp vụ theo mã định danh chuẩn (ví dụ: BR-CART-01, BR-CART-02,...).
- Mỗi quy tắc phải mô tả rõ: Tên quy tắc, Logic kiểm duyệt (Validation logic), và Thông điệp/Cách thức phản hồi lỗi của hệ thống (Error Handling/Response Message).
- Trình bày gãy gọn, chuyên nghiệp bằng tiếng Việt dưới dạng bảng hoặc danh sách phân cấp.
```

---

### 2. Danh sách Business Rules do AI phân tích và phản hồi từ Prompt trên

Dưới đây là nội dung phản hồi chi tiết từ AI bao gồm phần vạch lỗi logic và đặc tả Business Rules chuẩn SRS:

---

### PHẦN 1: PHÂN TÍCH CÁC LỖ HỔNG LOGIC TRONG FILE `CartService.java`

Qua rà soát mã nguồn hiện tại của phương thức `addToCart`, hệ thống đang gặp phải **3 lỗ hổng logic nghiêm trọng** có thể gây thất thoát tài chính và hỏng dữ liệu trên Production:

1. **Không kiểm tra số lượng tồn kho (Inventory/Stock Validation Gap):**
   * *Lỗi:* Code chỉ lấy thông tin sản phẩm và thực hiện cộng dồn số lượng: `item.setQuantity(item.getQuantity() + quantity)` mà không hề đối chiếu với số lượng tồn kho hiện tại của sản phẩm (`product.getStock()`).
   * *Hậu quả:* Khách hàng có thể đặt mua số lượng sản phẩm lớn hơn rất nhiều so với số lượng thực tế trong kho. Khi thanh toán, hệ thống sẽ bị lỗi thiếu hụt hàng vật lý, gây trải nghiệm cực kỳ tồi tệ cho người dùng và làm sai lệch số liệu quản lý kho.
2. **Không kiểm duyệt giá trị âm của tham số số lượng (`quantity`):**
   * *Lỗi:* Hàm hoàn toàn tin tưởng đầu vào `int quantity` mà không chặn các giá trị nhỏ hơn hoặc bằng 0.
   * *Hậu quả:* Kẻ tấn công có thể lợi dụng kịch bản này gửi Request với `quantity` âm (ví dụ: `-5`). Khi đó, biểu thức `item.getQuantity() + quantity` sẽ hoạt động như một phép trừ, cho phép người dùng tự ý giảm số lượng sản phẩm trong giỏ hàng vượt qua các quy tắc nghiệp vụ bình thường, thậm chí khiến tổng số lượng sản phẩm trong giỏ hàng bị **âm** (`quantity < 0`), làm hỏng toàn bộ logic tính tiền phía sau.
3. **Không kiểm duyệt trạng thái bán của sản phẩm (Product Status Bypass):**
   * *Lỗi:* Code chỉ kiểm tra sản phẩm có tồn tại trong DB hay không qua `productRepository.findById(productId)` mà không kiểm tra trạng thái mở bán của sản phẩm (ví dụ: sản phẩm có đang bị ẩn, bị ngừng kinh doanh hoặc tạm khóa hay không).
   * *Hậu quả:* Người dùng vẫn có thể thêm các sản phẩm đã ngừng bán vào giỏ hàng thông qua API.

---

### PHẦN 2: DANH SÁCH QUY TẮC NGHIỆP VỤ CHUẨN SRS (BUSINESS RULES FOR HOTFIX)

Để đảm bảo tính toàn vẹn của dữ liệu và logic tài chính cho module Giỏ hàng, bộ phận phát triển (Developer) và kiểm thử (QC) bắt buộc phải tuân thủ nghiêm ngặt **Bảng Quy tắc nghiệp vụ (Business Rules)** dưới đây:

| Mã Quy Tắc | Tên Quy Tắc | Mô Tả Logic Kiểm Duyệt (Validation Logic) | Xử Lý Lỗi & Phản Hồi Hệ Thống (Error Handling) |
| :--- | :--- | :--- | :--- |
| **BR-CART-01** | **Xác thực trạng thái sản phẩm** | Sản phẩm được thêm vào giỏ hàng bắt buộc phải tồn tại trong cơ sở dữ liệu và đang ở trạng thái hoạt động (`status = 'ACTIVE'` hoặc `is_published = true`). | Nếu sản phẩm không tồn tại, ném ra lỗi `404 Not Found` kèm message: *"Sản phẩm không tồn tại."*<br>Nếu sản phẩm ngừng bán, ném ra lỗi `400 Bad Request` kèm message: *"Sản phẩm đã ngừng kinh doanh."* |
| **BR-CART-02** | **Kiểm duyệt số lượng đầu vào** | Số lượng sản phẩm yêu cầu thêm mới (`quantity`) trong mỗi Request bắt buộc phải là một số nguyên dương lớn hơn 0 ($quantity > 0$). | Nếu $quantity \le 0$, ném ra ngoại lệ `400 Bad Request` kèm mã lỗi `ERR_INVALID_QUANTITY` và thông điệp: *"Số lượng sản phẩm thêm vào giỏ hàng phải lớn hơn 0."* |
| **BR-CART-03** | **Kiểm duyệt giới hạn tồn kho** | Tổng số lượng của sản phẩm đó trong giỏ hàng sau khi cộng dồn (Số lượng hiện tại trong giỏ + Số lượng thêm mới) tuyệt đối không được vượt quá số lượng tồn kho khả dụng hiện tại của sản phẩm trong DB (`product.getStock()`). | Nếu vượt quá tồn kho, chặn giao dịch, ném ra ngoại lệ `400 Bad Request` kèm mã lỗi `ERR_EXCEED_STOCK` và thông điệp: *"Số lượng yêu cầu vượt quá số lượng còn lại trong kho. Kho còn lại: {product.getStock()} sản phẩm."* |
| **BR-CART-04** | **Giới hạn số lượng tối đa trên mỗi sản phẩm** | Để phòng chống spam và đầu cơ, tổng số lượng của một sản phẩm bất kỳ trong giỏ hàng của một người dùng không được phép vượt quá **99** sản phẩm. | Nếu vượt quá 99, chặn xử lý, ném lỗi `400 Bad Request` kèm mã lỗi `ERR_CART_ITEM_LIMIT` và thông điệp: *"Bạn chỉ được phép mua tối đa 99 sản phẩm cho mỗi mặt hàng trong giỏ hàng."* |
| **BR-CART-05** | **Tính toàn vẹn phiên làm việc** | Tài khoản thực hiện hành động thêm sản phẩm vào giỏ hàng phải đang ở trạng thái hoạt động (`ACTIVE`) và khớp với thông tin `userId` được giải mã từ JWT Token. | Nếu không khớp hoặc tài khoản bị khóa, ném ra lỗi `403 Forbidden` kèm message: *"Yêu cầu không hợp lệ hoặc tài khoản bị hạn chế."* |
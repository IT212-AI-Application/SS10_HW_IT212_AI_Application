# BÀI TẬP VỀ NHÀ - SESSION 10

* **Họ và tên:** Nguyễn Quang Anh
* **Mã sinh viên:** N24DTCN001
* **Tên file quy định:** SS10_HW04_NguyenQuangAnh_N24DTCN001.md

---

## BÀI 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR (Dạng Tối ưu)

### 1. Nội dung Prompt thiết kế đưa vào Antigravity (NFR Specification)

```text
Vai trò: Hãy đóng vai là một Kiến trúc sư Giải pháp cao cấp (Principal Solutions Architect) kiêm Kỹ sư Bảo mật Hệ thống (Lead Security Engineer).

Bối cảnh: Hệ thống 'Guai-api' của Shop AI đang chuẩn bị hạ tầng kỹ thuật để chịu tải cho các sự kiện khuyến mãi lớn (Flash Sale) sắp tới. Chúng tôi cần bổ sung phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) vào tài liệu hệ thống để làm tiêu chuẩn nghiệm thu kỹ thuật (Acceptance Criteria) cho đội ngũ DevOps, DBA và Backend Developers.

Nhiệm vụ: Hãy phân tích mã nguồn hiện tại của 'Guai-api' và viết tài liệu Đặc tả Yêu cầu Phi chức năng (NFR) chi tiết, định lượng rõ ràng.

Ràng buộc phân tích (Bắt buộc phải có các chỉ tiêu kỹ thuật):
1. Thời gian phản hồi (Response Time): Xác định rõ Response Time tối đa ở các phân vị p95, p99 cho các API endpoint tra cứu sản phẩm (ví dụ: GET /api/v1/products) khi hệ thống chịu tải cao (tải giả định 5000 requests/giây).
2. Hiệu suất cơ sở dữ liệu (Database Performance): Đề xuất chiến lược đánh chỉ mục (Indexing Strategy) cụ thể cho MySQL để tối ưu hóa truy vấn tìm kiếm sản phẩm theo danh mục và từ khóa, đảm bảo không bị khóa bảng (Table Locking) hoặc nghẽn I/O.
3. Luồng bảo mật JWT (JWT Authentication Latency & Security): Đặc tả độ trễ tối đa cho luồng giải mã, xác thực chữ ký JWT ở mỗi request và các tiêu chuẩn an toàn bảo mật đi kèm (thuật toán mã hóa, quản lý Key Rotation).

Định dạng đầu ra:
Hãy tổng hợp toàn bộ các yêu cầu phi chức năng trên thành một bảng tài liệu Markdown (Markdown Table) gồm các cột:
- Mã NFR (NFR-ID)
- Phân nhóm (Category)
- Chỉ tiêu Kỹ thuật & Nghiệp vụ (Technical Target / Metric)
- Giải pháp Thiết kế & Triển khai (Implementation Strategy)
- Phương pháp Kiểm thử & Giám sát (Verification Method)
```

---

### 2. Bảng tài liệu Yêu cầu Phi chức năng (NFR) do AI sinh ra

Dưới đây là bảng đặc tả yêu cầu phi chức năng (NFR) chuẩn doanh nghiệp đáp ứng đầy đủ các chỉ tiêu kỹ thuật đã đặt ra trong Prompt:

| Mã NFR | Phân nhóm | Chỉ tiêu Kỹ thuật & Nghiệp vụ (Technical Target) | Giải pháp Thiết kế & Triển khai (Implementation Strategy) | Phương pháp Kiểm thử & Giám sát (Verification) |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-PERF-01** | **Hiệu năng & Tải** *(Response Time)* | API tra cứu danh sách sản phẩm (`GET /api/v1/products`) phải đạt:<br>- Thời gian phản hồi phân vị **p95 < 100ms**<br>- Thời gian phản hồi phân vị **p99 < 200ms**<br>- Khả năng chịu tải tối thiểu **5000 RPS** (Requests Per Second) với tỷ lệ lỗi < 0.1%. | - Áp dụng cơ chế Cache đa tầng (Multi-level Caching): Dùng Redis Cache lưu trữ thông tin sản phẩm tĩnh, TTL 15 phút.<br>- Phía Client/CDN: Bật Cache-Control Header để tận dụng trình duyệt/Cloudflare edge cache.<br>- Sử dụng Spring Boot ThreadPoolTaskExecutor để xử lý các tác vụ không chặn (Non-blocking logging/metrics collection). | - Thực hiện Load Test bằng **Apache JMeter** hoặc **K6** mô phỏng 5000 concurrent virtual users liên tục trong 30 phút.<br>- Giám sát thời gian phản hồi thời gian thực qua biểu đồ Grafana kết hợp Prometheus metrics. |
| **NFR-DB-02** | **Cơ sở dữ liệu** *(MySQL Indexing)* | - Thời gian thực thi các câu lệnh `SELECT` tìm kiếm sản phẩm trong MySQL phải **< 10ms**.<br>- Tỷ lệ sử dụng CPU của Database Cluster luôn giữ **< 70%** khi ở đỉnh tải.<br>- Tuyệt đối không để xảy ra hiện tượng Table Locking (chỉ cho phép Row-level locking). | - Thiết lập chỉ mục phức hợp (Composite Index) dạng B-Tree trên các trường thường xuyên truy vấn: `idx_product_category_status (category_id, status)` và `idx_product_name_price (name, price)`.<br>- Sử dụng công nghệ Full-Text Search hoặc tích hợp Elasticsearch nếu tìm kiếm từ khóa phức tạp thay vì dùng câu lệnh `LIKE %keyword%` gây quét

#### c. Phân tích lỗ hổng kiến trúc
1. **Lỗ hổng Kiểm soát Truy cập nghiêm trọng (Broken Access Control):** Dữ liệu kho hàng hàng hóa (thông tin nhạy cảm của doanh nghiệp, số lượng tồn kho, giá cả) bị phơi bày hoàn toàn trên Internet. Kẻ xấu có thể sử dụng các công cụ quét tự động để thu thập dữ liệu (Data Scraping) hoặc khai thác các endpoint nghiệp vụ khác nếu có (như thêm, sửa, xóa sản phẩm).
2. **Không có nhật ký định danh (No Audit Trail):** Do không bắt buộc đăng nhập, hệ thống hoàn toàn không thể ghi nhận được ai, tài khoản nào đã thực hiện hành động truy vấn dữ liệu này, gây bất lợi lớn khi xảy ra sự cố rò rỉ dữ liệu.

---

## PHẦN 2: THỰC THI & TÍCH HỢP SPRING SECURITY (IMPLEMENTATION PLAN)

Để giải quyết triệt để lỗ hổng trên, chúng ta cần thực hiện giải pháp tích hợp **Spring Security 6.x** (phiên bản tiêu chuẩn đi kèm với các bản Spring Boot hiện hành).

### Bước 1: Bổ sung Dependency vào `pom.xml`
Thêm thư viện Spring Security vào quản lý mã nguồn Maven để kích hoạt các cấu hình bảo mật tự động (Auto-configuration) của Spring Boot.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

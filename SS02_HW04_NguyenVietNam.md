# BÁO CÁO BÀI TẬP: LIÊM CHÍNH HỌC THUẬT VÀ KIỂM CHỨNG ĐẦU RA

- **Môn học:** Năng suất lập trình với AI (Lesson 5)
- **Bài tập:** Bài 4 - Liêm chính học thuật và Kiểm chứng đầu ra trong tính toán tài chính
- **Học viên:** Nguyễn Việt Nam
- **Mã số sinh viên:** B24DTCN254

---

## 1. ĐÁP ÁN LỰA CHỌN

**Phương án đúng đắn và tối ưu nhất là: PHƯƠNG ÁN B**

> **Tóm tắt phương án B:** Nhận ra rủi ro sai số tài chính của kiểu `double`. Tự tra cứu tài liệu Java chính thức để tìm giải pháp chuẩn (`BigDecimal`). Thiết kế prompt mới yêu cầu AI tối ưu lại hàm tính lãi sử dụng `BigDecimal` kèm chế độ làm tròn (`RoundingMode`), đồng thời tự mình viết hàm `main` kiểm thử với các giá trị biên để xác minh tính chính xác.

---

## 2. PHÂN TÍCH LẬP LUẬN LÝ DO CHỌN PHƯƠNG ÁN B

Phương án B là phương án duy nhất thể hiện đúng vai trò **"Kiểm duyệt viên"** (Code Reviewer) và tinh thần **"Liêm chính học thuật"** của người học khi ứng dụng AI vào học tập và làm việc thực tế, dựa trên hai khía cạnh:

### a. Tiêu chuẩn kỹ thuật thực tế (Technical Standard)
* **Bản chất của số thực dấu phẩy động (Floating-point):** Kiểu dữ liệu `double` và `float` trong Java tuân theo chuẩn IEEE 754. Chúng biểu diễn các số thực dưới dạng nhị phân, dẫn đến việc không thể biểu diễn chính xác tuyệt đối các số thập phân thông thường (ví dụ: $0.1, 0.2, 0.05$). 
* **Hậu quả trong tài chính:** Trong bài toán tính lãi lũy tiến (lãi kép), sai số làm tròn dù nhỏ ở mỗi chu kỳ (mỗi tháng) sẽ bị nhân cấp số nhân và tích lũy qua thời
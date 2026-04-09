# Lab 01 Answers
## CIA & Risk: Hệ thống lưu điểm

**Họ và tên:** Bùi Đình Mạnh

**MSSV:** 1871020379

**Lớp/Nhóm:** CNTT18-01

---

## 1. Assets
Liệt kê ít nhất 2 assets cần bảo vệ.

- Asset 1:Cơ sở dữ liệu
- Asset 2:Tài khoản giảng viên
- Asset 3 (nếu có):

---

## 2. Mapping CIA
Ghép từng sự cố với CIA.

- Sự cố A ->Ghép với Availability-tính sẵn sàng vì hệ thống không hoạt động khi người dùng cần
- Sự cố B ->Ghép với Integrity-tính toàn vẹn vì dữ liệu đã bị sửa đổi không chính xác
- Sự cố C ->Ghép với Confidentiality-tính bảo mật vì dữ liệu điểm đã bị lộ cho người không có quyền xem

---

## 3. Phân tích sự cố B
- Threat:Ai đó truy cập trái phép vào hệ thống và sửa đổi điểm
- Vulnerability:Mật khẩu yếu hoặc không có hệ thống xác thực 2 lớp
- Mitigation:Triển khai hệ thống xác thực 2 lớp, phân quyền chặt chẽ, ghi log mọi thao tác thay đổi dữ liệu

---

## 4. Reflection
Nếu là quản trị viên hệ thống em sẽ ưu tiên xử lí vấn đề của sự cố B(Integrity) trước.
Vì việc dữ liệu điểm số bị đổi không còn chính xác sẽ làm toàn bộ uy tín của 
hệ thống và nhà trường bị hủy hoại, gây ra hậu quả pháp lý nghiêm trọng hơn so 
với vấn đề hệ thống bị trễ hay thông tin điểm bị rò rỉ ra ngoài. Sau đó mới đến vấn đề thông tin điểm bị rò lộ ra ngoài và cuối cùng mới đến vấn đề hệ thống bị trễ



---

## 5. Bonus Flag
`FIT4012{A-?-B-?-C-?}`

Flag của em:


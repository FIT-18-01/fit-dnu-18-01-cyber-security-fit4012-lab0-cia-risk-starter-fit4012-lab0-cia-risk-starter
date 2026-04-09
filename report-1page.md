# FIT4012 - Report 1 Page
## Lab 01 - CIA & Risk: Hệ thống lưu điểm

### 1. Mục tiêu bài lab
- Nhận diện tài sản cần bảo vệ trong một hệ thống thông tin đơn giản.
- Phân biệt Confidentiality, Integrity, Availability.
- Xác định threat, vulnerability, mitigation.
- Thực hành workflow GitHub cơ bản để nhận và nộp bài.

### 2. Cách làm
- Đọc bối cảnh và xác định các thành phần quan trọng của hệ thống.
- Phân tích từng sự cố theo bộ ba CIA.
- Chọn sự cố B để phân tích sâu hơn theo threat - vulnerability - mitigation.
- Hoàn thiện bài làm trong repo và commit/push lên GitHub.

### 3. Kết quả chính
**Assets:**
- Cơ sở dữ liệu
- Tài khoản giảng viên

**CIA mapping:**
- Sự cố A ->Ghép với Availability-tính sẵn sàng vì hệ thống không hoạt động khi người dùng cần 
- Sự cố B ->Ghép với Integrity-tính toàn vẹn vì dữ liệu đã bị sửa đổi không chính xác 
- Sự cố C ->Ghép với Confidentiality-tính bảo mật vì dữ liệu điểm đã bị lộ cho người không có quyền 

**Phân tích sự cố B:**
- Threat:Ai đó truy cập trái phép vào hệ thống và sửa đổi điểm 
- Vulnerability:Mật khẩu yếu hoặc không có hệ thống xác thực 2 lớp 
- Mitigation:Triển khai hệ thống xác thực 2 lớp, phân quyền chặt chẽ, ghi log mọi thao tác thay đổi dữ liệu 

### 4. Kết luận ngắn
(4-6 dòng: em học được gì từ bài lab này, phần nào khó nhất, điều gì cần chú ý khi phân tích một sự cố an toàn thông tin.)
Em học được từ bài lab0 này cách sử dụng Github để làm việc một cách có logic và chặt chẽ, em cũng học được về cách sử dụng CIA với Threat-Vulnerability-Mitigation để phân tích một hệ thống bảo mật một cách cơ bản và học được cách nhận diện tài sản cần bảo vệ trong 1 hệ thống thông tin, đối với em phần khó nhất là phần cân nhắc ưu tiên nên xử lý sự cố nào trước trong hệ thống. Theo em điều ta cần chú ý khi phần tích 1 sự cố an toàn thông tin là không chỉ nên nhìn bề nổi mà còn phải tìm vào gốc các lỗ hỏng để tránh có thể tái diễn sự cố trong tương lai.

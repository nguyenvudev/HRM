Hệ thống quản lý nhân sự (Human Resource Management) toàn diện, được xây dựng với kiến trúc full-stack sử dụng Spring Boot (backend) và React (frontend).

Mục Lục

Giới Thiệu
Tính Năng
Công Nghệ Sử Dụng
Cấu Trúc Dự Án
Yêu Cầu Hệ Thống
Cài Đặt & Chạy
Cấu Hình
API Documentation
Đóng Góp

Giới Thiệu
HRM là ứng dụng web hỗ trợ doanh nghiệp quản lý toàn bộ quy trình nhân sự — từ thông tin nhân viên, phòng ban, chấm công, đến tính lương và đánh giá hiệu suất. Hệ thống được thiết kế với giao diện thân thiện, dễ sử dụng cho cả quản lý lẫn nhân viên.

Tính Năng
Quản Lý Nhân Viên

Thêm, sửa, xóa thông tin nhân viên
Quản lý hồ sơ cá nhân, hợp đồng lao động
Phân quyền theo vai trò (Admin, HR, Nhân viên)

Chấm Công & Nghỉ Phép

Theo dõi giờ vào/ra hàng ngày
Quản lý đơn xin nghỉ phép, phê duyệt online
Báo cáo chấm công theo tháng/quý

Tính Lương

Tự động tính lương dựa trên bảng công
Quản lý phụ cấp, thưởng, khấu trừ
Xuất bảng lương PDF

Báo Cáo & Thống Kê

Dashboard tổng quan nhân sự
Biểu đồ phân tích theo phòng ban, thời gian
Xuất báo cáo Excel/PDF

🛠️ Công Nghệ Sử Dụng
Backend
Công nghệPhiên bảnMô tảJava17+Ngôn ngữ lập trình chínhSpring Boot3.xFramework backendSpring Security6.xXác thực & phân quyền (JWT)Spring Data JPA3.xORM / truy cập databaseMySQL8.xCơ sở dữ liệuMaven3.xQuản lý dependencies
Frontend
Công nghệPhiên bảnMô tảReact18.xUI frameworkJavaScript (ES6+)—Ngôn ngữ lập trìnhAxios—Gọi HTTP APIReact Router—Điều hướng trang

Cấu Trúc Dự Án
HRM/
├── BE/ # Backend (Spring Boot)
│ ├── src/
│ │ ├── main/
│ │ │ ├── java/
│ │ │ │ └── com/hrm/
│ │ │ │ ├── controller/ # REST Controllers
│ │ │ │ ├── service/ # Business Logic
│ │ │ │ ├── repository/ # Data Access Layer
│ │ │ │ ├── model/ # Entity / DTO
│ │ │ │ └── config/ # Cấu hình Spring
│ │ │ └── resources/
│ │ │ └── application.properties
│ │ └── test/
│ └── pom.xml
│
├── FE/ # Frontend (React)
│ ├── public/
│ ├── src/
│ │ ├── components/ # Các component dùng chung
│ │ ├── pages/ # Các trang chính
│ │ ├── services/ # Gọi API
│ │ ├── hooks/ # Custom hooks
│ │ └── App.js
│ └── package.json
│
└── README.md

Yêu Cầu Hệ Thống
Trước khi cài đặt, đảm bảo máy bạn đã có:

Java 17 trở lên
Maven 3.6+
Node.js 16+ và npm 8+
MySQL 8.0+

Cài Đặt & Chạy

1. Clone dự án
   bashgit clone https://github.com/nguyenvudev/HRM.git
   cd HRM
2. Cài đặt Database
   Tạo database mới:
   sqlCREATE DATABASE hrm_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
3. Chạy Backend
   bashcd BE

# Cấu hình database trong src/main/resources/application.properties

# (xem phần Cấu Hình bên dưới)

# Build và chạy

mvn clean install
mvn spring-boot:run
Backend sẽ chạy tại: http://localhost:8080 4. Chạy Frontend
bashcd FE

# Cài đặt dependencies

npm install

# Chạy development server

npm start
Frontend sẽ chạy tại: http://localhost:3000

⚙️ Cấu Hình
Chỉnh sửa file BE/src/main/resources/application.properties:
properties# Database
spring.datasource.url=jdbc:mysql://localhost:3306/hrm_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update

# JWT Secret

jwt.secret=your_jwt_secret_key
jwt.expiration=86400000

# Server

server.port=8080
Chỉnh sửa URL API trong frontend (file .env hoặc src/services/):
envREACT_APP_API_URL=http://localhost:8080/api

API Documentation
Sau khi chạy backend, truy cập Swagger UI để xem tài liệu API:
http://localhost:8080/swagger-ui.html
Một số endpoint chính:
MethodEndpointMô tảPOST/api/auth/loginĐăng nhậpGET/api/employeesDanh sách nhân viênPOST/api/employeesThêm nhân viênPUT/api/employees/{id}Cập nhật nhân viênDELETE/api/employees/{id}Xóa nhân viênGET/api/attendanceDữ liệu chấm côngGET/api/payrollBảng lương

Đóng Góp
Mọi đóng góp đều được chào đón! Để đóng góp:

Fork dự án
Tạo branch tính năng mới (git checkout -b feature/ten-tinh-nang)
Commit thay đổi (git commit -m 'Thêm tính năng X')
Push lên branch (git push origin feature/ten-tinh-nang)
Mở Pull Request

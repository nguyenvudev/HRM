# HRM - He Thong Quan Ly Nhan Su

[![Java](https://img.shields.io/badge/Java-17+-orange?logo=java)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?logo=springboot)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.x-blue?logo=react)](https://reactjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

He thong quan ly nhan su (Human Resource Management) toan dien, duoc xay dung voi kien truc full-stack su dung **Spring Boot** (backend) va **React** (frontend).

---

## Muc Luc

- [Gioi Thieu](#gioi-thieu)
- [Tinh Nang](#tinh-nang)
- [Cong Nghe Su Dung](#cong-nghe-su-dung)
- [Cau Truc Du An](#cau-truc-du-an)
- [Yeu Cau He Thong](#yeu-cau-he-thong)
- [Cai Dat va Chay](#cai-dat-va-chay)
- [Cau Hinh](#cau-hinh)
- [API Documentation](#api-documentation)
- [Dong Gop](#dong-gop)

---

## Gioi Thieu

HRM la ung dung web ho tro doanh nghiep quan ly toan bo quy trinh nhan su — tu thong tin nhan vien, cham cong, den tinh luong va danh gia hieu suat. He thong duoc thiet ke voi giao dien than thien, de su dung cho ca quan ly lan nhan vien.

---

## Tinh Nang

### Quan Ly Nhan Vien

- Them, sua, xoa thong tin nhan vien
- Quan ly ho so ca nhan, hop dong lao dong
- Phan quyen theo vai tro (Admin, HR, Nhan vien)

### Cham Cong va Nghi Phep

- Theo doi gio vao/ra hang ngay
- Quan ly don xin nghi phep, phe duyet online
- Bao cao cham cong theo thang/quy

### Tinh Luong

- Tu dong tinh luong dua tren bang cong
- Quan ly phu cap, thuong, khau tru
- Xuat bang luong PDF

### Bao Cao va Thong Ke

- Dashboard tong quan nhan su
- Bieu do phan tich theo thoi gian
- Xuat bao cao Excel/PDF

---

## Cong Nghe Su Dung

### Backend

| Cong nghe       | Phien ban | Mo ta                       |
| --------------- | --------- | --------------------------- |
| Java            | 17+       | Ngon ngu lap trinh chinh    |
| Spring Boot     | 3.x       | Framework backend           |
| Spring Security | 6.x       | Xac thuc & phan quyen (JWT) |
| Spring Data JPA | 3.x       | ORM / truy cap database     |
| MySQL           | 8.x       | Co so du lieu               |
| Maven           | 3.x       | Quan ly dependencies        |

### Frontend

| Cong nghe         | Phien ban | Mo ta              |
| ----------------- | --------- | ------------------ |
| React             | 18.x      | UI framework       |
| JavaScript (ES6+) | -         | Ngon ngu lap trinh |
| Axios             | -         | Goi HTTP API       |
| React Router      | -         | Dieu huong trang   |

---

## Cau Truc Du An

```
HRM/
├── BE/                         # Backend (Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/hrm/
│   │   │   │       ├── controller/    # REST Controllers
│   │   │   │       ├── service/       # Business Logic
│   │   │   │       ├── repository/    # Data Access Layer
│   │   │   │       ├── model/         # Entity / DTO
│   │   │   │       └── config/        # Cau hinh Spring
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   └── pom.xml
│
├── FE/                         # Frontend (React)
│   ├── public/
│   ├── src/
│   │   ├── components/         # Cac component dung chung
│   │   ├── pages/              # Cac trang chinh
│   │   ├── services/           # Goi API
│   │   ├── hooks/              # Custom hooks
│   │   └── App.js
│   └── package.json
│
└── README.md
```

---

## Yeu Cau He Thong

Truoc khi cai dat, dam bao may ban da co:

- **Java** 17 tro len
- **Maven** 3.6+
- **Node.js** 16+ va **npm** 8+
- **MySQL** 8.0+

---

## Cai Dat va Chay

### 1. Clone du an

```bash
git clone https://github.com/nguyenvudev/HRM.git
cd HRM
```

### 2. Cai dat Database

Tao database moi:

```sql
CREATE DATABASE hrm_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 3. Chay Backend

```bash
cd BE
mvn clean install
mvn spring-boot:run
```

Backend se chay tai: `http://localhost:8080`

### 4. Chay Frontend

```bash
cd FE
npm install
npm start
```

Frontend se chay tai: `http://localhost:3000`

---

## Cau Hinh

Chinh sua file `BE/src/main/resources/application.properties`:

```properties
# Database
spring.datasource.url=jdbc:mysql://localhost:3306/hrm_db
spring.datasource.username=your_username
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update

# JWT
jwt.secret=your_jwt_secret_key
jwt.expiration=86400000

# Server
server.port=8080
```

Cau hinh URL API trong frontend (file `.env`):

```env
REACT_APP_API_URL=http://localhost:8080/api
```

---

## API Documentation

Sau khi chay backend, truy cap Swagger UI:

```
http://localhost:8080/swagger-ui.html
```

Mot so endpoint chinh:

| Method | Endpoint              | Mo ta               |
| ------ | --------------------- | ------------------- |
| POST   | `/api/auth/login`     | Dang nhap           |
| GET    | `/api/employees`      | Danh sach nhan vien |
| POST   | `/api/employees`      | Them nhan vien      |
| PUT    | `/api/employees/{id}` | Cap nhat nhan vien  |
| DELETE | `/api/employees/{id}` | Xoa nhan vien       |
| GET    | `/api/attendance`     | Du lieu cham cong   |
| GET    | `/api/payroll`        | Bang luong          |

---

## Dong Gop

Moi dong gop deu duoc chao don! De dong gop:

1. Fork du an
2. Tao branch tinh nang moi (`git checkout -b feature/ten-tinh-nang`)
3. Commit thay doi (`git commit -m 'Them tinh nang X'`)
4. Push len branch (`git push origin feature/ten-tinh-nang`)
5. Mo Pull Request

---

## Tac Gia

**Nguyen Vu** — [@nguyenvudev](https://github.com/nguyenvudev)

---

## Giay Phep

Du an nay duoc phan phoi theo giay phep MIT. Xem file [LICENSE](LICENSE) de biet them chi tiet.

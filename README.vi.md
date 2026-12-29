# Hệ thống Quản lý Hiệu thuốc — Kiến trúc Phân tán Client-Server

<p align="center">
  <a href="README.md">🇺🇸 English</a> | <strong>🇻🇳 Tiếng Việt</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Maven-Multi--Module-C71A36?style=flat&logo=apachemaven&logoColor=white" alt="Maven Multi-Module" />
  <img src="https://img.shields.io/badge/Hibernate-7.0%20%7C%20JPA%203.2-59666C?style=flat&logo=hibernate&logoColor=white" alt="Hibernate 7" />
  <img src="https://img.shields.io/badge/PostgreSQL-16%2B-336791?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Transport-TCP%20Socket%20RPC-0A66C2?style=flat" alt="Custom TCP RPC" />
  <img src="https://img.shields.io/badge/Concurrency-Virtual%20Threads-2EA44F?style=flat" alt="Virtual Threads" />
</p>

> Phiên bản tái cấu trúc sang **kiến trúc phân tán Client-Server** của Hệ thống Quản lý Hiệu thuốc chuẩn GPP, xây dựng từ đầu bằng **Java 21 thuần** — nổi bật với **Custom TCP Socket RPC** (Java Dynamic Proxy), **Java 21 Virtual Threads** kết hợp cơ chế Backpressure (`Semaphore`), **RBAC Middleware theo Annotation**, và **Transaction Engine tự xây dựng trên Hibernate 7 / JPA 3.2**.

> [!NOTE]
> Repository này là **bản nâng cấp kiến trúc phân tán (V2)** tập trung vào thiết kế hệ thống và backend. Để xem bản **V1 Monolithic Desktop** đã hoàn thiện giao diện (ảnh demo UI, quy trình POS, xuất kho FEFO và hướng dẫn sử dụng), xem tại [pharmacy-management-java-public](https://github.com/BuiTrungKien333/pharmacy-management-java-public).

---

## 1. Tiến hóa Kiến trúc: V1 (Monolith) vs. V2 (Distributed)

| Tiêu chí | V1 — Monolithic Standalone | V2 — Distributed Client-Server (Repo này) |
| :--- | :--- | :--- |
| **Mô hình triển khai** | 2-tier Fat Client (Swing → SQL Server) | 3-tier Client-Server (`Client` ↔ `RPC Server` ↔ `PostgreSQL`) |
| **Tổ chức dự án** | 1 module Maven đơn lẻ | **Maven Multi-Module** (`pharmacy-shared`, `pharmacy-server`, `pharmacy-client`) |
| **Giao tiếp mạng** | Client kết nối trực tiếp JDBC tới DB | **Persistent TCP Socket** + **Custom Dynamic Proxy RPC** |
| **Xử lý đồng thời** | Đơn tiến trình Desktop UI | **Java 21 Virtual Threads** (có fallback `ThreadPoolExecutor`) + **Semaphore Backpressure** |
| **Bảo mật & Phân quyền** | Kiểm tra phía Client; lộ cấu hình DB ở máy trạm | **`@RequirePermissions` RBAC Interceptor** phía Server + `ThreadLocal` `SecurityContextHolder`; cô lập hoàn toàn DB |
| **Truy cập dữ liệu** | Raw JDBC (`mssql-jdbc`) | **Hibernate ORM 7.0 (JPA 3.2)** + **HikariCP** + **`JpaTransactionTemplate`** |
| **Giám sát & Vận hành** | Log văn bản cơ bản | Structured Logging (`event=... key=value`) + **Graceful Shutdown Hook** |

---

## 2. Tổng quan Kiến trúc Hệ thống

### Kiến trúc Tổng thể

![Tổng quan Kiến trúc Hệ thống](docs/diagrams/system-architecture.png)

### Quan hệ Phụ thuộc giữa các Module Maven

```mermaid
flowchart LR
    CLIENT["pharmacy-client\nThin Client & RPC Proxy"] --> SHARED["pharmacy-shared\nContracts, DTOs, AppConfig"]
    SERVER["pharmacy-server\nTCP Server, RBAC, JPA, Services"] --> SHARED
```

- **`pharmacy-shared`**: Chứa hợp đồng giao tiếp dùng chung gồm toàn bộ 10 Service Interfaces (`AuthService`, `SellService`, `InvoiceService`, `RefundService`, `MedicineService`, `BatchService`, `DashboardService`, ...), gói tin RPC (`RpcRequest`, `RpcResponse`), DTOs và `AppConfig`.
- **`pharmacy-server`**: Application Server đảm nhiệm tầng mạng TCP, kiểm soát phân quyền, xử lý nghiệp vụ, quản lý transaction và kết nối PostgreSQL.
- **`pharmacy-client`**: Thin Client gọi nghiệp vụ hoàn toàn qua Dynamic Proxy — không chứa driver hay thông tin kết nối Database.

---

## 3. Điểm nhấn Kỹ thuật Cốt lõi

### 3.1. Custom TCP RPC & Java Dynamic Proxy
Xây dựng cơ chế Remote Procedure Call thuần Java Core (không dùng Spring hay gRPC):
- **Client Dynamic Proxy (`RpcFactory`)**: Dùng `java.lang.reflect.Proxy` cho phép Client gọi hàm từ xa như gọi hàm nội bộ, tự động đóng gói `RpcRequest` và re-throw Exception từ Server.
- **Reflection Dispatcher (`ClientHandler`)**: Tra cứu service trong `serviceRegistry`, kiểm tra phân quyền, thực thi qua Reflection và chuẩn hóa mã phản hồi (`200`, `400`, `403`, `404`, `500`, `503`).

```java
RpcFactory factory = new RpcFactory(connection);
AuthService authService = factory.createService(AuthService.class);
boolean ok = authService.login("ALA010001", "123"); // Gọi từ xa qua TCP RPC
```

![Vòng đời RPC Request & RBAC](docs/diagrams/rpc-sequence.png)

### 3.2. Xử lý Đồng thời, Backpressure & Vận hành
- **Cơ chế thực thi kép (`PharmacySocketServer`)**: Chuyển đổi linh hoạt qua cấu hình giữa **Java 21 Virtual Threads** (`newVirtualThreadPerTaskExecutor`) cho blocking Socket I/O và **Bounded `ThreadPoolExecutor`** (`LinkedBlockingQueue` + `AbortPolicy`).
- **Kiểm soát quá tải & Tối ưu TCP**: `Semaphore` giới hạn phiên đồng thời (mặc định `500`, quá tải trả nhanh `503 Server Busy`); tối ưu socket với `TCP_NODELAY`, `SO_KEEPALIVE` và `SO_REUSEADDR`.
- **Tách I/O chậm khỏi DB Transaction**: `AuthServiceImpl.forgotPassword()` commit OTP trước rồi đẩy việc gửi email SMTP sang `Thread.startVirtualThread(...)` độc lập — tránh giữ connection HikariCP khi chờ mạng.
- **Observability & Graceful Shutdown**: Structured logging định dạng `event=... key=value` (`SLF4J` + `Logback`) kèm JVM shutdown hook chờ luồng hoàn tất và đóng sạch `EntityManagerFactory` cùng `HikariDataSource`.

### 3.3. Declarative RBAC Security Middleware
- **Phân quyền bằng Annotation**: `@RequirePermissions({"..."})` được `ClientHandler` kiểm tra tự động trước khi invoke (hỗ trợ gắn trên cả lớp implement và interface).
- **Session Context chống Memory Leak**: `SecurityContextHolder` gắn tập quyền (`Employee` → `Role` → `Permission`) vào `ThreadLocal` của luồng phiên và luôn gọi `clear()` trong `finally` khi ngắt kết nối.
- **Bảo mật xác thực**: Băm mật khẩu bằng `BCrypt` (`PasswordHasher`), sinh OTP 6 chữ số bằng `SecureRandom` (`OTPUtil`, hiệu lực 300s) và kiểm tra khóa tài khoản.

### 3.4. Tầng Persistence & Quản lý Transaction
- **Transaction Template (`JpaTransactionTemplate`)**: Đóng gói trọn vòng đời `EntityManager` (`begin`, `commit`, `rollbackQuietly`, `close`) qua functional callback — triệt tiêu boilerplate và lỗi rò rỉ kết nối.
- **Lazy Singleton an toàn đa luồng (`HibernateUtil`)**: Mẫu *Initialization-on-Demand Holder* (`LazyHolder`) nạp `HikariDataSource` (`nonJtaDataSource`) vào Hibernate 7 (JPA 3.2) và fail-fast nếu lỗi DB lúc khởi động.
- **Chuẩn hóa Entity (`BaseEntity`)**: Lớp cha `@MappedSuperclass` tích hợp audit timestamps, sẵn sàng soft-delete (`deletedAt`) và `equals()`/`hashCode()` an toàn với `HibernateProxy`.

```java
return JpaTransactionTemplate.execute(em -> {
    Account account = accountRepository.findByUsername(em, username);
    // ... xác thực & nạp quyền RBAC; tự động commit hoặc rollback khi có lỗi
    return true;
});
```

---

## 4. Cấu trúc Dự án

```text
pharmacy-system/
├── pom.xml                                     # Parent POM (Java 21, quản lý các module)
├── pharmacy-shared/                            # Hợp đồng & giao thức dùng chung
│   └── src/main/java/com/pharmacy/shared/
│       ├── config/AppConfig.java               # Đọc cấu hình từ application.properties
│       ├── dto/request/                        # RpcRequest & các DTO request nghiệp vụ
│       ├── dto/response/                       # RpcResponse & các DTO response nghiệp vụ
│       ├── service/                            # 10 RPC Service Interfaces (Auth, Sell, Invoice, Refund, Batch, ...)
│       └── util/                               # Pagination & các enum dùng chung
├── pharmacy-server/                            # Application Server (Shaded JAR)
│   └── src/main/
│       ├── java/com/pharmacy/
│       │   ├── app/ServerApp.java              # Khởi chạy Server, Service Registry, Shutdown Hook
│       │   ├── network/                        # PharmacySocketServer, ClientHandler
│       │   ├── config/                         # @RequirePermissions, SecurityContextHolder, PasswordHasher
│       │   ├── persistence/                    # JpaTransactionTemplate, JpaTransactionCallback
│       │   ├── entity/                         # BaseEntity + 15 JPA domain entities
│       │   ├── repository/                     # 14 JPA Repositories (Account, Sell, Invoice, Batch, ...)
│       │   ├── service/impl/                   # 10 Service implementations
│       │   ├── mapper/                         # MapStruct mappers Entity <-> DTO
│       │   └── util/                           # HibernateUtil, EmailUtil, OTPUtil, TemplateUtil
│       └── resources/
│           ├── META-INF/persistence.xml        # Cấu hình JPA 3.2 persistence unit
│           ├── templates/                      # HTML email templates
│           ├── application.properties.example  # File mẫu cấu hình Server, DB, HikariCP, SMTP
│           └── logback.xml                     # Cấu hình Logback
└── pharmacy-client/                            # Thin Desktop Client (Shaded JAR)
    └── src/main/
        ├── java/com/pharmacy/
        │   ├── app/ClientApp.java              # Điểm khởi chạy ứng dụng Desktop
        │   ├── network/                        # ServerConnection, RpcFactory (Dynamic Proxy)
        │   ├── controller/                     # MVC controllers
        │   ├── view/                           # Giao diện Swing + FlatLaf (POS, Hóa đơn, Trả hàng, Kho, Dashboard)
        │   └── util/                           # ClientSecurityContext, QRGenerator, UIUtils
        └── resources/
            ├── application.properties.example  # File mẫu địa chỉ host & port của Server
            └── logback.xml
```

---

## 5. Công nghệ Sử dụng

| Tầng | Công nghệ / Thư viện | Phiên bản | Vai trò |
| :--- | :--- | :--- | :--- |
| **Runtime** | Java (OpenJDK) | 21 | Virtual Threads, Dynamic Proxy, Reflection |
| **Build Tool** | Apache Maven | 3.9+ | Quản lý dự án đa module & thư viện |
| **Cơ sở dữ liệu** | PostgreSQL (`postgresql`) | 42.7.8 | Lưu trữ dữ liệu quan hệ tập trung |
| **ORM / JPA** | Hibernate ORM (`hibernate-core`) | 7.0.4.Final | Ánh xạ Entity JPA 3.2 & quản lý schema |
| **Connection Pool** | HikariCP | 6.3.0 | JDBC Connection Pooling hiệu năng cao |
| **Mapping & JSON** | MapStruct / Jackson Databind | 1.5.5 / 3.1.0 | Mapping DTO lúc biên dịch & xử lý JSON |
| **Bảo mật** | jBCrypt | 0.4 | Băm mật khẩu an toàn |
| **Gửi Email** | Jakarta Mail + Angus Mail | 2.1.3 / 2.0.3 | Gửi email HTML OTP bất đồng bộ |
| **Logging** | SLF4J + Logback | 2.0.13 / 1.5.6 | Structured event logging |
| **Desktop UI** | Java Swing + FlatLaf / MigLayout | 3.5.4 / 11.4 | Giao diện POS & quản trị hiện đại |
| **Mã vạch & Báo cáo** | ZXing / JFreeChart / Apache POI | 3.5.3 / 1.5.3 / 5.4.1 | QR/Barcode, biểu đồ & xuất Excel |
| **Tiện ích & Đóng gói** | Lombok / Maven Shade | 1.18.38 / 3.5.2 | Giảm boilerplate & đóng gói fat JAR |

---

## 6. Phạm vi Nghiệp vụ (Domain Model)

Server mô hình hóa **16 JPA Entities** phục vụ đầy đủ nghiệp vụ quản lý nhà thuốc chuẩn GPP (kế thừa từ [bản V1](https://github.com/BuiTrungKien333/pharmacy-management-java-public)):
- **Tài khoản & Phân quyền (RBAC):** `Account`, `Employee`, `Role`, `Permission`, `Store`
- **Kho & Xuất kho FEFO:** `Medicine`, `Batch`, `Supplier`
- **Bán hàng & Đổi trả:** `Invoice`, `InvoiceDetail`, `InvoiceReturn`, `InvoiceDetailReturn`, `Customer`, `CustomerRank`, `Voucher`

---

## 7. Cấu hình & Hướng dẫn Chạy

### Yêu cầu môi trường
- **JDK 21+**
- **Apache Maven 3.9+**
- **PostgreSQL 14+**

### Cấu hình cơ bản

Sao chép file `application.properties.example` thành `application.properties` ở cả `pharmacy-server` và `pharmacy-client`, sau đó điền thông số cục bộ:

**Server** (`pharmacy-server/src/main/resources/application.properties`):

```properties
server.port=8888
server.use_virtual_threads=true
server.max_concurrent_sessions=500

db.url=jdbc:postgresql://localhost:5432/pharmacy_db_v1
db.user=YOUR_DB_USER
db.password=YOUR_DB_PASSWORD

mail.smtp.host=smtp.gmail.com
mail.user=your-email@example.com
mail.password=YOUR_SMTP_APP_PASSWORD
```

**Client** (`pharmacy-client/src/main/resources/application.properties`):

```properties
server.host=127.0.0.1
server.port=8888
```

> [!WARNING]
> Không commit mật khẩu Database hoặc SMTP App Password thật lên Git.

### Các bước Build & Chạy

1. **Clone và build toàn bộ các module:**
   ```bash
   git clone https://github.com/BuiTrungKien333/pharmacy_management_distributed_systems.git
   cd pharmacy_management_distributed_systems
   mvn clean install
   ```
2. **Tạo database** `pharmacy_db_v1` trên PostgreSQL (Hibernate `hbm2ddl.auto=update` sẽ tự động tạo bảng khi Server khởi chạy).
3. **Khởi động Server:** Chạy `com.pharmacy.app.ServerApp` (hoặc `java -jar pharmacy-server/target/pharmacy-server-1.0-SNAPSHOT.jar`).
4. **Khởi động Client:** Chạy `com.pharmacy.app.ClientApp` (hoặc `java -jar pharmacy-client/target/pharmacy-client-1.0-SNAPSHOT.jar`).

---

## 8. Tác giả & Giấy phép

- **Tác giả:** Bùi Trung Kiên — Đại học Công nghiệp TP.HCM (IUH)
- **GitHub:** [@BuiTrungKien333](https://github.com/BuiTrungKien333)
- **Email:** [buitrungkien2005qng@gmail.com](mailto:buitrungkien2005qng@gmail.com)
- **Giấy phép:** MIT

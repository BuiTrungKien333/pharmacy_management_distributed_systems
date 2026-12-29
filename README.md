# Pharmacy Management System — Distributed Client-Server Architecture

<p align="center">
  <strong>🇺🇸 English</strong> | <a href="README.vi.md">🇻🇳 Tiếng Việt</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=flat&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Maven-Multi--Module-C71A36?style=flat&logo=apachemaven&logoColor=white" alt="Maven Multi-Module" />
  <img src="https://img.shields.io/badge/Hibernate-7.0%20%7C%20JPA%203.2-59666C?style=flat&logo=hibernate&logoColor=white" alt="Hibernate 7" />
  <img src="https://img.shields.io/badge/PostgreSQL-16%2B-336791?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Transport-TCP%20Socket%20RPC-0A66C2?style=flat" alt="Custom TCP RPC" />
  <img src="https://img.shields.io/badge/Concurrency-Virtual%20Threads-2EA44F?style=flat" alt="Virtual Threads" />
</p>

> A **distributed Client-Server** re-architecture of the GPP-compliant Pharmacy Management System, built from scratch in **pure Java 21** — featuring a custom **TCP Socket RPC framework** (Java Dynamic Proxy), **Java 21 Virtual Threads** with Semaphore-based backpressure, **annotation-driven RBAC middleware**, and a **programmatic JPA/Hibernate 7 transaction engine**.

> [!NOTE]
> This repository is the **V2 distributed upgrade** focusing on system architecture and backend engineering. For the completed **V1 Monolithic Desktop** edition (UI screenshots, POS, FEFO inventory workflows, and user guide), see [pharmacy-management-java-public](https://github.com/BuiTrungKien333/pharmacy-management-java-public).

---

## 1. Architectural Evolution: V1 (Monolith) vs. V2 (Distributed)

| Aspect | V1 — Monolithic Standalone | V2 — Distributed Client-Server (This Repo) |
| :--- | :--- | :--- |
| **Topology** | 2-tier fat client (Swing → SQL Server) | 3-tier Client-Server (`Client` ↔ `RPC Server` ↔ `PostgreSQL`) |
| **Packaging** | Single Maven module | **Maven Multi-Module** (`pharmacy-shared`, `pharmacy-server`, `pharmacy-client`) |
| **Transport & Remoting** | Direct JDBC from client machine | **Persistent TCP Socket** + Custom **Dynamic Proxy RPC** |
| **Concurrency Model** | Single desktop UI process | **Java 21 Virtual Threads** (toggleable to bounded `ThreadPoolExecutor`) + **Semaphore Backpressure** |
| **Security & Access Control** | Client-side checks; DB credentials on client | Server-side **`@RequirePermissions` RBAC Interceptor** + `ThreadLocal` `SecurityContextHolder`; DB fully isolated |
| **Data Access & Transactions** | Raw JDBC (`mssql-jdbc`) | **Hibernate ORM 7.0 (JPA 3.2)** + **HikariCP** + Custom **`JpaTransactionTemplate`** |
| **Observability** | Basic console/file logs | Structured `key=value` event logging (`SLF4J` + `Logback`) + **Graceful Shutdown Hook** |

---

## 2. System Architecture

### High-Level Topology

![System Architecture Overview](docs/diagrams/system-architecture.png)

### Maven Module Dependency Graph

```mermaid
flowchart LR
    CLIENT["pharmacy-client\nThin Client & RPC Proxy"] --> SHARED["pharmacy-shared\nContracts, DTOs, AppConfig"]
    SERVER["pharmacy-server\nTCP Server, RBAC, JPA, Services"] --> SHARED
```

- **`pharmacy-shared`**: Single source of truth for all 10 remote service interfaces (`AuthService`, `SellService`, `InvoiceService`, `RefundService`, `MedicineService`, `BatchService`, `DashboardService`, ...), wire envelopes (`RpcRequest`, `RpcResponse`), DTOs, and `AppConfig`.
- **`pharmacy-server`**: Headless application server hosting socket networking, security enforcement, business logic, JPA entities, and database pooling.
- **`pharmacy-client`**: Thin client communicating exclusively through dynamically generated service proxies — zero database drivers or credentials on client machines.

---

## 3. Core Engineering Highlights

### 3.1. Custom TCP RPC & Java Dynamic Proxy
Built in pure Java Core (no Spring or gRPC) to demonstrate remoting mechanics end to end:
- **Transparent Client Proxy (`RpcFactory`)**: Uses `java.lang.reflect.Proxy` so callers invoke remote services like local methods while transparently streaming `RpcRequest` and re-throwing remote exceptions.
- **Reflection Dispatcher (`ClientHandler`)**: Resolves services from `serviceRegistry`, enforces RBAC annotations, invokes methods reflectively, and maps outcomes to standardized status codes (`200`, `400`, `403`, `404`, `500`, `503`).

```java
RpcFactory factory = new RpcFactory(connection);
AuthService authService = factory.createService(AuthService.class);
boolean ok = authService.login("ALA010001", "123"); // Transparent TCP RPC call
```

![RPC Request & RBAC Lifecycle](docs/diagrams/rpc-sequence.png)

### 3.2. Concurrency, Backpressure & Resilience
- **Dual Execution Model (`PharmacySocketServer`)**: Toggleable via config between **Java 21 Virtual Threads** (`newVirtualThreadPerTaskExecutor`) for blocking session I/O and a **bounded `ThreadPoolExecutor`** (`LinkedBlockingQueue` + `AbortPolicy`).
- **Admission Control & Socket Tuning**: `Semaphore` caps concurrent sessions (default `500`, failing fast with `503 Server Busy`); sockets apply `TCP_NODELAY`, `SO_KEEPALIVE`, and `SO_REUSEADDR`.
- **Non-Blocking I/O Outside DB TX**: `AuthServiceImpl.forgotPassword()` commits the OTP transaction immediately, then dispatches SMTP mail on a detached `Thread.startVirtualThread(...)` so slow network I/O never holds HikariCP connections.
- **Observability & Graceful Shutdown**: Structured `event=... key=value` logging (`SLF4J` + `Logback`) paired with a JVM shutdown hook that drains active threads and closes `EntityManagerFactory` and `HikariDataSource`.

### 3.3. Declarative RBAC Security Middleware
- **Annotation Interceptor**: `@RequirePermissions({"..."})` is validated in `ClientHandler` (supporting both implementation and interface methods) prior to reflective execution.
- **Leak-Safe Session Context**: `SecurityContextHolder` binds authenticated permissions (`Employee` → `Role` → `Permission`) to the session's `ThreadLocal`, always invoking `clear()` inside `finally` on socket close.
- **Credential Hardening**: `BCrypt` password hashing (`PasswordHasher`), `SecureRandom` 6-digit OTPs (`OTPUtil`, 300s TTL), and account lock checks.

### 3.4. Persistence & Programmatic Transaction Engine
- **Transaction Template (`JpaTransactionTemplate`)**: Encapsulates `EntityManager` lifecycle (`begin`, `commit`, `rollbackQuietly`, `close`) via a functional callback — eliminating JDBC/JPA boilerplate.
- **Thread-Safe Lazy Init (`HibernateUtil`)**: Initialization-on-Demand Holder (`LazyHolder`) injects a tuned `HikariDataSource` (`nonJtaDataSource`) into Hibernate 7 (JPA 3.2) with fail-fast startup.
- **JPA Entity Foundation (`BaseEntity`)**: Shared `@MappedSuperclass` providing audit timestamps, soft-delete readiness (`deletedAt`), and `HibernateProxy`-safe `equals()`/`hashCode()`.

```java
return JpaTransactionTemplate.execute(em -> {
    Account account = accountRepository.findByUsername(em, username);
    // ... verify credentials & load RBAC permissions; auto-commit or rollback on error
    return true;
});
```

---

## 4. Project Structure

```text
pharmacy-system/
├── pom.xml                                     # Parent POM (Java 21, module aggregation)
├── pharmacy-shared/                            # Shared contracts & protocol
│   └── src/main/java/com/pharmacy/shared/
│       ├── config/AppConfig.java               # Classpath & external properties loader
│       ├── dto/request/                        # RpcRequest & domain request DTOs
│       ├── dto/response/                       # RpcResponse & domain response DTOs
│       ├── service/                            # 10 RPC Service interfaces (Auth, Sell, Invoice, Refund, Batch, ...)
│       └── util/                               # Pagination & shared domain enums
├── pharmacy-server/                            # Application Server (Shaded JAR)
│   └── src/main/
│       ├── java/com/pharmacy/
│       │   ├── app/ServerApp.java              # Bootstrap, Service Registry, Shutdown Hook
│       │   ├── network/                        # PharmacySocketServer, ClientHandler
│       │   ├── config/                         # @RequirePermissions, SecurityContextHolder, PasswordHasher
│       │   ├── persistence/                    # JpaTransactionTemplate, JpaTransactionCallback
│       │   ├── entity/                         # BaseEntity + 15 JPA domain entities
│       │   ├── repository/                     # 14 JPA Repositories (Account, Sell, Invoice, Batch, ...)
│       │   ├── service/impl/                   # 10 Service implementations
│       │   ├── mapper/                         # MapStruct entity-DTO mappers
│       │   └── util/                           # HibernateUtil, EmailUtil, OTPUtil, TemplateUtil
│       └── resources/
│           ├── META-INF/persistence.xml        # JPA 3.2 persistence unit
│           ├── templates/                      # HTML email templates
│           ├── application.properties.example  # Server, DB, HikariCP, SMTP template
│           └── logback.xml                     # Structured logging config
└── pharmacy-client/                            # Thin Desktop Client (Shaded JAR)
    └── src/main/
        ├── java/com/pharmacy/
        │   ├── app/ClientApp.java              # Desktop app entry point
        │   ├── network/                        # ServerConnection, RpcFactory (Dynamic Proxy)
        │   ├── controller/                     # MVC controllers
        │   ├── view/                           # Swing + FlatLaf UI (POS, Invoice, Refund, Inventory, Dashboard)
        │   └── util/                           # ClientSecurityContext, QRGenerator, UIUtils
        └── resources/
            ├── application.properties.example  # Server host & port template
            └── logback.xml
```

---

## 5. Tech Stack

| Layer | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| **Runtime** | Java (OpenJDK) | 21 | Virtual Threads, Dynamic Proxy, Reflection |
| **Build** | Apache Maven | 3.9+ | Multi-module dependency & build management |
| **Database** | PostgreSQL (`postgresql`) | 42.7.8 | Relational data storage |
| **ORM / JPA** | Hibernate ORM (`hibernate-core`) | 7.0.4.Final | JPA 3.2 entity mapping & schema management |
| **Connection Pool** | HikariCP | 6.3.0 | High-throughput JDBC pooling |
| **Mapping & JSON** | MapStruct / Jackson Databind | 1.5.5 / 3.1.0 | Compile-time DTO mapping & JSON support |
| **Security** | jBCrypt | 0.4 | Adaptive password hashing |
| **Messaging** | Jakarta Mail + Angus Mail | 2.1.3 / 2.0.3 | Asynchronous HTML OTP emails |
| **Logging** | SLF4J + Logback | 2.0.13 / 1.5.6 | Structured event logging |
| **Desktop UI** | Java Swing + FlatLaf / MigLayout | 3.5.4 / 11.4 | Modern POS & management desktop UI |
| **Barcode & Reports** | ZXing / JFreeChart / Apache POI | 3.5.3 / 1.5.3 / 5.4.1 | QR/Barcode, charts & Excel export |
| **Productivity** | Lombok / Maven Shade | 1.18.38 / 3.5.2 | Boilerplate reduction & fat JAR packaging |

---

## 6. Business Domain Overview

The server models **16 JPA entities** covering GPP-compliant retail pharmacy operations (migrated from [V1](https://github.com/BuiTrungKien333/pharmacy-management-java-public)):
- **Identity & RBAC**: `Account`, `Employee`, `Role`, `Permission`, `Store`
- **Inventory & FEFO**: `Medicine`, `Batch`, `Supplier`
- **Sales & Returns**: `Invoice`, `InvoiceDetail`, `InvoiceReturn`, `InvoiceDetailReturn`, `Customer`, `CustomerRank`, `Voucher`

---

## 7. Configuration & Getting Started

### Prerequisites
- **JDK 21+**
- **Apache Maven 3.9+**
- **PostgreSQL 14+**

### Configuration

Copy `application.properties.example` to `application.properties` in both `pharmacy-server` and `pharmacy-client`, then fill in your local values:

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
> Never commit real database or SMTP credentials to version control.

### Build & Run

1. **Clone & build all modules:**
   ```bash
   git clone https://github.com/BuiTrungKien333/pharmacy_management_distributed_systems.git
   cd pharmacy_management_distributed_systems
   mvn clean install
   ```
2. **Create database** `pharmacy_db_v1` in PostgreSQL (Hibernate `hbm2ddl.auto=update` auto-generates the schema on startup).
3. **Start the Server:** Run `com.pharmacy.app.ServerApp` (or `java -jar pharmacy-server/target/pharmacy-server-1.0-SNAPSHOT.jar`).
4. **Start the Client:** Run `com.pharmacy.app.ClientApp` (or `java -jar pharmacy-client/target/pharmacy-client-1.0-SNAPSHOT.jar`).

---

## 8. Author & License

- **Author:** Bùi Trung Kiên — Industrial University of Ho Chi Minh City (IUH)
- **GitHub:** [@BuiTrungKien333](https://github.com/BuiTrungKien333)
- **Email:** [buitrungkien2005qng@gmail.com](mailto:buitrungkien2005qng@gmail.com)
- **License:** MIT

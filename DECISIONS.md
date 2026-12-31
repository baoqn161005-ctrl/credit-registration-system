
# Technical Decisions

## ADR-001: Use a Modular Monolith

Status: Accepted

Decision:
Sử dụng một ứng dụng Spring Boot với các module nghiệp vụ
được phân chia rõ ràng.

Reason:
Giảm độ phức tạp triển khai và tập trung vào CSDL.

Alternative:
Microservices.

Trade-off:
Các module được triển khai chung trong một ứng dụng.


## ADR-002: Use MySQL

Status: Accepted

Decision:
MySQL 8.4 là hệ quản trị CSDL chính.

Reason:
Phù hợp với mục tiêu nghiên cứu truy vấn, transaction,
stored procedure, trigger và indexing.


## ADR-003: Prioritize Database Design

Status: Accepted

Decision:
Hoàn thành thiết kế và thực nghiệm CSDL trước khi phát
triển Backend.

Reason:
Trọng tâm của chuyên đề là Khai thác hệ cơ sở dữ liệu,
không phải số lượng chức năng ứng dụng.


## ADR-004: Use Docker Compose

Status: Accepted

Decision:
Sử dụng Docker Compose để quản lý môi trường MySQL.

Reason:
Đảm bảo môi trường có thể tái tạo và giảm khác biệt
giữa các máy phát triển.


## ADR-005: Use Flyway for Database Migration

Status: Accepted

Decision:
Quản lý thay đổi cơ sở dữ liệu bằng migration có phiên bản.

Reason:
Đảm bảo khả năng theo dõi thay đổi và tái tạo schema.

Implementation:
Sẽ được thực hiện tại Phase 3.

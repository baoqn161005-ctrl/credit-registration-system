
# Credit Registration System

## Overview

Hệ thống đăng ký học phần dành cho sinh viên, tập trung
vào việc đảm bảo tính toàn vẹn dữ liệu, kiểm soát đăng ký
đồng thời và khai thác cơ sở dữ liệu nâng cao.

## Objectives

- Nghiên cứu và ứng dụng các kỹ thuật SQL nâng cao.
- Đảm bảo tính nhất quán và toàn vẹn dữ liệu.
- Xử lý các giao dịch đăng ký đồng thời.
- Thực nghiệm tối ưu hiệu năng truy vấn.
- Xây dựng REST API bằng Spring Boot.

## Technology Stack

- Java 21
- Spring Boot
- MySQL 8.4
- Maven
- Flyway
- Docker Compose
- Git & GitHub

## Current Status

Phase 0 - Project Initialization - Completed

Dự án đang trong giai đoạn khởi tạo môi trường.
Các chức năng nghiệp vụ chưa được triển khai.

## Local Database Setup

1. Sao chép `.env.example` thành `.env`.
2. Cập nhật mật khẩu trong `.env`.
3. Khởi chạy cơ sở dữ liệu:

   ```bash
   docker compose up -d
   ```

## Documentation

- Business requirements: `docs/business/`
- System design: `docs/design/`
- Database scripts: `database/`
- Experiments: `experiments/`
- Project roadmap: `ROADMAP.md`

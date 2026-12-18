# Bài tập 3: Xây dựng Pipeline CI/CD kết nối PostgreSQL (GitLab CI)

Pipeline CI/CD cho dự án **Quản lý nhân sự (HR Management Microservices)** sử dụng Gradle, Java 17 và PostgreSQL.

## Kiến trúc Pipeline

Pipeline được định nghĩa trong [`.gitlab-ci.yml`](./.gitlab-ci.yml) với **2 stage tuần tự**:

1. **`test`** (Unit Test & Integration Test):
   - Sử dụng image `gradle:7.6-jdk17`.
   - Khởi chạy container PostgreSQL song song thông qua `services` (`postgres:14-alpine`, alias `postgres`).
   - Cấu hình các biến môi trường `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` và truyền `SPRING_DATASOURCE_*` trỏ tới `jdbc:postgresql://postgres:5432/hr_management_test`.
   - Thực thi `./gradlew test` và xuất báo cáo JUnit (`build/test-results/test/**/TEST-*.xml`) ngay cả khi test fail (`when: always`).
2. **`build`** (Đóng gói JAR & lưu trữ Artifacts):
   - Chỉ tự động chạy khi toàn bộ stage `test` pass.
   - Chạy `./gradlew build -x test` để tránh lặp lại bước test.
   - Lưu trữ file đóng gói `build/libs/*.jar` qua `artifacts` với thời gian hết hạn `expire_in: 1 day`.

## Các lưu ý kỹ thuật quan trọng

- **Kết nối Service Container**: Trong GitLab CI, job container và service container giao tiếp qua Docker network bằng hostname/alias (`postgres:5432`), **không** dùng `localhost`.
- **Gradle trên CI**: Tắt Gradle Daemon (`-Dorg.gradle.daemon=false`) để giảm bộ nhớ tiêu thụ và tránh lỗi OOM trong container ngắn hạn; cache `.gradle/wrapper` và `.gradle/caches` theo nhánh để tăng tốc pipeline.
- **Quyền thực thi `gradlew`**: Chạy `chmod +x gradlew` trong `before_script` để tránh lỗi `Permission denied` khi mã nguồn được push từ Windows.

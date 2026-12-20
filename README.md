# Bài 1: Sửa lỗi cấu hình GitHub Actions cơ bản

- **Bối cảnh:** QuickBite — Microservices (`cart-service`)
- **Môi trường:** GitHub Actions (`ubuntu-latest`), Java 17 (`temurin`), Gradle Wrapper (`./gradlew`)

## 1. Phân tích nguyên nhân gốc rễ (Root Cause Analysis)

| Lỗi | Hiện tượng / Log | Nguyên nhân gốc rễ | Cách khắc phục |
|-----|-----------------|--------------------|----------------|
| 1 | Invalid workflow file | `runs-on` và `steps` sai thụt lề YAML (ngang hàng với `build:`) | Thụt lề chuẩn 2 spaces bên trong `build:` |
| 2 | `Permission denied` (exit code 126) | `gradlew` thiếu quyền thực thi (`+x`) trên runner Linux | Thêm bước `chmod +x gradlew` trước khi chạy `./gradlew bootJar` |

## 2. Cấu hình `.github/workflows/ci.yml` sau khi sửa

```yaml
name: Cart Service CI

on: [push]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: temurin

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Build with Gradle
        run: ./gradlew bootJar
```

## 3. Kết quả kiểm thử

- Đã đẩy lên GitHub và kích hoạt GitHub Actions workflow **Cart Service CI**.
- Các bước `Checkout code`, `Setup Java`, `Grant execute permission for gradlew`, và `Build with Gradle` đều hoàn tất thành công.

# SS07 Exercise 01 — GitHub Actions CI Troubleshooting

> **Lưu ý về source:** đề bài gốc tham chiếu QuickBite `cart-service`, nhưng source này không tồn tại trong các location/repository đã kiểm tra. Theo ủy quyền thay thế rõ ràng, repository sử dụng **QuickBite `user-service`** từ `ng-trng-phcc/md05_ss05_bai_04` tại commit `5734a76ee28cc9a4fd164294fc3ac2b0080b2b9a`. Không đổi tên service và không thay đổi business logic.

[![QuickBite User Service CI](https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/workflows/ci.yml/badge.svg)](https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/workflows/ci.yml)

## Mục tiêu

- Tái hiện lỗi YAML workflow trên GitHub Actions.
- Đọc diagnostics thật từ remote run.
- Sửa đúng cấu trúc `jobs.build`.
- Xác minh lỗi quyền thực thi Gradle Wrapper trên Linux.
- Sửa tối thiểu bằng `chmod +x gradlew` trong workflow.
- Xác nhận `./gradlew bootJar` thành công trên Ubuntu hosted runner.

## Provenance và yêu cầu build

- Source repository: https://github.com/ng-trng-phcc/md05_ss05_bai_04
- Source commit: `5734a76ee28cc9a4fd164294fc3ac2b0080b2b9`
- Source path: `user-service/`
- Java: 17
- Spring Boot: 4.1.0
- Gradle Wrapper: 9.5.1
- Initial Git mode of `gradlew`: `100644`

## Troubleshooting thực tế

1. Legacy workflow commit `642a363` bị GitHub từ chối ở bước validation do `runs-on` và `steps` nằm sai cấp YAML.
2. Structure fix commit `c3f7e56` chạy được job nhưng `./gradlew` báo `Permission denied` (exit code 126).
3. Permission fix commit `bb9719e` thêm `chmod +x gradlew`; run `51774520051` thành công và log có `> Task :bootJar` + `BUILD SUCCESSFUL`.
4. Final workflow rename commit `113a9ad` đổi tên thành `QuickBite User Service CI`; run `51775095472` thành công trên `main` HEAD.

## Final workflow

```yaml
name: QuickBite User Service CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          java-version: 17
          distribution: temurin
      - name: Grant execute permission for Gradle Wrapper
        run: chmod +x gradlew
      - name: Build with Gradle
        run: ./gradlew bootJar
```

`gradlew` là shell script. Linux cần execute bit để chạy `./gradlew`; source giữ mode Git `100644`, nên workflow cấp quyền trong runner bằng `chmod +x` trước khi gọi Wrapper.

## Remote runs

- Legacy validation failure: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51772213049
- Structure run / Wrapper failure: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51774073931
- Successful permission-fix run: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51774520051
- Successful renamed-workflow run before documentation/evidence submission: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51775095472

## Evidence

![Legacy workflow failure](homework/session_07/exercise_01/01_legacy_workflow_failure.png)

![Root cause details](homework/session_07/exercise_01/02_root_cause_error_details.png)

![Gradle Wrapper failure](homework/session_07/exercise_01/03_gradle_wrapper_failure.png)

![Fixed CI workflow](homework/session_07/exercise_01/04_fixed_ci_workflow.png)

![Successful Actions run](homework/session_07/exercise_01/05_actions_run_success.png)

![Successful build job](homework/session_07/exercise_01/06_all_build_steps_success.png)

![Actions run history](homework/session_07/exercise_01/07_actions_run_history.png)

Ảnh 06 là ảnh Kitty hiển thị các phần log chính thức tải từ GitHub Actions run `51775095472`, gồm checkout SHA, Temurin 17.0.21, `chmod +x`, Gradle 9.5.1 và `BUILD SUCCESSFUL`. Ảnh 07 là lịch sử bốn run thật trên tab Actions.

## Tài liệu chi tiết

- [Troubleshooting report](docs/troubleshooting-report.md)
- [Linux commands](homework/session_07/exercise_01/linux_commands.txt)
- [Legacy workflow reference](docs/legacy/ci.yml)

## Reproduce final build

```bash
git clone https://github.com/ng-trng-phcc/md05_ss07_bai_01.git
cd md05_ss07_bai_01
chmod +x gradlew
./gradlew bootJar
```

Kết quả yêu cầu: Gradle `9.5.1` thực thi task `bootJar` và tạo executable archive `build/libs/user-service.jar`. Đây là kiểm tra build CI, không phải triển khai ứng dụng hay integration test đầy đủ với PostgreSQL. Push commit tài liệu cuối sẽ chạy lại workflow; hãy xem Actions link để xác nhận run gắn với latest `main` HEAD.

## Ghi chú bảo mật

Source gốc có các giá trị fallback dành cho cấu hình phát triển trong `application.yml` (database defaults và JWT default key); chúng được giữ nguyên để không thay đổi ứng dụng. Không có GitHub token, private key hoặc file `.env` được copy. Không dùng các giá trị fallback đó cho production.

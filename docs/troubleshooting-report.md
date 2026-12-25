# Báo cáo troubleshooting CI — SS07 / Exercise 01

## Phạm vi và nguồn dự án

Đề bài gốc yêu cầu QuickBite `cart-service`. Trong quá trình source discovery, không tìm thấy `cart-service` ở các workspace cục bộ hoặc trong các repository QuickBite của tài khoản `ng-trng-phcc`. Theo ủy quyền thay thế chính thức của người dùng, bài thực hành sử dụng **QuickBite `user-service`** từ:

- Repository gốc: https://github.com/ng-trng-phcc/md05_ss05_bai_04
- Commit nguồn: `5734a76ee28cc9a4fd164294fc3ac2b0080b2b9a`
- Thư mục nguồn: `user-service/`
- Java toolchain: 17
- Spring Boot: 4.1.0
- Gradle Wrapper: 9.5.1
- Git mode ban đầu của `gradlew`: `100644`

Ứng dụng, package Java, business logic và Gradle configuration được giữ nguyên; không đổi tên thành `cart-service`. Việc thay thế này **không thay đổi mục tiêu troubleshooting CI**: quan sát lỗi workflow từ xa, xác định nguyên nhân bằng diagnostics thật, sửa tối thiểu và xác minh remote build.

## Luồng troubleshooting thực tế

### Iteration 1 — Workflow YAML legacy bị từ chối

- Commit: `642a36346200c0d56285c5ded9cf66104a0af9c8`
- Message: `25-12-26 | md05_ss07_bài_01 | reproduce legacy CI failure`
- Run ID: `51772213049`
- URL: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51772213049
- Stage: workflow validation, trước khi runner/job bắt đầu.
- Error thật từ GitHub:

  ```text
  Invalid workflow file: .github/workflows/ci.yml#L1
  (Line: 4, Col: 9): Unexpected value '',
  (Line: 5, Col: 12): Unexpected value 'ubuntu-latest',
  (Line: 7, Col: 3): A sequence was not expected
  ```

- Quan sát: `runs-on` và `steps` nằm cùng cấp với `build`, thay vì nằm bên trong job `build`.
- Hypothesis: lỗi hierarchy/indentation YAML trong `jobs.build`.
- Verification: xem annotation thật trên GitHub Actions run; `gh run view` xác nhận workflow graph không được tạo và không có runner log.
- Confirmed root cause: cấu trúc YAML sai ở quan hệ `jobs -> build -> runs-on/steps`.
- Applied change: chỉ thụt lề `runs-on`, `steps`, `uses`, `with`, `run` vào dưới `build`.
- Kết quả: workflow được GitHub chấp nhận và chuyển sang job execution ở commit tiếp theo.

### Iteration 2 — Workflow chạy nhưng Gradle Wrapper không executable

- Commit: `c3f7e56493757507f4a5bf67b2d8be981c8c52de`
- Message: `25-12-26 | md05_ss07_bài_01 | fix workflow structure`
- Run ID: `51774073931`
- URL: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51774073931
- Stage: `Build with Gradle` trên Ubuntu runner.
- Error thật từ failed-step log:

  ```text
  /home/runner/work/_temp/...sh: line 1: ./gradlew: Permission denied
  ##[error]Process completed with exit code 126.
  ```

- Quan sát: checkout và setup Java thành công; lỗi chỉ xuất hiện khi shell thực thi `./gradlew bootJar`.
- Hypothesis: file `gradlew` thiếu bit executable sau fresh checkout.
- Verification:
  - `git ls-files --stage -- gradlew` cho mode `100644`.
  - `stat gradlew` cho permission local `0644`.
  - Failed log của run `51774073931` chỉ rõ `Permission denied` và exit code `126`.
- Confirmed root cause: Linux không cho thực thi `./gradlew` khi file chỉ có mode `100644`.
- Applied change: thêm workflow step:

  ```yaml
  - name: Grant execute permission for Gradle Wrapper
    run: chmod +x gradlew
  ```

- Kết quả: build chạy được bằng Gradle Wrapper thật và hoàn tất `bootJar`.

### Iteration 3 — Remote build thành công sau permission fix

- Commit: `bb9719e5303fa34c287e335c89e4adc05b8fea7b`
- Message: `25-12-26 | md05_ss07_bài_01 | fix Gradle Wrapper permissions`
- Run ID: `51774520051`
- URL: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51774520051
- Outcome: `completed / success`.
- Log xác minh:
  - `actions/checkout@v4`: checkout `ng-trng-phcc/md05_ss07_bai_01` tại SHA `bb9719e...`.
  - `actions/setup-java@v4`: Temurin `17.0.21+2`.
  - `chmod +x gradlew`: exit thành công.
  - Gradle Wrapper tải và chạy Gradle `9.5.1`.
  - `> Task :bootJar`.
  - `BUILD SUCCESSFUL in 36s`.

### Iteration 4 — Đổi tên workflow theo source substitution được duyệt

- Commit: `113a9adf7dcbd14ef9c4f977169d85c8bea4a994`
- Message: `25-12-26 | md05_ss07_bài_01 | identify approved user-service workflow`
- Run ID: `51775095472`
- URL: https://github.com/ng-trng-phcc/md05_ss07_bai_01/actions/runs/51775095472
- Outcome: `completed / success`.
- Workflow name cuối: `QuickBite User Service CI`.
- Kết quả: main HEAD chạy thành công với cấu hình cuối cùng; không phát sinh lỗi Java, dependency hoặc compilation.

## Phân biệt workflow validation và job execution

- **Workflow validation** xảy ra trước runner. Lỗi YAML/hierarchy làm GitHub từ chối workflow; không có checkout, setup Java hoặc build log.
- **Job execution** bắt đầu sau khi YAML hợp lệ. Ở đây GitHub tạo job `build`, checkout source, setup Java và chỉ sau đó mới phát hiện `Permission denied` khi gọi Wrapper.

## YAML hierarchy

Cấu trúc tối thiểu đúng là:

```text
jobs
└── build
    ├── runs-on
    └── steps
        ├── uses
        ├── with
        └── run
```

`runs-on` và `steps` phải là thuộc tính của job `build`; các khóa không thể đứng lệch cấp vì YAML mapping/sequence khi đó không còn tương ứng với schema workflow của GitHub Actions.

## Linux executable permissions và Git modes

- `100644`: file thường, không có bit execute.
- `100755`: file executable.
- Shell command `./gradlew bootJar` yêu cầu bit execute trên Linux.
- `chmod +x gradlew` sửa permission trong runner checkout hiện tại mà không thay đổi lịch sử Git.
- Bài này giữ nguyên mode nguồn `100644` và dùng workflow-level fix vì đó là thay đổi tối thiểu tập trung vào `ci.yml`.

## Gradle Wrapper

Gradle Wrapper bảo đảm CI sử dụng đúng phiên bản khai báo trong `gradle/wrapper/gradle-wrapper.properties`, ở đây là Gradle `9.5.1`. CI không dùng Gradle cài global; runner tải distribution đúng phiên bản và thực thi `./gradlew bootJar`.

## Remote CI khác local build

Local build thành công chỉ chứng minh môi trường local có thể build. Remote CI còn kiểm tra:

- checkout từ Git thật trên Ubuntu hosted runner;
- Git file modes sau fresh checkout;
- Java distribution/version thực tế;
- Gradle Wrapper có thể tải distribution;
- cấu hình workflow và job hierarchy;
- dependency resolution trong môi trường sạch.

Vì vậy, chỉ remote run `51775095472` gắn với main HEAD mới được dùng làm bằng chứng cuối.

## So sánh các trạng thái

| Trạng thái | Workflow / commit | Kết quả | Root cause / change |
|---|---|---|---|
| Legacy broken | `642a363` / run `51772213049` | Validation failure | `runs-on` và `steps` sai indentation dưới `jobs.build` |
| Structure corrected | `c3f7e56` / run `51774073931` | Job failure | YAML hợp lệ; `./gradlew` bị `Permission denied` do mode `100644` |
| Wrapper permission fixed | `bb9719e` / run `51774520051` | Success | Thêm `chmod +x gradlew` |
| Final named workflow | `113a9ad` / run `51775095472` | Success | Đổi tên workflow thành `QuickBite User Service CI`; giữ nguyên CI logic |

## Sự cố không quan sát được

- Không quan sát thấy lỗi Java 17 compatibility.
- Không quan sát thấy lỗi Spring Boot compilation.
- Không quan sát thấy lỗi dependency resolution.
- Không quan sát thấy lỗi thiếu `gradle-wrapper.jar` hoặc sai working directory.
- Không thêm permission `contents: read` vì không có permission failure từ GitHub token; checkout và build đã thành công với cấu hình hiện tại.
- `03_gradle_wrapper_failure.png` được chụp sau khi run `51774073931` thật sự báo `Permission denied`; file log gốc cũng được lưu trong `homework/session_07/exercise_01/logs/`.
- Source gốc chứa giá trị fallback database và JWT dành cho development trong `application.yml`; file được giữ nguyên theo yêu cầu preserve business/configuration. Không có GitHub token/private key/`.env` được copy; fallback values không dành cho production.

## Evidence và log lưu kèm

- `01_legacy_workflow_failure.png`: run validation failure.
- `02_root_cause_error_details.png`: annotation nguyên nhân YAML.
- `03_gradle_wrapper_failure.png`: failed-step `Permission denied` thật.
- `04_fixed_ci_workflow.png`: final workflow trên GitHub.
- `05_actions_run_success.png`: final run overview.
- `06_all_build_steps_success.png`: trích xuất các log chính thức của checkout, Java, chmod và `bootJar` hiển thị trong Kitty.
- `07_actions_run_history.png`: bốn workflow runs trên Actions tab.
- Các file text và ZIP log gốc nằm tại `homework/session_07/exercise_01/logs/`; hash PNG và log được lưu ở `evidence-SHA256SUMS.txt` và `logs/SHA256SUMS.txt`.

Tài liệu chính thức tham khảo:

- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- https://docs.github.com/en/actions/how-tos/monitor-workflows/use-workflow-run-logs

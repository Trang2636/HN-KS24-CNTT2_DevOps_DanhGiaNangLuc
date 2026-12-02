# Bài làm DevOps – ShopLite

Họ tên:Trần Thị Thu Trang
Mã sinh viên:
Lớp: HN-KS24-CNTT2
Repository: https://github.com/Trang2636/HN-KS24-CNTT2_DevOps_DanhGiaNangLuc

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [x] 4.2.3 CI

> Ghi chú Pha 2: Đã bổ sung/hoàn thiện các phần còn dở ở Pha 1 (`git revert 88cf207` bật lại test, gắn tag `v1.1.0`, sửa tên container/cổng/volume trong `intern/run_nginx.sh` & `intern/run_db.sh`, sửa `USER shop` và bỏ dòng `FROM ubuntu:latest` thừa trong `app/Dockerfile`, hoàn thiện `docker-compose.yml` + `.env.example` ở thư mục gốc).

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` không khởi động, thoát ngay với lỗi chưa đặt mật khẩu superuser (`docker compose -f junior/docker-compose.yml logs db`) | `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}`, trong khi `junior/.env.example` chỉ định nghĩa biến `DB_PASSWORD` | Đổi biến môi trường của `db` thành `POSTGRES_PASSWORD: ${DB_PASSWORD}` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml logs db` |
| 2 | Container `proxy` lỗi cấu hình khi khởi động: `"server" directive is not allowed here in /etc/nginx/nginx.conf:1` (`docker compose -f junior/docker-compose.yml logs proxy`) | Mount `./nginx/default.conf:/etc/nginx/nginx.conf:ro` ghi đè file cấu hình gốc `nginx.conf` bằng file chỉ chứa block `server {}` | Sửa volume mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml logs proxy` và `curl -i http://localhost:8080/api/products` |
| 3 | `proxy` lỗi `host not found in upstream "shop-app"` hoặc trả về `502 Bad Gateway` (`docker compose -f junior/docker-compose.yml logs proxy`, `curl -i http://localhost:8080/api/products`) | `junior/nginx/default.conf` trỏ `proxy_pass http://shop-app:8080;` sai tên service (`app`) | Sửa thành `proxy_pass http://app:8080;` | `curl -i http://localhost:8080/api/products` trả về HTTP 200 |
| 4 | `app` không kết nối được PostgreSQL, báo lỗi `UnknownHostException: postgres` (`docker compose -f junior/docker-compose.yml logs app`) | `app` đặt `DB_HOST: postgres` thay vì tên service `db` trong Compose | Sửa `DB_HOST: db`, thêm `DB_PORT: 5432` và gắn cả 3 service vào cùng network `shoplite-km-net` | `curl http://localhost:8080/actuator/health` trả `"status":"UP"` và `"db":{"status":"UP"}` |
| 5 | `app` khởi động trước khi PostgreSQL sẵn sàng trên volume trống dẫn đến lỗi kết nối/khởi động lại; `db` và `app` chưa có trạng thái `healthy` (`docker compose -f junior/docker-compose.yml ps`, `logs app`) | `depends_on: - db` chỉ chờ container tạo xong chứ chưa chờ DB sẵn sàng; thiếu `healthcheck` cho `db` và `app` | Thêm `healthcheck` (`pg_isready` cho `db`, `wget -qO- http://127.0.0.1:8080/actuator/health` cho `app`), đặt `depends_on` với `condition: service_healthy` (`app` chờ `db`, `proxy` chờ `app`) | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build`, kiểm tra `docker compose -f junior/docker-compose.yml ps` (cả `db` và `app` đều `healthy`) và `docker inspect --format '{{.RestartCount}}' shoplite-km-app-1` bằng `0` |
| 6 | (Nâng cao 4.3.4a, b) Thiếu chính sách tự khởi động lại và giới hạn bộ nhớ cho `app` | Chưa khai báo `restart` cho các service và chưa giới hạn memory cho `app` | Thêm `restart: unless-stopped` cho `db`, `app`, `proxy` (chỉ `proxy` mở cổng `8080:80`); thêm `deploy.resources.limits.memory: 512M` cho `app` | `docker inspect` kiểm tra `HostConfig.RestartPolicy.Name` và `HostConfig.Memory` của container `app` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai sự kiện kích hoạt (`on.push.branches` thay vì `tags`)**: Sửa `branches: ['release-*']` thành `tags: ['release-*']` để workflow chạy khi push tag `release-*`.
2. **Thiếu quyền đẩy package lên GHCR**: Thêm `permissions: contents: read` ở cấp workflow và `packages: write` ở job `image` để `GITHUB_TOKEN` có quyền push lên `ghcr.io`.
3. **Sai phiên bản Java (`java-version: '11'`)**: Sửa thành `java-version: '17'` (theo `app/build.gradle`) và bật `cache: gradle`.
4. **Sai thư mục chạy Gradle (`./gradlew test` ở thư mục gốc) và test bị vô hiệu hoá ở Pha 1**: Đặt `working-directory: app` cho job `test`, đồng thời dùng `git revert 88cf207` để gỡ `enabled = false` trong `app/build.gradle` giúp test thực sự chạy.
5. **Sai `context` và thiếu `file` khi build Docker image**: Đổi `context: .` thành `context: ./app`, `file: ./app/Dockerfile`, bổ sung `docker/setup-buildx-action@v3`.
6. **Tên repository GHCR chứa chữ hoa (`Trang2636`)**: Thêm bước chuyển `${{ github.repository_owner }}` sang chữ thường (`tr '[:upper:]' '[:lower:]'`) trước khi gắn tag `ghcr.io/<owner>/shoplite-km:${{ github.ref_name }}`.
7. **Nâng cao (4.3.4c, 4.3.4d)**: Tách job `test` và job `image` dùng `needs: test` để chỉ build & push image khi test xanh; gắn thêm tag `latest`; truyền `build-args: APP_VERSION=${{ github.ref_name }}` để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích lỗi trong `junior/docker-compose.yml`, `junior/nginx/default.conf` và cách cấu hình healthcheck + `depends_on` cho `db`, `app`, `proxy` | AI chỉ ra 4 lỗi chính (`POSTGRES_PASSWORD` sai tên biến, `DB_HOST: postgres` sai tên service, mount nhầm `/etc/nginx/nginx.conf`, `proxy_pass http://shop-app:8080`), gợi ý healthcheck bằng `pg_isready` cho `db`, `curl` hoặc `wget` cho `app`, và `condition: service_healthy` | **Giữ** cấu hình `DB_PASSWORD`, `DB_HOST: db`, mount `/etc/nginx/conf.d/default.conf:ro`, `proxy_pass http://app:8080`, `pg_isready` và `condition: service_healthy`. **Sửa** lệnh healthcheck của `app` từ `curl` sang `wget -qO- http://127.0.0.1:8080/actuator/health \| grep -q '"status":"UP"'` vì image `eclipse-temurin:17-jre-alpine` không cài sẵn `curl` nhưng có sẵn BusyBox `wget` |
| 2 | Chẩn đoán lỗi của `.github/workflows/release.yml` và đáp ứng các yêu cầu nâng cao (chỉ đẩy khi test xanh, tag `latest`, `/api/version` đúng tên tag) | AI liệt kê các lỗi trigger `branches` vs `tags`, `java-version: '11'`, thiếu `working-directory: app`, sai `context: .`, thiếu `packages: write`, chữ hoa trong `github.repository_owner`, và đề xuất tách job `test` -> `image` (`needs: test`) kèm `build-args: APP_VERSION=${{ github.ref_name }}` | **Giữ** toàn bộ cấu trúc 2 job `test` -> `image`, bước chuyển owner sang chữ thường và `build-args: APP_VERSION`. **Bổ sung** việc `git revert 88cf207` ở `app/build.gradle` vì phát hiện `enabled = false` từ Pha 1 vẫn còn khiến `./gradlew test` không thực sự chạy test |
| 3 | Kiểm tra các phần còn thiếu ở Pha 1 có ảnh hưởng đến Pha 2 hoặc tiêu chí đánh giá không | AI phát hiện `app/Dockerfile` còn `USER app` (đề yêu cầu `shop`) và dòng `FROM ubuntu:latest` dư ở đầu file, `docker-compose.yml` gốc dùng `${APP_PORT}` thay vì `${WEB_PORT}`, thiếu `.env.example` ở gốc, và `intern/run_nginx.sh`, `intern/run_db.sh` dùng sai tên container/cổng | **Giữ** và cập nhật các file trên trong Pha 2 (mục làm tiếp phần còn dở) để hệ thống đồng bộ và CI/CD chạy test thật trên `app` |

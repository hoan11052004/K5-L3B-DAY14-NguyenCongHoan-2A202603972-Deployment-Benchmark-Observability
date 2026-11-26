# Day 14 Lab - Mission Answers

## Part 1: Localhost vs Production

Kiểm chứng ngày 26/11/2026 trên Ubuntu (WSL 2), Python 3.14.4, FastAPI 0.115.0 và Uvicorn 0.30.0. Dùng Python tại `/home/hoannc/.venvs/day14/bin/python`. Bản production đang chạy bằng `python app.py` từ thư mục `01-localhost-vs-production/production`, cổng 8000. Giá trị môi trường ứng dụng hiện tại là `development`; tên thư mục production không tự chuyển `ENVIRONMENT` sang production.

### Exercise 1.1: Anti-patterns found

Các số dòng dưới đây tham chiếu code mẫu tại thời điểm kiểm tra; không sửa code mẫu.

| Vấn đề | Bằng chứng trong `01-localhost-vs-production/develop/app.py` | Vì sao chưa phù hợp production? |
|---|---|---|
| Hardcode secret và thông tin database | Dòng 17–18: `OPENAI_API_KEY`, `DATABASE_URL` | Nếu dùng secret thật, push repo sẽ làm lộ quyền truy cập; đổi cấu hình phải sửa code. Key trong mẫu là giả. |
| In secret ra log | Dòng 34: `print(f"[DEBUG] Using key: {OPENAI_API_KEY}")` | Log có thể được lưu, chuyển tiếp và đọc bởi nhiều người; secret vẫn bị lộ dù repo riêng tư. |
| Cấu hình cố định | Dòng 21–22: `DEBUG = True`, `MAX_TOKENS = 500` | Không tách config khỏi code để thay đổi theo môi trường. `DEBUG` ở đây không điều khiển `reload`; `MAX_TOKENS` chưa được truyền vào mock. |
| Logging bằng `print()` | Dòng 33–38 | Thiếu mức độ log, timestamp và cấu trúc ổn định để lọc, tìm lỗi; còn ghi nguyên câu hỏi và câu trả lời. |
| Thiếu health check | Chỉ khai báo route `/` và `/ask` ở dòng 25, 30; dòng 42 ghi chú thiếu health check | Thiếu endpoint chuyên dụng cho hệ thống giám sát. Kiểm tra thực tế `/health` trả 404. |
| Bind vào localhost | Dòng 51: `host="localhost"` | Chỉ nhận kết nối loopback; trong container không phục vụ được traffic từ bên ngoài container qua interface mạng thông thường. |
| Port cố định | Dòng 52: `port=8000` | Không đọc biến `PORT` mà nền tảng triển khai cung cấp. |
| Luôn bật reload | Dòng 53: `reload=True` | Cơ chế theo dõi file và restart dành cho phát triển, có thể gây restart ngoài ý muốn và tốn tài nguyên. |
| Không có lifecycle cleanup riêng | Dòng 13 tạo FastAPI không có lifespan | Không có bước đóng connection, giải phóng tài nguyên ứng dụng khi dừng. Uvicorn vẫn có cơ chế graceful shutdown; không thể kết luận develop luôn tắt đột ngột. |

Ví dụ đã được cải thiện: develop dòng 52 hardcode `port=8000`; production `app.py` dòng 197 dùng `settings.port`, lấy từ `os.getenv("PORT", "8000")` ở `config.py` dòng 18.

### Exercise 1.2: Chạy basic version

Để giữ nguyên server production ở cổng 8000, bản develop được chạy tạm bằng Uvicorn CLI ở cổng 8003. Cách chạy này import nguyên ứng dụng develop nhưng không thực thi khối `if __name__ == "__main__"`; host/port/reload của lần kiểm tra do CLI quyết định. Vì vậy, kết quả HTTP không chứng minh các cấu hình hardcode trong code đã được sửa.

Lệnh khởi động đã chạy qua subprocess trong WSL:

```bash
cd 01-localhost-vs-production/develop
/home/hoannc/.venvs/day14/bin/python -m uvicorn app:app --host 0.0.0.0 --port 8003
```

Các request dưới đây đã được gửi bằng Python `urllib.request`; lệnh curl được cung cấp để tái hiện, không phải bản chép lịch sử terminal của người học.

```bash
curl -i -X POST 'http://127.0.0.1:8003/ask?question=Hello'
```

Kết quả thực tế:

```text
HTTP 200
{"answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận."}
```

Gửi JSON body như ví dụ trong CODE_LAB, nhưng không có query:

```bash
curl -i -X POST http://127.0.0.1:8003/ask \
  -H 'Content-Type: application/json' -d '{"question":"Hello"}'
```

```text
HTTP 422
{"detail":[{"type":"missing","loc":["query","question"],"msg":"Field required","input":null}]}
```

Nguyên nhân: develop khai báo `ask_agent(question: str)` nên FastAPI lấy `question` từ query string. README ở gốc repo đã đính chính cách gọi này. Lỗi 422 không phải do thiếu API key.

```bash
curl -i http://127.0.0.1:8003/health
```

```text
HTTP 404
{"detail":"Not Found"}
```

Log thực tế xác nhận develop in key mẫu ra log. Khi kết thúc kiểm tra, chỉ tiến trình develop tạm được gửi SIGTERM và đã thoát; log có `Shutting down`, `Application shutdown complete.`. Server production của người học vẫn được giữ nguyên. Mock có thể chọn câu trả lời khác ở lần chạy sau; đây không phải kết quả gọi LLM thật.

**Kết luận:** basic chạy được và trả lời request đúng định dạng đầu vào, nhưng vẫn có các anti-pattern ở Exercise 1.1 nên chưa sẵn sàng cho production.

### Exercise 1.3: Comparison table

| Feature | Develop | Production | Why Important? |
|---|---|---|---|
| Config | Hằng số trong `app.py` | `Settings` tập trung trong `config.py`, đọc `os.getenv` | Thay đổi cấu hình giữa local/staging/production mà không sửa code. |
| Secrets | Hardcode và in key | Đọc key từ env; route `/ask` không log key | Giảm nguy cơ lộ thông tin truy cập qua source và log. |
| Host / port | `localhost:8000` | `HOST` / `PORT`, mặc định `0.0.0.0:8000` | Nhận kết nối bên ngoài container và tương thích port nền tảng cấp. |
| Debug / reload | `reload=True` cố định | `reload=settings.debug`, mặc định false | Chỉ bật chế độ phát triển khi chủ động cấu hình. |
| Health check | Không có `/health` | `/health` có status, uptime, version, environment, timestamp | Cho phép cấu hình liveness probe; nền tảng chỉ tự giám sát/restart khi đã cấu hình probe tương ứng. |
| Readiness | Không có `/ready` | `/ready` dùng `is_ready`, trả 200 khi sẵn sàng, 503 khi false | Tách khả năng nhận traffic khỏi việc process còn sống. Mẫu chưa có kiểm tra quá tải. |
| Logging | `print()`; log nguyên nội dung và key | Dùng `logging`, mức độ log; ghi event và độ dài thay vì secret | Dễ phân tích, hạn chế lộ dữ liệu. Format mẫu có hạn chế JSON được ghi chú bên dưới. |
| Shutdown | Không có cleanup riêng; vẫn dùng Uvicorn | Lifespan startup/shutdown tại `app.py` dòng 39–67, đăng ký ở dòng 73 | Có chỗ khởi tạo/đóng tài nguyên; Uvicorn quản lý dừng nhận request và chờ xử lý đang chạy trong giới hạn timeout. |
| Đầu vào `/ask` | Query `?question=Hello` | JSON `{"question":"Hello"}`, thiếu/rỗng trả 422 | Client phải gọi đúng hợp đồng API của từng phiên bản. |

**Các điểm cần hiểu đúng từ code:**

- `config.py` không gọi `load_dotenv()`. Copy `.env.example` thành `.env` chưa tự nạp biến. Có thể đặt trực tiếp biến shell, ví dụ `PORT=8004 DEBUG=false ENVIRONMENT=development python app.py` khi đứng trong thư mục production, hoặc dùng cơ chế nạp env của công cụ chạy. Không cần key LLM để chạy mock.
- Nếu đặt `ENVIRONMENT=production`, `Settings.validate()` yêu cầu `AGENT_API_KEY`; tuy nhiên route `/ask` trong ví dụ CP1 chưa kiểm tra key này. Cấu hình một key không đồng nghĩa API đã có authentication.
- `handle_sigterm()` ở production dòng 180–189 chỉ ghi log. Cơ chế dừng server do Uvicorn quản lý; `time.sleep(0.1)` trong lifespan không tự bảo đảm request hoàn tất. Chưa thử tắt production hay kiểm chứng request đang chạy khi shutdown trong lần làm CP1 này.
- Logging production có ý định dùng JSON nhưng nội suy `%(message)s` vào chuỗi JSON, trong khi một số message đã là `json.dumps(...)`. Dấu nháy bên trong không được escape đúng, nên không thể khẳng định mọi log đều là JSON hợp lệ. CP1 giữ nguyên mẫu và ghi nhận giới hạn này.

#### Kiểm chứng bản production đang chạy

Request thực tế gửi tới `http://127.0.0.1:8000` bằng Python `urllib.request`, ngày 26/11/2026. Có thể tái hiện bằng:

```bash
curl -i http://127.0.0.1:8000/health
curl -i http://127.0.0.1:8000/ready
curl -i -X POST http://127.0.0.1:8000/ask \
  -H 'Content-Type: application/json' -d '{"question":"Hello"}'
curl -i -X POST http://127.0.0.1:8000/ask \
  -H 'Content-Type: application/json' -d '{}'
```

Kết quả đã thu được, không phải giá trị dự kiến:

```text
GET /health — HTTP 200
{"status":"ok","uptime_seconds":2284.2,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T08:13:58.813538+00:00"}

GET /ready — HTTP 200
{"ready":true}

POST /ask với {"question":"Hello"} — HTTP 200
{"question":"Hello","answer":"Tôi là AI agent được deploy lên cloud. Câu hỏi của bạn đã được nhận.","model":"gpt-4o-mini"}

POST /ask với {} — HTTP 422
{"detail":"question field is required"}
```

`model` là tên cấu hình trả về; ứng dụng vẫn gọi mock. Timestamp trong response là UTC, tương ứng khoảng 15:13 ngày 26/11/2026 ở UTC+7. Uptime và câu trả lời mock có thể khác khi chạy lại.

### Câu hỏi thảo luận

1. **Push API key thật lên GitHub public gây ra điều gì?** Người khác có thể lấy key để gọi dịch vụ, phát sinh chi phí và truy cập dữ liệu trong phạm vi quyền của key. Phải thu hồi/đổi key ngay, kiểm tra lịch sử sử dụng; chỉ xóa dòng code không xóa secret khỏi lịch sử Git. Dùng biến môi trường hoặc secret manager và không commit `.env` thật.
2. **Tại sao stateless quan trọng khi scale?** Nếu lịch sử hội thoại chỉ nằm trong RAM một instance, request tiếp theo sang instance khác sẽ không thấy state đó; restart cũng làm mất state. Đặt state dùng chung ở Redis/database để instance có thể thay thế và scale độc lập. Stateless không có nghĩa hệ thống không lưu dữ liệu, mà không phụ thuộc state riêng trong process xử lý request.
3. **Dev/prod parity nghĩa là gì trong thực tế?** Giữ phiên bản runtime, dependency và dịch vụ phụ thuộc tương đồng; kiểm thử cùng cách build/run và hợp đồng API để giảm lỗi chỉ xuất hiện khi deploy. Cấu hình và secret vẫn tách riêng theo môi trường, không dùng chung secret production cho máy cá nhân.

### Trạng thái CP1

- [x] Có ít nhất 5 anti-pattern, vị trí code và giải thích.
- [x] Có kết quả gọi develop thành công, phân biệt query và JSON.
- [x] Có bảng so sánh với cột giải thích và ví dụ sửa port kèm số dòng.
- [x] Có kiểm chứng health/readiness và request production.
- [x] Có giải thích secrets, env vars, health check, graceful shutdown và câu hỏi thảo luận.

## Part 2: Docker

Thực hiện ngày 26/11/2026 bằng Docker CLI Windows, Docker Desktop Linux engine (`desktop-linux`, linux/amd64), Docker 29.9.3 và Compose v5.7.0. Mọi lệnh build chạy từ gốc repo. Cổng 8003 dành cho container develop để tránh xung đột cổng 8000 của CP1; không thao tác dừng process CP1.

### Exercise 2.1: Dockerfile cơ bản

1. **Base image:** `python:3.11` tại `02-docker/develop/Dockerfile:8`, gồm nền hệ điều hành và Python runtime. Đây là bản full, không phải slim như đáp án minh họa trong instructor guide.
2. **Working directory:** `/app`, đặt bằng `WORKDIR /app` ở dòng 11. Các lệnh RUN, đường dẫn COPY đích tương đối và CMD chạy với working directory này.
3. **Copy requirements trước:** Dòng 14 copy requirements, dòng 17 cài packages, dòng 20 mới copy source. Khi chỉ source đổi, Docker có thể dùng lại layer cài dependencies; nếu copy source trước thì thay đổi source làm mất cache các bước phía sau. `pip --no-cache-dir` chỉ bỏ cache tải package của pip, không tắt Docker build cache.
4. **CMD và ENTRYPOINT:** CMD cung cấp lệnh/đối số mặc định; đối số sau image trong `docker run` có thể thay CMD. ENTRYPOINT xác định executable chính; với exec-form ENTRYPOINT, CMD thường cung cấp đối số mặc định. Có thể thay ENTRYPOINT bằng `--entrypoint`, nên không phải hoàn toàn cố định. Mẫu dùng `CMD ["python", "app.py"]` ở dòng 30.

`EXPOSE 8000` (dòng 27) mô tả cổng ứng dụng, không tự mở cổng host. `-p 127.0.0.1:8003:8000` mới publish cổng 8003 loopback của host tới cổng 8000 container.

### Exercise 2.2: Build và run basic container

```bash
docker build -f 02-docker/develop/Dockerfile -t my-agent:develop .
docker run -d --name k5-day14-cp2-develop -p 127.0.0.1:8003:8000 my-agent:develop
docker images my-agent:develop
docker logs k5-day14-cp2-develop
docker exec k5-day14-cp2-develop python --version
docker exec k5-day14-cp2-develop pwd
```

Kết quả debug thực tế: container ID `d42dd7730548`, `Python 3.11.18`, working directory `/app`. Log có `Application startup complete` và các request 200/422 bên dưới.

Lệnh gọi HTTP đã chạy bằng `curl.exe` từ PowerShell:

```powershell
curl.exe -sS -i http://127.0.0.1:8003/health
curl.exe -sS -i -X POST 'http://127.0.0.1:8003/ask?question=What%20is%20Docker%3F'
'{"question":"What is Docker?"}' | curl.exe -sS -i -X POST http://127.0.0.1:8003/ask -H 'Content-Type: application/json' --data-binary '@-'
```

Output thực tế (lược các HTTP header không cần thiết):

```text
GET /health — HTTP/1.1 200 OK
{"status":"ok","uptime_seconds":1.2,"container":true}

POST /ask?question=What%20is%20Docker%3F — HTTP/1.1 200 OK
{"answer":"Container là cách đóng gói app để chạy ở mọi nơi. Build once, run anywhere!"}

POST /ask với JSON, không có query — HTTP/1.1 422 Unprocessable Entity
{"detail":[{"type":"missing","loc":["query","question"],"msg":"Field required","input":null}]}
```

Develop nhận query theo chữ ký `ask_agent(question: str)`. Lệnh gửi JSON trong CODE_LAB phải điều chỉnh theo README gốc; lỗi 422 không phải lỗi Docker. Container đã build và phục vụ request thành công. Kích thước được ghi chung với advanced ở Exercise 2.3.

### Exercise 2.3: Multi-stage build

```bash
docker build -f 02-docker/production/Dockerfile -t my-agent:advanced .
docker images my-agent
docker image inspect my-agent:develop my-agent:advanced
```

- **Builder:** `python:3.11-slim AS builder`, cài `gcc`, `libpq-dev`, sau đó `pip install --user` để đặt Python dependencies vào `/root/.local`.
- **Runtime:** Bắt đầu từ `python:3.11-slim` mới, tạo `appuser`, copy packages từ builder vào `/home/appuser/.local`, copy code và mock utils. Chạy non-root với hai Uvicorn workers.
- **Vì sao nhỏ hơn:** Runtime không mang theo các layer chứa compiler/build dependencies của builder; đồng thời dùng slim thay base full của develop. Không quy toàn bộ mức giảm cho multi-stage. Không khẳng định runtime không có pip vì Dockerfile không loại bỏ pip của base image.
- **Giới hạn tái lập:** Requirements pin FastAPI/Uvicorn, nhưng base tags và dependencies bắc cầu có thể thay đổi; cùng Dockerfile chưa đảm bảo image giống từng byte ở mọi thời điểm.

Output `docker images my-agent` thực tế:

```text
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
my-agent:advanced   7270dcc89fb8        240MB         57.4MB
my-agent:develop    d8198cdd648b       1.67GB          426MB   U
```

Để tính không bị sai do số hiển thị làm tròn, đã lấy `.Size` qua `docker image inspect ... --format '{{.Id}} {{.Size}}'`:

| Image | ID (rút gọn) | Size (bytes) | MB (1 MB = 1.000.000 bytes) |
|---|---|---:|---:|
| `my-agent:develop` | `d8198cdd648b` | 1.667.775.966 | 1.667,775966 |
| `my-agent:advanced` | `7270dcc89fb8` | 239.815.409 | 239,815409 |

```text
Giảm (%) = (1.667.775.966 − 239.815.409) / 1.667.775.966 × 100
         = 85,620646064640553% ≈ 85,62%
```

Trong Docker Desktop đang dùng, `.Size` ở lần đo này khớp số làm tròn ở cột DISK USAGE; CONTENT SIZE là cột khác, không trộn hai cột để tính phần trăm. Tổng dung lượng máy thu hồi khi xóa image còn phụ thuộc layer dùng chung và build cache. Đây là số đo của hai image đã build, không lấy số ví dụ trong README và không ép theo mức giảm 50–70% minh họa.

Compose sau đó build lại cùng Dockerfile và dùng cache cho các bước cài packages/copy code; log có `CACHED`. Compose đặt tag riêng `k5-day14-docker-agent`, không thay tag `my-agent:advanced` dùng trong bảng so sánh.

### Exercise 2.4: Docker Compose stack

Tạo `.env.local` rỗng trong `02-docker/production/` nếu chưa có. File đã được Git ignore; không cần API key LLM thật. Các lệnh dùng nhất quán project riêng để không trùng stack các bài sau:

```bash
docker compose -p k5-day14-docker -f 02-docker/production/docker-compose.yml config --quiet
docker compose -p k5-day14-docker -f 02-docker/production/docker-compose.yml up -d --build
docker compose -p k5-day14-docker -f 02-docker/production/docker-compose.yml ps
docker compose -p k5-day14-docker -f 02-docker/production/docker-compose.yml logs --tail 20 agent nginx
docker compose -p k5-day14-docker -f 02-docker/production/docker-compose.yml exec -T nginx nginx -t
```

```mermaid
flowchart LR
    client[Client] -->|HTTP host port 80| nginx[Nginx :80]
    subgraph network[Docker bridge network: internal]
        nginx -->|agent:8000| agent[Agent: 1 container, 2 workers]
        agent -.->|REDIS_URL: redis:6379| redis[Redis]
        agent -.->|QDRANT_URL: qdrant:6333| qdrant[Qdrant]
    end
    redis --> redis_data[(redis_data)]
    qdrant --> qdrant_data[(qdrant_data)]
```

Docker DNS phân giải tên service trong cùng network. Agent đợi Redis/Qdrant healthy qua `depends_on`; Nginx proxy tới `agent:8000`. Agent không publish cổng trực tiếp ra host. Network tên `internal` dùng bridge nhưng không có thuộc tính `internal: true`, nên tên này không đồng nghĩa chặn toàn bộ outbound.

Các cạnh nét đứt là **kết nối được cấu hình**, chưa phải luồng truy cập dữ liệu đã thực thi: `main.py` hiện gọi mock LLM, không đọc Redis/Qdrant. Compose mặc định tạo một agent container, hai workers từ CMD; không có cấu hình hai replicas. Nginx chỉ cấu hình HTTP listen 80; publish 443 chưa tạo HTTPS/certificate.

`HEALTHCHECK` đánh dấu healthy/unhealthy; riêng nó không tự restart container. `restart: unless-stopped` xử lý khi process/container dừng, không phải mọi lần probe lỗi. Kiểm tra Qdrant ở đây chỉ thử mở TCP 6333, không chứng minh mọi chức năng database sẵn sàng.

Kết quả thực tế lúc 15:31:57 UTC+7, 26/11/2026 (rút gọn từ `compose ps`):

| Container | Image | Trạng thái | Cổng |
|---|---|---|---|
| `k5-day14-docker-agent-1` | `k5-day14-docker-agent` | Up 13 seconds (healthy) | 8000/tcp nội bộ |
| `k5-day14-docker-nginx-1` | `nginx:alpine` | Up 13 seconds | Host 80→80, 443→443 |
| `k5-day14-docker-qdrant-1` | `qdrant/qdrant:v1.9.0` | Up 23 seconds (healthy) | 6333–6334/tcp nội bộ |
| `k5-day14-docker-redis-1` | `redis:7-alpine` | Up 24 seconds (healthy) | 6379/tcp nội bộ |

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful

docker compose ... exec -T agent id
uid=999(appuser) gid=999(appuser) groups=999(appuser)
```

Lệnh HTTP đã chạy từ PowerShell:

```powershell
curl.exe -sS -i http://127.0.0.1/health
curl.exe -sS -i http://127.0.0.1/ready
'{"question":"Explain microservices"}' | curl.exe -sS -i -X POST http://127.0.0.1/ask -H 'Content-Type: application/json' --data-binary '@-'
'{}' | curl.exe -sS -i -X POST http://127.0.0.1/ask -H 'Content-Type: application/json' --data-binary '@-'
```

Output thực tế (rút gọn header; tất cả có `Server: nginx`):

```text
GET /health — HTTP/1.1 200 OK
{"status":"ok","uptime_seconds":13.5,"version":"2.0.0","timestamp":"2026-11-26T08:31:59.296939"}

GET /ready — HTTP/1.1 200 OK
{"ready":true}

POST /ask với {"question":"Explain microservices"} — HTTP/1.1 200 OK
{"answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}

POST /ask với {} — HTTP/1.1 422 Unprocessable Entity
{"detail":"question required"}
```

Các response 200 có security headers `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection: 1; mode=block`. Uptime và câu trả lời mock có thể khác khi chạy lại. Compose chỉ cảnh báo trường `version` đã obsolete và bị bỏ qua; không gây lỗi chạy, nên giữ nguyên file mẫu.

### Câu hỏi thảo luận README

1. **Vì sao copy requirements trước code?** Tách dependency ít thay đổi khỏi source thường thay đổi để tái sử dụng layer cài packages. Build lần sau không cần tải/cài lại khi requirements và các layer trước đó giữ nguyên.
2. **`.dockerignore` nên chứa gì?** `.git/`, `__pycache__/`, `*.pyc`, virtualenv, file IDE, log và secret `.env`/`.env.*`; có thể giữ `.env.example` không chứa secret. Không copy venv của host vì khác OS/architecture và làm context lớn. File áp dụng trong lần build này là `.dockerignore` ở gốc context, không phải tự động file trong `02-docker/develop/`.
3. **Mount file từ disk thế nào?** Dùng bind mount, ví dụ `--mount type=bind,source=<đường-dẫn-tuyệt-đối>,target=/app/data,readonly` với thư mục nguồn đã tồn tại; ứng dụng đọc tại `/app/data`. Named volume phù hợp dữ liệu do Docker quản lý. Stack dùng bind mount read-only cho nginx.conf và named volumes cho Redis/Qdrant. Volume tồn tại không tự bảo đảm Redis lưu mọi thay đổi: vẫn phụ thuộc cấu hình persistence của Redis.

### Trạng thái CP2

- [x] Exercise 2.1: đủ bốn câu trả lời, dẫn Dockerfile thực tế.
- [x] Exercise 2.2: build/run develop, gọi HTTP và debug bằng logs/exec.
- [x] Exercise 2.3: build advanced, đo hai image và tính giảm 85,62%.
- [x] Exercise 2.4: sơ đồ đủ bốn service, stack healthy và test qua Nginx thành công.

Sau kiểm chứng, đã dừng/xóa container test và stack riêng bằng các lệnh dưới đây; giữ image và volumes để dùng lại, không thao tác process CP1:

```bash
docker stop k5-day14-cp2-develop
docker rm k5-day14-cp2-develop
docker compose -p k5-day14-docker -f 02-docker/production/docker-compose.yml down
```

Kiểm tra sau cleanup: không còn container tên `k5-day14*`. Cổng 8000 lúc này không phản hồi; WSL không còn process `python`/`python3` và không có listener 8000. Không xác định thời điểm/nguyên nhân CP1 đã dừng; các lệnh cleanup trên chỉ tác động container CP2.

## Part 4: API Security — CP3

Thực hiện theo CHECKPOINTS dành cho lớp K5: chạy ví dụ có sẵn và trả lời Exercises 4.1–4.4, không viết lại code mẫu. Kiểm chứng ngày 26/11/2026, khoảng 16:16 UTC+7; dùng virtualenv WSL `~/.venvs/day14`, đã cài PyJWT 2.15.1 theo requirements. Develop chạy cổng 8005, production chạy cổng 8004 để tránh xung đột với bài khác. Dùng mock LLM, không phát sinh chi phí API thật.

### Exercise 4.1: API Key authentication

- `develop/app.py`: `APIKeyHeader(name="X-API-Key", auto_error=False)` đọc header; `verify_api_key()` kiểm tra key và được gắn vào `/ask` bằng `Depends(verify_api_key)`.
- Thiếu key trả **401**, key sai trả **403**, đúng key và body hợp lệ trả **200**. Đây là hành vi thực tế của code, không phải mọi lỗi auth đều trả 401.
- Key lấy từ `AGENT_API_KEY` khi import module. Rotate bằng cách tạo key mới, cập nhật env và restart ứng dụng, cập nhật client; mẫu chỉ hỗ trợ một key nên cần phối hợp đổi. Nếu key bị lộ phải thu hồi key cũ ngay, kiểm tra access log/usage và giới hạn quyền của key mới.
- Khối chạy trực tiếp của mẫu in API key ra stdout; không nên dùng cách log đó với secret thật. Lần kiểm tra dùng key demo và Uvicorn CLI nên không thực thi khối in key.

Khởi động từ thư mục develop trong Ubuntu:

```bash
source ~/.venvs/day14/bin/activate
AGENT_API_KEY=secret-key-123 python -m uvicorn app:app --host 0.0.0.0 --port 8005
```

Các lệnh PowerShell đã chạy:

```powershell
'{"question":"Hello"}' | curl.exe -sS -i http://localhost:8005/ask -H 'Content-Type: application/json' --data-binary '@-'
'{"question":"Hello"}' | curl.exe -sS -i http://localhost:8005/ask -H 'Content-Type: application/json' -H 'X-API-Key: wrong-demo-key' --data-binary '@-'
'{"question":"Hello"}' | curl.exe -sS -i http://localhost:8005/ask -H 'Content-Type: application/json' -H 'X-API-Key: secret-key-123' --data-binary '@-'
```

Output thật, lược header phụ:

```text
HTTP/1.1 401 Unauthorized
content-type: application/json

{"detail":"Missing API key. Include header: X-API-Key: <your-key>"}

HTTP/1.1 403 Forbidden
content-type: application/json

{"detail":"Invalid API key."}

HTTP/1.1 200 OK
content-type: application/json

{"question":"Hello","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
```

### Exercise 4.2: JWT authentication

`POST /auth/token` nhận tài khoản demo `student/demo123` (đính chính trong README gốc). `authenticate_user()` kiểm tra tài khoản, `create_token()` ký HS256 với `JWT_SECRET`; payload chứa `sub`, `role`, `iat`, `exp`, hết hạn sau 60 phút. Client gửi `Authorization: Bearer <JWT>`; `verify_token()` xác minh chữ ký và thời hạn rồi lấy username/role. JWT được ký, không mã hóa nội dung; không đưa secret vào payload.

Thiếu token trả 401, token hết hạn trả 401, token không hợp lệ trả 403 theo code. Demo lưu mật khẩu rõ và có JWT secret mặc định; khi triển khai thật cần secret riêng, HTTPS và lưu mật khẩu bằng hash phù hợp.

Khởi động từ thư mục production trong Ubuntu:

```bash
source ~/.venvs/day14/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn app:app --host 0.0.0.0 --port 8004
```

Lấy token trong PowerShell, chỉ lưu vào biến, không in token:

```powershell
$login = Invoke-RestMethod -Uri http://localhost:8004/auth/token -Method Post -ContentType 'application/json' -Body '{"username":"student","password":"demo123"}'
$cp3Token = $login.access_token
```

Đăng nhập đã thành công và token dùng được trong vòng lặp Exercise 4.3. Không lưu JWT thật trong bài. Gọi `/ask` thiếu token đã trả:

```text
HTTP/1.1 401 Unauthorized
www-authenticate: Bearer
content-type: application/json

{"detail":"Authentication required. Include: Authorization: Bearer <token>"}
```

### Exercise 4.3: Rate limiting

`rate_limiter.py` giữ deque timestamp cho từng user, bỏ timestamp cũ hơn 60 giây rồi kiểm tra số request còn lại. Đây là sliding window log theo timestamp (docstring gọi sliding window counter), không phải token bucket. Student/user có giới hạn **10 request/60 giây**, teacher/admin có **100 request/60 giây**.

`app.py` chọn limiter theo role đã xác minh trong JWT. Admin không bỏ giới hạn hoàn toàn mà dùng hạn mức cao hơn. Nếu cần miễn giới hạn, phải kiểm tra role đáng tin cậy phía server trước khi bỏ qua limiter; không tin header role do client tự khai. Các trường `daily_limit` trong DEMO_USERS chưa được dùng để thực thi quota ngày.

Vòng curl thực tế đã chạy sau khi lấy token, không gọi `/ask` hợp lệ trước vòng này:

```powershell
for ($i = 1; $i -le 20; $i++) {
    Write-Output "Request $i"
    '{"question":"Explain JWT"}' | curl.exe -sS -i http://localhost:8004/ask -H 'Content-Type: application/json' -H "Authorization: Bearer $cp3Token" --data-binary '@-'
}
```

Kết quả: **request 1–10 trả 200; request 11–20 trả 429**. Ví dụ request 1 và 11 (trích output thật, lược header phụ):

```text
Request 1
HTTP/1.1 200 OK
date: Thu, 26 Nov 2026 09:16:57 GMT
content-type: application/json

{"question":"Explain JWT","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé.","usage":{"requests_remaining":9,"budget_remaining_usd":1.6e-05}}

Request 11
HTTP/1.1 429 Too Many Requests
date: Thu, 26 Nov 2026 09:16:59 GMT
x-ratelimit-limit: 10
x-ratelimit-remaining: 0
x-ratelimit-reset: 1795684679
retry-after: 59
content-type: application/json

{"detail":{"error":"Rate limit exceeded","limit":10,"window_seconds":60,"retry_after_seconds":59}}
```

Client nên chờ theo `Retry-After`. Lần chạy khác có thể bị chặn sớm nếu user đã gọi trong 60 giây trước đó. Limiter lưu RAM nên restart làm mất quota; nhiều workers/instances có bộ đếm riêng, cần backend dùng chung như Redis khi scale.

### Exercise 4.4: Cost guard

**Hành vi mẫu:** `CostGuard` đặt $1/user/ngày, $10 tổng, cảnh báo từ 80%. `check_budget()` chạy trước mock LLM; vượt budget user trả 402, vượt global budget trả 503. Sau response, `record_usage()` cộng token và chi phí mô phỏng. Các hệ số giá trong file chỉ là tham số demo, không phải xác nhận giá dịch vụ hiện hành.

Lệnh xem usage đã chạy sau vòng 20 request:

```powershell
curl.exe -sS http://localhost:8004/me/usage -H "Authorization: Bearer $cp3Token"
```

```json
{"user_id":"student","date":"2026-11-26","requests":10,"input_tokens":40,"output_tokens":308,"cost_usd":0.000191,"budget_usd":1.0,"budget_remaining_usd":0.999809,"budget_used_pct":0.0}
```

Chỉ 10 request thành công được ghi usage; các request bị rate limit chặn trước khi gọi mock. Chưa kiểm thử HTTP 402/503 trong lần này vì không tiêu hết budget.

**Giới hạn phát hiện khi đọc code:** `/ask` gán `usage.total_cost_usd` vào trường tên `budget_remaining_usd`, nên tên field đó bị sai nghĩa; dùng `/me/usage` để xem số tiền còn lại đúng. Global cost chưa reset theo ngày dù có biến `_global_today`; ngày của user dùng múi giờ hệ thống dù thông báo ghi UTC. Budget chỉ kiểm tra số đã dùng, chưa dự trù request kế tiếp, nên có thể vượt ngưỡng sau một request. RAM không giữ được dữ liệu qua restart và không chia sẻ giữa instances.

**Cách làm bài Redis $10/tháng trong CODE_LAB:** dùng khóa `budget:{user_id}:{YYYY-MM}` theo UTC. Trước khi gọi LLM, ước tính chi phí từ input và giới hạn output; kiểm tra `spent + estimated_cost <= 10`, nếu đạt thì đặt trước khoản chi phí đó. Tháng mới dùng khóa mới nên số dư bắt đầu lại; TTL dùng để dọn khóa cũ, không dùng TTL 32 ngày làm mốc reset tháng. Kiểm tra và tăng số tiền phải nằm trong một Redis Lua script hoặc transaction có retry để hai request đồng thời không cùng vượt ngân sách. Lưu tiền bằng đơn vị nguyên nhỏ (ví dụ micro-dollar), từ chối chi phí âm/không hữu hạn. Khi có usage thực tế, điều chỉnh phần đã đặt trước đúng một lần theo request ID; khi Redis lỗi cần từ chối gọi LLM thay vì bỏ qua bảo vệ. Dùng persistence phù hợp để restart Redis không làm mất số đã chi.

Logic cốt lõi cần nguyên tử tại Redis:

```text
spent = số đã dùng của khóa user/tháng, mặc định 0
if spent + estimated_cost > 10 USD:
    return False
reserve estimated_cost; đặt thời điểm hết hạn để dọn khóa
return True
```

Theo CHECKPOINTS K5, CP3 yêu cầu giải thích cách làm cost guard và chạy mẫu; không tuyên bố demo hiện tại đã tích hợp Redis hay đã kiểm thử budget tháng. Rate limit hạn chế tốc độ request; cost guard hạn chế tổng tiền. Request ít nhưng dài vẫn tốn nhiều tiền nên cần cả hai.

### Câu hỏi thảo luận và trạng thái CP3

- API key phù hợp tích hợp service/internal đơn giản; JWT phù hợp token có danh tính, role, thời hạn; OAuth2 là cơ chế ủy quyền, có thể dùng JWT làm định dạng access token. Với đăng nhập danh tính thường dùng OpenID Connect trên OAuth2.
- Hạn mức thực tế dựa trên khả năng phục vụ, thời gian đáp ứng, chi phí mỗi request và loại tài khoản; 10/100 request/phút là mức của bài demo, không phải mức mặc định phù hợp mọi agent.
- Phát hiện key lộ qua bất thường traffic, chi phí, nguồn IP và lỗi auth; thu hồi/rotate key, rà log, điều tra phạm vi và thông báo bên bị ảnh hưởng theo quy trình.
- [x] Exercise 4.1: giải thích API key và có kết quả 401/403/200.
- [x] Exercise 4.2: lấy JWT đúng endpoint, dùng token gọi API thành công.
- [x] Exercise 4.3: vòng curl 20 lần chứng minh 10 response 200 và 10 response 429.
- [x] Exercise 4.4: giải thích cost guard mẫu, usage thực tế và thiết kế Redis theo yêu cầu bài.

## Part 5: Scaling & Reliability — CP4

Theo CHECKPOINTS K5, chạy ví dụ có sẵn và giải thích Exercises 5.1–5.5. Develop kiểm tra trên WSL cổng 8006; production dùng project `k5-day14-scaling`, Nginx cổng 8080 và endpoint `/chat`.

### Exercise 5.1: Health và readiness

Liveness cho biết process còn phục vụ được; readiness cho biết có nên nhận traffic nghiệp vụ. Khi Redis lỗi, nên giữ liveness 200 để tránh restart hàng loạt nhưng readiness trả 503 để rút khỏi luồng traffic. Platform/load balancer phải được cấu hình probe tương ứng mới sử dụng các kết quả này.

Kết quả develop ngày 26/11/2026 qua HTTP thực tế:

```text
GET /health — 200
{"status":"ok","uptime_seconds":0.4,"version":"1.0.0","environment":"development","timestamp":"2026-11-26T09:24:52.005422+00:00","checks":{"memory":{"status":"ok","note":"psutil not installed"}}}
GET /ready — 200
{"ready":true,"in_flight_requests":1}
```

Virtualenv chưa có psutil nên nhánh fallback được dùng; không có số đo RAM ở kết quả này. Middleware tính cả request `/ready` vào in-flight nên giá trị 1 không chứng minh đang có một request nghiệp vụ khác. Develop kiểm tra cờ `_is_ready`; production kiểm tra Redis khi đã kết nối Redis lúc startup.

### Exercise 5.2: Graceful shutdown

Chạy `PORT=8006 python app.py` trong thư mục develop. Script kiểm chứng tạm dùng hai thread gửi POST `/ask?question=hello`, sau 0,5 giây gửi SIGTERM tới đúng process server vừa tạo. Kết quả thật:

```text
SIGTERM at 0.5
REQUEST 200 {"answer":"Đây là câu trả lời từ AI agent (mock). Trong production, đây sẽ là response từ OpenAI/Anthropic."}
REQUEST 200 {"answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}
EXIT 0 elapsed 6.29
INFO: Shutting down
INFO: POST /ask?question=hello HTTP/1.1 200 OK
INFO: POST /ask?question=hello HTTP/1.1 200 OK
INFO: Waiting for application shutdown.
INFO: 🔄 Graceful shutdown initiated...
INFO: ✅ Shutdown complete
INFO: Application shutdown complete.
```

Cả hai request hoàn thành, process thoát an toàn. Uvicorn quản lý dừng nhận kết nối và chờ request; lifespan thực hiện cleanup sau đó. Không khẳng định `/ready` có thể trả 503 ngay khi nhận SIGTERM: cờ được đổi trong lifespan shutdown, sau bước drain của Uvicorn. Mock `ask()` gọi `time.sleep` khoảng 3 giây trong endpoint async, làm block event loop nên hai request mất tổng khoảng 6 giây. Để xử lý song song cần chuyển tác vụ blocking sang thread pool hoặc dùng I/O async. SIGKILL không cho phép cleanup như SIGTERM.

### Exercise 5.3: Stateless design

Các instance có RAM riêng nên lưu history trong dict sẽ làm mất mạch hội thoại khi request sang instance khác hoặc instance restart. Mẫu production lưu JSON dưới khóa Redis `session:{session_id}`, TTL 3600 giây được gia hạn mỗi lần ghi; tối đa 20 messages. Client gửi cùng session_id để mọi instance đọc cùng history. Mock chỉ dùng câu hỏi hiện tại, chưa đưa history vào prompt.

Cần kiểm tra `storage=redis`: mẫu fallback sang RAM nếu Redis không kết nối được lúc import, khi đó scale không bảo đảm đúng state. Redis trong Compose chưa có volume persistence; session sống qua việc dừng agent nhưng không được đảm bảo qua việc xóa/tạo lại Redis. Thao tác read-modify-write history chưa nguyên tử, có thể mất cập nhật nếu nhiều request cùng session chạy đồng thời. Field `turn` mẫu cộng thêm 1 sau khi đã lưu câu hỏi, nên dùng số message trong history để xác minh số lượt.

### Exercise 5.4–5.5: Load balancing và test stateless

Chạy stack từ `05-scaling-reliability/production/` bằng `docker compose -p k5-day14-scaling up -d --build --scale agent=3`, kiểm tra `python test_stateless.py`, sau đó dọn bằng `docker compose -p k5-day14-scaling down`.

Kết quả thực tế từ `test_stateless.py`:

```text
Session ID: f18f466e-a7e1-4074-88f4-3a5636476172
Total requests: 5
Instances used: {'instance-db2ce3', 'instance-e20c2e', 'instance-0acd9b'}
✅ All requests served despite different instances!

--- Conversation History ---
Total messages: 10
✅ Session history preserved across all instances via Redis!
```

Nginx phân phối 5 request qua cả 3 instance (`instance-0acd9b`, `instance-e20c2e`, `instance-db2ce3`), nhưng toàn bộ 10 message (5 câu hỏi + 5 câu trả lời) vẫn được lưu và truy xuất đầy đủ nhờ Redis dùng chung.

## Part 3: Cloud Deployment — CP6

Theo CHECKPOINTS K5, Part 3 deploy trực tiếp agent hoàn thiện ở `06-lab-complete/` lên Railway bằng Railway CLI.

### Exercise 3.1: Railway deployment

- **Public URL:** `https://agent-production-c1bb1baf.up.railway.app`
- **Project / Services:** `k5-day14-agent` gồm service `agent` (build từ `06-lab-complete/Dockerfile` qua `railway.toml`) và service `Redis` (`redis:8.2`).
- **Biến môi trường trên Railway:** `REDIS_URL=${{Redis.REDIS_URL}}`, `AGENT_API_KEY` (secret), `ENVIRONMENT=production`, `RATE_LIMIT_PER_MINUTE=10`, `DAILY_BUDGET_USD=1.0`, `LOG_LEVEL=INFO` (Railway tự inject `PORT`).
- **Kiểm chứng thực tế:**
  - `GET /health` → `200` (`{"status":"ok","environment":"production"}`)
  - `GET /ready` → `200` (`{"ready":true}`)
  - `POST /ask` (không có `X-API-Key`) → `401`
  - `POST /ask` (có `X-API-Key`) → `200` (`{"question":"Hello","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}`)
  - `check_production_ready.py --skip-docker --public-url https://agent-production-c1bb1baf.up.railway.app` xác nhận `Public URL: GET https://agent-production-c1bb1baf.up.railway.app/health → 200`.

### So sánh `railway.toml` và `render.yaml`

| Tiêu chí | `railway.toml` | `render.yaml` |
|---|---|---|
| Cấu hình build | `[build] builder = "DOCKERFILE"`, `dockerfilePath = "Dockerfile"` | Khai báo dưới `services:` với `type: web`, `runtime: docker` |
| Health check | `[deploy] healthcheckPath = "/health"` | `healthCheckPath: /health` |
| Secret / Env vars | Đặt qua Railway Dashboard hoặc `railway variable set` (hỗ trợ reference `${{Redis.REDIS_URL}}`) | Khai báo `envVars:` trong Blueprint; secret dùng `generateValue: true` hoặc `sync: false` |
| Redis | Thêm database service (`railway add --database redis`) và nối qua biến reference | Tự khai báo thêm service Redis hoặc dùng managed Redis trong `render.yaml` |

### Exercise 3.3: Cloud Run pipeline (`03-cloud-deployment/production-cloud-run/`)

- `cloudbuild.yaml` định nghĩa pipeline CI/CD 4 bước: chạy `pytest` (`test`) → build Docker image có tag `$COMMIT_SHA` và `latest` kèm layer cache (`build`) → push image lên `gcr.io/$PROJECT_ID/ai-agent` (`push`) → triển khai lên Cloud Run vùng `asia-southeast1` (`deploy`) với `--min-instances=1`, `--max-instances=10` và lấy secret từ Secret Manager (`--set-secrets`).
- `service.yaml` mô tả cấu hình Knative Service cho Cloud Run: giữ `minScale: "1"`, `maxScale: "10"`, concurrency 80 request/instance, giới hạn CPU/RAM (`1 CPU`, `512Mi`), nạp secret từ Secret Manager (`secretKeyRef`), và cấu hình `livenessProbe` (`/health`) cùng `startupProbe` (`/ready`).

## Part 6: Final Project — CP5

Hoàn thiện toàn bộ các file TODO trong `06-lab-complete/` (`app/config.py`, `app/redis_client.py`, `app/auth.py`, `app/rate_limiter.py`, `app/cost_guard.py`, `app/main.py`, `Dockerfile`, `docker-compose.yml`, `.dockerignore`, `.env.example`, `railway.toml`) và chạy `check_production_ready.py` trong WSL2:

```text
================================================================
  📋 Checklist Deliverable
     ✅ Dockerfile (multi-stage, < 500 MB)
     ✅ docker-compose.yml (agent + redis)
     ✅ .dockerignore
     ✅ Health check endpoint (GET /health)
     ✅ Readiness endpoint (GET /ready)
     ✅ API Key authentication
     ✅ Rate limiting
     ✅ Cost guard
     ✅ Config từ environment variables
     ✅ Structured logging
     ✅ Graceful shutdown
     ✅ Public URL ready (Railway / Render config)
----------------------------------------------------------------
  Result: 12/12 tiêu chí đạt · 41/41 checks passed
  🎉 PASS 12/12 — PRODUCTION READY! Deploy nào!
================================================================
```

## AI log

### 26/11/2026 — CP8 (Observability stack & screenshots)

- **Yêu cầu:** Chạy CP8 và chụp ảnh dashboard/observability.
- **Hỗ trợ:**
  - Sửa `ENV PYTHONUSERBASE=/home/agent/.local` trong `06-lab-complete/benchmark-observability/production/Dockerfile` để `uvicorn` tìm thấy dependencies cài bằng `--user`.
  - Chạy stack `k5-day14-observability` với Locust headless `scale=1` và `scale=3` (mỗi lần 2 phút, 100 users), copy `scale_1*.csv` và `scale_3*.csv` sang `benchmark-results/`.
  - Kích hoạt sự cố (`MOCK_ERROR_RATE=0.2` + `docker pause agent-2`), xác nhận 3 alert cùng firing (`LLMCostBurnRateHigh`, `AgentHighErrorRate`, `AgentInstanceDown`).
  - Dùng `chrome.exe --headless=new` chụp `grafana-dashboard.png`, `jaeger-slow-trace.png`, `jaeger-error-trace.png`, `prometheus-alert-firing.png` vào `screenshots/`; dọn stack bằng `docker compose -p k5-day14-observability down -v` và điền đầy đủ mục 4–6 của `BENCHMARK_REPORT.md`.

### 26/11/2026 — CP7 (Benchmark local)

- **Yêu cầu:** Hoàn thành CP7 (`06-lab-complete/benchmark-observability/develop/`).
- **Hỗ trợ:**
  - Cài `prometheus-client==0.26.0` và `httpx==0.27.2` vào virtualenv WSL2 `~/.venvs/day14`, khởi động agent v1 (cổng 8001) và v2 (cổng 8002).
  - Chạy `load_test.py` ở 4 mức concurrency (`1, 10, 50, 100`), 3 mức `MOCK_SLOW_RATE` (`0, 0.03, 0.1`), và `eval/run_eval.py` cho v1, v2.
  - Bổ sung `KNOWLEDGE_BASE` trong `06-lab-complete/benchmark-observability/develop/utils/mock_llm.py` cho `security-02` và `scaling-03`, chạy lại `run_eval.py --min-accuracy 1.0 --baseline reports/eval_v2.json` đạt **100.0% (23/23)**, 0 regression (`✅ PASS`), và kiểm tra CI gate cho v1 trả exit code `1`.
  - Copy toàn bộ JSON sang `reports/` ở gốc repo và điền mục 1–3 của `BENCHMARK_REPORT.md`.

### 26/11/2026 — CP4 (5.4–5.5), CP5 (`06-lab-complete`) & CP6 (Railway CLI)

- **Yêu cầu:** Kiểm tra lại các phần đã làm và dùng Railway CLI để hoàn thiện phần deploy lên Railway.
- **Hỗ trợ:**
  - Chạy hoàn tất Exercise 5.4–5.5 (`docker compose -p k5-day14-scaling up -d --build --scale agent=3` và `python test_stateless.py`), xác nhận 3 instance phục vụ 5 request và lưu đủ 10 message qua Redis, sau đó `down` stack.
  - Hoàn thiện `06-lab-complete/` đạt `PASS 12/12` (41/41 checks passed) khi chạy `check_production_ready.py` đầy đủ trong WSL2 (image `238 MB`, graceful shutdown `0.9s`).
  - Dùng Railway CLI tạo project `k5-day14-agent`, thêm `Redis` và service `agent`, đặt biến môi trường (`REDIS_URL=${{Redis.REDIS_URL}}`, `AGENT_API_KEY`, `ENVIRONMENT=production`, ...), tạo domain `https://agent-production-c1bb1baf.up.railway.app` và deploy thành công.
  - Tạo `DEPLOYMENT.md` và cập nhật `MISSION_ANSWERS.md` (Part 3, Part 5.4–5.5, Part 6).
- **Kiểm tra thực tế:** `/health` → 200, `/ready` → 200, `/ask` thiếu key → 401, `/ask` đúng key → 200; `check_production_ready.py --public-url` xác nhận public URL `/health` trả 200.

### 26/11/2026 — CP3

- **Yêu cầu:** Hoàn thiện CP3 theo README API Gateway, Part 4 CODE_LAB và CHECKPOINTS K5.
- **Hỗ trợ:** Codex cài PyJWT vào virtualenv, khởi động develop cổng 8005, dùng production cổng 8004 đã chạy từ phiên trước; lấy JWT vào biến, chạy curl để thu 401/403/200/429 và usage. Bổ sung Part 4, giải thích Redis và các giới hạn mẫu; không lưu JWT vào bài, không sửa code mẫu theo hướng dẫn K5.
- **Kiểm tra của AI:** API-key thiếu/sai/đúng; JWT thiếu; 20 request student; xem usage sau vòng lặp. Lỗi PowerShell trước đó đã được khắc phục bằng curl.exe; kết quả trong Part 4 lấy từ lần chạy thành công.
- **Phần tự kiểm tra của người học:** Chưa được xác nhận cho CP3; cần tự tái hiện lệnh và giải thích được status, quota và cost guard trước khi nộp.

### 26/11/2026 — CP2

- **Yêu cầu:** Đọc README Docker, đối chiếu CODE_LAB.md, lập lại kế hoạch và thực hiện Exercises 2.1–2.4.
- **Hỗ trợ nhận được:** Codex bổ sung Part 2, giải thích Dockerfile/cache/multi-stage, vẽ sơ đồ Compose, lưu số đo và response thực tế. Giữ nguyên Part 1 cùng phần tự kiểm tra CP1 mà người học đã bổ sung.
- **Kiểm tra do AI thực hiện:** Build `my-agent:develop` và `my-agent:advanced`, chạy container develop, kiểm tra 200/422, đọc logs/exec; đo `.Size` và tính giảm 85,62%. Tạo `.env.local` rỗng được ignore; chạy stack project `k5-day14-docker`, xác nhận ba service healthy, Nginx config hợp lệ, agent non-root, HTTP qua proxy trả 200/422. Không sửa source, Dockerfile hay Compose mẫu; dừng các container CP2 sau kiểm tra, giữ image/volumes.
- **Phần người học tự sửa/tự kiểm tra CP2:** Chưa được xác nhận trong phiên hỗ trợ. Người học cần đọc lại câu trả lời và tự tái hiện lệnh để giải thích được số đo, cách map port và sơ đồ; không coi kiểm tra do AI chạy là tự thực hiện.

### 26/11/2026 — CP1

- **Yêu cầu:** Đọc README phần localhost/production, kiểm tra terminal và hoàn thiện CP1; sau đó yêu cầu thực hiện kế hoạch.
- **Hỗ trợ nhận được:** Codex đọc code và yêu cầu checkpoint, viết Part 1, chỉ ra query/body khác nhau, giới hạn `.env`, logging và shutdown; chạy kiểm chứng HTTP thực tế bằng virtualenv WSL và ghi kết quả vào bài.
- **Kiểm tra do AI thực hiện:** Xác nhận process production qua `/proc`, Python/dependency versions; chạy develop tạm cổng 8003, kiểm tra 200/422/404; kiểm tra production cổng 8000 trả 200/422. Dừng server test và giữ server production. Không sửa code ứng dụng, không dùng API key LLM thật.
- **Phần người học tự kiểm tra:** Tự thiết lập Ubuntu WSL2,
  tạo virtualenv, cài dependencies, khởi động Develop và
  Production Server, kiểm thử /ask, /health, /ready và
  /metrics. Xử lý lỗi port 8000 bị chiếm do tiến trình
  bị tạm dừng

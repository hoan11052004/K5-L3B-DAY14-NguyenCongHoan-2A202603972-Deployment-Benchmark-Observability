# Benchmark & Observability Report — Day 14

> Mọi con số dưới đây được lấy trực tiếp từ các file JSON trong `reports/` (CP7, chạy ngày 26/11/2026). Phần 4–5 (Observability stack & Locust scaling) thuộc CP8.

**Họ tên:** Nguyễn Công Hoàn (K5-L3B, MSSV: 2A202603972)
**Ngày chạy:** 26/11/2026
**Môi trường:** Ubuntu (WSL 2), Python 3.14.4 (`/home/hoannc/.venvs/day14`), FastAPI 0.115.0, Uvicorn 0.30.0 (1 process local)

---

## 1. SLO của agent

| SLI | SLO | Lý do chọn ngưỡng này |
|---|---|---|
| p95 latency `/ask` | ≤ 500 ms | Với mock latency ~120–180 ms + retrieval ~20 ms, 95% request thông thường hoàn thành dưới ~250 ms; ngưỡng 500 ms đảm bảo trải nghiệm mượt cho người dùng và phát hiện sớm khi nghẽn concurrency hoặc tail latency tăng cao. |
| Error rate `/ask` | ≤ 2.0 % | `MOCK_ERROR_RATE` mặc định là 1% (`0.01`); đặt error budget 2% cho phép dung sai dao động nhẹ nhưng vẫn bắt được lỗi upstream tăng bất thường. |
| Accuracy trên golden dataset | ≥ 80 % (và ≥ 100 % sau khi sửa KB, không regression) | Đảm bảo agent trả lời đúng kiến thức cốt lõi trước khi deploy; kết hợp `--baseline` để chặn regression trên từng câu hỏi. |

---

## 2. Benchmark hiệu năng (develop, `load_test.py`)

### 2.1 Concurrency vs latency (agent v2)

| Concurrency | RPS | p50 (ms) | p95 (ms) | p99 (ms) | Error rate | SLO |
|---|---:|---:|---:|---:|---:|---|
| 1 | 4.22 | 188.3 | 219.7 | 1692.4 | 1.00% | ✅ PASS |
| 10 | 33.34 | 190.2 | 221.8 | 1693.7 | 0.67% | ✅ PASS |
| 50 | 111.52 | 195.6 | 234.5 | 1693.1 | 1.67% | ✅ PASS |
| 100 | 64.42 | 301.5 | 2783.6 | 3034.4 | 2.00% | ❌ FAIL (p95 > 500 ms) |

**Nhận xét:** RPS **không** tăng tuyến tính mãi theo concurrency. Từ concurrency 1 → 10 → 50, RPS tăng mạnh (4.22 → 33.34 → 111.52 req/s) vì agent xử lý async I/O (`await asyncio.sleep`) nên event loop xử lý song song nhiều request cùng lúc. Tuy nhiên ở concurrency = 100, RPS **giảm xuống 64.42 req/s** và p95 vọt lên **2783.6 ms** (vi phạm SLO) do bão hòa event loop / connection / CPU của 1 worker process khi hàng đợi request tăng cao.

### 2.2 Tail latency (`--requests 300 --concurrency 20`)

| `MOCK_SLOW_RATE` | avg (ms) | p95 (ms) | p99 (ms) |
|---|---:|---:|---:|
| 0 | 189.7 | 217.5 | 222.7 |
| 0.03 (mặc định) | 214.9 | 219.0 | 1679.0 |
| 0.1 | 339.0 | 1693.9 | 1718.5 |

**Nhận xét:** **p99** (và **p95** khi tỷ lệ chậm vượt 5%) nhạy nhất với các request chậm bất thường: khi `MOCK_SLOW_RATE` tăng từ `0` lên `0.03`, `avg` chỉ tăng nhẹ từ `189.7 ms` lên `214.9 ms` (vẫn trông bình thường), nhưng **p99 nhảy vọt từ `222.7 ms` lên `1679.0 ms`**. Khi lên `0.1` (10% request chậm), cả p95 (`1693.9 ms`) và p99 (`1718.5 ms`) đều vượt xa ngưỡng SLO 500 ms dù `avg` mới là `339.0 ms`. Vì vậy SLO không nên đặt theo average vì average che giấu trải nghiệm tệ của nhóm người dùng gặp tail latency.

---

## 3. Benchmark chất lượng (develop, `eval/run_eval.py`)

| Chỉ số | Agent v1 | Agent v2 | Agent v2 (sau khi sửa KB) |
|---|---|---|---|
| Accuracy | 4.3% (1/23) | 91.3% (21/23) | 100.0% (23/23) |
| Avg tokens / câu | 56.8 | 108.8 | 113.5 |
| Tổng cost (USD) | $0.000400 | $0.000758 | $0.000789 |
| Cost / câu đúng (USD) | $0.00039975 | $0.00003607 | $0.00003432 |
| Quality gate | ❌ FAIL (so với v2: 20 regression, exit code 1) | ✅ PASS (so với v1: +87.0 điểm %, 0 regression) | ✅ PASS (min-accuracy 1.0, 0 regression) |

**Những câu v2 trả lời sai ban đầu và cách bạn sửa:**

| ID | Keyword bị thiếu | Bạn đã sửa gì |
|---|---|---|
| `security-02` | `token`, `hết hạn`, `chữ ký` | Thêm entry `(["jwt", "api key"], ...)` vào `KNOWLEDGE_BASE` trong `06-lab-complete/benchmark-observability/develop/utils/mock_llm.py` giải thích JWT là token có chữ ký số và thời gian hết hạn. |
| `scaling-03` | `cpu`, `memory`, `custom metrics` | Thêm entry `(["kubernetes", "hpa"], ...)` vào `KNOWLEDGE_BASE` giải thích Kubernetes HPA scale dựa trên CPU, memory và custom metrics. |

**Nhận xét về trade-off chất lượng / chi phí / latency giữa v1 và v2:**
Agent v2 thêm bước retrieval từ `KNOWLEDGE_BASE` nên prompt dài hơn (avg tokens tăng từ 56.8 lên 113.5 tokens/câu) và tổng cost tăng gần gấp đôi ($0.000400 → $0.000789), latency p95 tăng nhẹ (~20–30 ms). Đổi lại, accuracy tăng từ **4.3% lên 100.0%**, giúp **cost / câu đúng giảm hơn 11 lần** ($0.00039975 → $0.00003432).

**Quality gate trong CI:**
Khi chạy `python eval/run_eval.py --url http://127.0.0.1:8001 --baseline reports/eval_v2.json` cho v1, script báo `❌ FAIL` (20 câu regression) và trả về **exit code `1`**. Trong GitHub Actions có thể chặn merge bằng 1 bước chạy lệnh eval trên PR:

```yaml
- name: Run Agent Quality Gate
  run: |
    cd 06-lab-complete/benchmark-observability/develop
    python eval/run_eval.py --url http://127.0.0.1:8002 --min-accuracy 0.8 --baseline reports/eval_v2.json
```

Nếu accuracy dưới ngưỡng hoặc có regression so với baseline, `run_eval.py` thoát với mã `1` khiến job CI fail và chặn merge.

---

## 4. Observability stack (production) — *(CP8)*

### 4.1 Screenshot

- [x] Dashboard Grafana khi đang có tải (`screenshots/grafana-dashboard.png` — thấy rõ 4 Golden Signals, Latency p50/p95/p99, Requests/s và Cost burn rate)
- [x] Một trace chậm trong Jaeger (`screenshots/jaeger-slow-trace.png` — trace `ac6436b596fcb2df6a67e261c8d4fd84`, 1.7s)
- [x] Một trace lỗi trong Jaeger (`screenshots/jaeger-error-trace.png` — trace `7ae99250da11f15c928d172982096481`, HTTP 503)
- [x] Trang Alerts của Prometheus với ít nhất 2 alert đang **firing** (`screenshots/prometheus-alert-firing.png` — 3 alerts cùng firing: `LLMCostBurnRateHigh`, `AgentHighErrorRate`, `AgentInstanceDown`)

### 4.2 Thí nghiệm "phá hệ thống"

| # | Thay đổi | Alert nào firing | Thời gian từ lúc đổi → firing | Panel nào phản ánh rõ nhất |
|---|---|---|---|---|
| A | `MOCK_ERROR_RATE=0.2` (chạy thực tế với Locust) | `AgentHighErrorRate` (`> 5%`, `for: 1m`) | ~1 phút 10 giây (tải bắt đầu 17:36:37, rule `activeAt` 10:36:47Z) | `Error rate` và `Requests/s theo status code` (cột 503) |
| B | `MOCK_SLOW_RATE=0.3` *(theo `alert_rules.yml`, chưa chạy riêng)* | `AgentHighLatencyP95` (`p95 > 1s`, `for: 2m`) | ~2 phút (theo cấu hình `for: 2m`) | `Latency /ask — p50 / p95 / p99` |
| C | `LLM_MODEL=mock-llm-large` *(theo `alert_rules.yml`; trong test tải Locust với `mock-llm-small` ở 100 users, `LLMCostBurnRateHigh` đã firing)* | `LLMCostBurnRateHigh` (`> $2/giờ`, `for: 2m`) | ~2 phút | `Cost burn rate (USD/giờ)` |
| D | `docker pause` 1 instance (`agent-2`, chạy thực tế) | `AgentInstanceDown` (`up == 0`, `for: 30s`) | ~30–45 giây (pause lúc 17:36:14, `for: 30s`) | `Instances` (Golden Signals) |
| E | `AGENT_VERSION=v1` | Không có alert nào firing | — | Không có panel metric nào báo lỗi (HTTP vẫn 200) |

**Thí nghiệm E không làm alert nào firing. Bạn sẽ phát hiện loại sự cố này trong production bằng cách nào?**

Alert hạ tầng/HTTP chỉ phát hiện lỗi 5xx, latency cao hoặc instance chết, không phát hiện được **suy giảm chất lượng câu trả lời** (v1 vẫn trả HTTP 200 nhanh và rẻ hơn). Để phát hiện sự cố kiểu E trong production cần:
1. Chạy **eval định kỳ / trong CI/CD** trên golden dataset với `--baseline` trước khi deploy (quality gate chặn merge nếu accuracy giảm).
2. Theo dõi **online quality metrics** (tỉ lệ user thumbs-up/down, tỉ lệ fallback/retrieval hit ratio, hoặc LLM-as-judge sampling trên traffic thật) và đặt alert khi `retrieval_hit_ratio` tụt bất thường.

### 4.3 Debug bằng trace

Chọn 1 trace chậm nhất tìm được trong Jaeger (`screenshots/jaeger-slow-trace.png`):

- `trace_id`: `ac6436b596fcb2df6a67e261c8d4fd84`
- Tổng thời gian: `1716.2 ms` (~1.7s trên Jaeger UI)
- Span chiếm nhiều thời gian nhất: `chat mock-llm-small` (~`1691 ms`, ~`98.5%` tổng thời gian; trong khi `agent.retrieve_context` chỉ mất `24.9 ms`)
- Dòng log tương ứng (grep theo `trace_id` từ `docker compose -p k5-day14-observability logs agent`):

```json
{"ts": "2026-11-26T10:34:59.648459+00:00", "level": "INFO", "service": "observable-agent", "instance": "b20cd0d1243b", "event": "http_request", "trace_id": "ac6436b596fcb2df6a67e261c8d4fd84", "span_id": "0c5d14ba756283f1", "request_id": "468ba1f0f2cd", "method": "POST", "route": "/ask", "status": 200, "ms": 1716.2}
```

Trace lỗi đối chiếu (`screenshots/jaeger-error-trace.png`, `trace_id`: `7ae99250da11f15c928d172982096481`, HTTP 503):

```json
{"ts": "2026-11-26T10:35:01.165515+00:00", "level": "INFO", "service": "observable-agent", "instance": "6219ca13bdff", "event": "http_request", "trace_id": "7ae99250da11f15c928d172982096481", "span_id": "11267998e5e94824", "request_id": "8ef516c87794", "method": "POST", "route": "/ask", "status": 503, "ms": 112.0}
```

---

## 5. Benchmark scaling (production, Locust headless, 100 users, 2 phút) — *(CP8)*

Số liệu lấy từ `benchmark-results/scale_1_stats.csv` và `benchmark-results/scale_3_stats.csv` (dòng `Aggregated` / `POST /ask`):

| Số instance | RPS (`Aggregated` / `/ask`) | p50 (ms) | p95 (ms) | p99 (ms) | Failures |
|---|---:|---:|---:|---:|---:|
| 1 | 66.48 / 60.47 | 190 | 240 | 1700 | 74 / 7954 (0.93%) |
| 3 | 66.19 / 60.20 | 190 | 230 | 1700 | 70 / 7917 (0.88%) |

**Giải thích kết quả:** Ở mức tải 100 Locust users (mỗi user chờ ngẫu nhiên `wait_time` giữa các request), `scale=3` chỉ cải thiện nhẹ p95 (`240 ms` → `230 ms`) còn RPS giữ nguyên ~`66 req/s`. Nguyên nhân là vì agent xử lý async I/O nên **1 instance chưa bị bão hòa** ở ~66 req/s; nút thắt nằm ở **tốc độ sinh tải của client (`wait_time`) và thời gian chờ mock LLM (`~190 ms` median)** chứ chưa phải CPU hay số instance. Khi concurrency tăng vượt ngưỡng bão hòa của 1 process (như mức `c=100` không có wait_time ở mục 2.1), lúc đó scale lên 3 instance mới giúp tăng RPS và giảm p95 rõ rệt.

---

## 6. Kết luận

- 3 điều học được về benchmark & observability:
  1. **Latency trung bình che giấu tail latency:** cần dùng `p95`/`p99` làm SLO vì chỉ 3% request chậm đã đẩy `p99` lên gần 1.7 giây trong khi `avg` vẫn bình thường.
  2. **Chất lượng không tự phản ánh qua HTTP metrics:** cần golden dataset eval + baseline quality gate trong CI để chặn regression mà Prometheus/Grafana không tự thấy được.
  3. **Liên kết 3 trụ cột (Metrics → Traces → Logs):** Grafana cho biết *khi nào* p95/error tăng, Jaeger chỉ ra *span nào* chậm/lỗi (`chat mock-llm-small`), và `trace_id` giúp truy thẳng ra dòng JSON log chi tiết.
- Nếu đưa agent này lên production thật, nên thêm metric/alert:
  1. Alert cho **tỉ lệ retrieval miss / fallback** và **độ dài context** để phát hiện sớm tụt chất lượng RAG.
  2. Alert cho **Redis latency / connection errors** và **rate-limit 429 spike** để phân biệt lỗi upstream LLM với quá tải hoặc tấn công từ client.


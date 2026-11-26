# Deployment Information

## Public URL
https://agent-production-c1bb1baf.up.railway.app

## Platform
Railway (Project: `k5-day14-agent`, Services: `agent` + `Redis`)

## Test Commands

### Health Check & Readiness
```bash
BASE="https://agent-production-c1bb1baf.up.railway.app"
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/health"   # 200
curl -sS -o /dev/null -w '%{http_code}\n' "$BASE/ready"    # 200
```

Kết quả thực tế:
- `GET /health` → `HTTP 200` (`{"status":"ok","environment":"production"}`)
- `GET /ready` → `HTTP 200` (`{"ready":true}`)

### API Test (Authentication)
```bash
# Thiếu API key -> 401
curl -sS -o /dev/null -w '%{http_code}\n' -X POST "$BASE/ask" \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'

# Có API key -> 200
curl -sS -X POST "$BASE/ask" \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question": "Hello"}'
```

Kết quả thực tế:
- `POST /ask` không có `X-API-Key` → `HTTP 401`
- `POST /ask` có `X-API-Key` hợp lệ → `HTTP 200` (`{"question":"Hello","answer":"Agent đang hoạt động tốt! (mock response) Hỏi thêm câu hỏi đi nhé."}`)

## Environment Variables Set
- `PORT` (do Railway inject tự động)
- `REDIS_URL` (`${{Redis.REDIS_URL}}`)
- `AGENT_API_KEY` (secret đặt trên Railway)
- `ENVIRONMENT=production`
- `RATE_LIMIT_PER_MINUTE=10`
- `DAILY_BUDGET_USD=1.0`
- `LOG_LEVEL=INFO`

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)


# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-34f64768-adc4-4533-b0ee-7185cc78a8ad` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-1c64d06c-d720-43a3-980e-2d5b7c4253a7` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-686ee28a-e8c7-40f2-a638-cede953eb458` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-65700b66-49a9-49b5-877f-89b65fe962ae` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 30 | `qa-5176b9fd-b929-4f75-9f0c-9c10d1b12978` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-6addc039-bce9-4f6d-ba71-dfbfbdfbc6c3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-0fb1fc04-8f87-4af1-aa31-101445a00296` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-533d4a8a-4c14-4f61-bfdd-5d364709b4cd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-efc9c930-1fa0-4770-8ddd-7eeb3187f7d0` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-124d9c61-df13-4170-b84c-d1b29420f1ad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34f64768-adc4-4533-b0ee-7185cc78a8ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34f64768-adc4-4533-b0ee-7185cc78a8ad
Content-Type: application/json

--- request body ---
{"handle":"qa-5b260ff83719","displayName":"QA 5b260ff83719","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-34f64768-adc4-4533-b0ee-7185cc78a8ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Location: /v1/accounts/qa-5b260ff83719
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d2e6255-e5aa-4486-802f-f6dd2818f6f9","handle":"qa-5b260ff83719","displayName":"QA 5b260ff83719","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.381895129Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1c64d06c-d720-43a3-980e-2d5b7c4253a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c64d06c-d720-43a3-980e-2d5b7c4253a7
Content-Type: application/json

--- request body ---
{"handle":"qa-81648fcdbdd6","displayName":"QA 81648fcdbdd6","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c64d06c-d720-43a3-980e-2d5b7c4253a7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Location: /v1/accounts/qa-81648fcdbdd6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_66431c6e-57ce-4c92-be7f-2ac31aebb94c","handle":"qa-81648fcdbdd6","displayName":"QA 81648fcdbdd6","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.458241152Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-686ee28a-e8c7-40f2-a638-cede953eb458

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-686ee28a-e8c7-40f2-a638-cede953eb458
Content-Type: application/json

--- request body ---
{"handle":"qa-5b260ff83719","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-686ee28a-e8c7-40f2-a638-cede953eb458
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d2e6255-e5aa-4486-802f-f6dd2818f6f9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-65700b66-49a9-49b5-877f-89b65fe962ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65700b66-49a9-49b5-877f-89b65fe962ae
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-81648fcdbdd6","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-65700b66-49a9-49b5-877f-89b65fe962ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/conversations/cnv_7760b4ac-e10c-4e84-a246-6cdf65a9eaa9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7760b4ac-e10c-4e84-a246-6cdf65a9eaa9","subject":"Error contract","status":"open","region":"eu","participants":["qa-5b260ff83719","qa-81648fcdbdd6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.563393445Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-5b260ff83719
correlation: qa-5176b9fd-b929-4f75-9f0c-9c10d1b12978

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: b90e2c03-8bb1-4290-8b00-f8e153f00ee7
X-Correlation-Id: qa-5176b9fd-b929-4f75-9f0c-9c10d1b12978
Content-Type: application/json

--- response: 503 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5176b9fd-b929-4f75-9f0c-9c10d1b12978
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-5b260ff83719","correlationId":"qa-5176b9fd-b929-4f75-9f0c-9c10d1b12978"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6addc039-bce9-4f6d-ba71-dfbfbdfbc6c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6addc039-bce9-4f6d-ba71-dfbfbdfbc6c3
Content-Type: application/json

--- request body ---
{"handle":"qa-81648fcdbdd6","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-6addc039-bce9-4f6d-ba71-dfbfbdfbc6c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_66431c6e-57ce-4c92-be7f-2ac31aebb94c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0fb1fc04-8f87-4af1-aa31-101445a00296

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fb1fc04-8f87-4af1-aa31-101445a00296
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0fb1fc04-8f87-4af1-aa31-101445a00296
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-533d4a8a-4c14-4f61-bfdd-5d364709b4cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-533d4a8a-4c14-4f61-bfdd-5d364709b4cd
Content-Type: application/json

--- request body ---
{"handle":"qa-81648fcdbdd6","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-533d4a8a-4c14-4f61-bfdd-5d364709b4cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-533d4a8a-4c14-4f61-bfdd-5d364709b4cd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-efc9c930-1fa0-4770-8ddd-7eeb3187f7d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efc9c930-1fa0-4770-8ddd-7eeb3187f7d0
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-efc9c930-1fa0-4770-8ddd-7eeb3187f7d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-124d9c61-df13-4170-b84c-d1b29420f1ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-124d9c61-df13-4170-b84c-d1b29420f1ad
Content-Type: application/json

--- request body ---
{"handle":"qa-5b260ff83719","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-124d9c61-df13-4170-b84c-d1b29420f1ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-124d9c61-df13-4170-b84c-d1b29420f1ad"}
```

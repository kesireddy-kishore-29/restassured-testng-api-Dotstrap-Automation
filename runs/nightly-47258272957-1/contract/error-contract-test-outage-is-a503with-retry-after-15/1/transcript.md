# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-dd1d57cb-41be-4566-abf5-d884beb29089` |
| 2 | `POST /v1/accounts` | 201 | 49 | `qa-b0f7d3c1-d07c-43cf-93b8-5b77869e9c5b` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-7cadd415-f2c8-4f1e-b8b3-c60d9502a52c` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-6e4b6c39-bdb1-4e24-b45b-5172a3b02e43` |
| 5 | `POST /v1/credits/purchases` | 503 | 41 | `qa-ac0d39ad-271d-46c8-8067-440020008506` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-9dc4a7b8-90cb-4d4e-8277-f7149b65a031` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-e4d80286-58ab-4489-a9c9-63ea753614e1` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-45edf11c-3d2a-4245-87fc-e43ebbbcedc3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-afdc1442-367f-49cd-a13e-4399194df930` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-7b97b157-63d6-445c-987b-7da98bfa204e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dd1d57cb-41be-4566-abf5-d884beb29089

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd1d57cb-41be-4566-abf5-d884beb29089
Content-Type: application/json

--- request body ---
{"handle":"qa-06fd593d1e62","displayName":"QA 06fd593d1e62","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd1d57cb-41be-4566-abf5-d884beb29089
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Location: /v1/accounts/qa-06fd593d1e62
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bdaa2b2b-f697-4057-8ef5-7dff48846fa6","handle":"qa-06fd593d1e62","displayName":"QA 06fd593d1e62","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.975363914Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b0f7d3c1-d07c-43cf-93b8-5b77869e9c5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0f7d3c1-d07c-43cf-93b8-5b77869e9c5b
Content-Type: application/json

--- request body ---
{"handle":"qa-622bf1157c69","displayName":"QA 622bf1157c69","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0f7d3c1-d07c-43cf-93b8-5b77869e9c5b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Location: /v1/accounts/qa-622bf1157c69
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b4672ed6-4e9b-4f55-bffe-9aeeb93069ea","handle":"qa-622bf1157c69","displayName":"QA 622bf1157c69","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.035976997Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7cadd415-f2c8-4f1e-b8b3-c60d9502a52c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cadd415-f2c8-4f1e-b8b3-c60d9502a52c
Content-Type: application/json

--- request body ---
{"handle":"qa-06fd593d1e62","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cadd415-f2c8-4f1e-b8b3-c60d9502a52c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bdaa2b2b-f697-4057-8ef5-7dff48846fa6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6e4b6c39-bdb1-4e24-b45b-5172a3b02e43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e4b6c39-bdb1-4e24-b45b-5172a3b02e43
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-622bf1157c69","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e4b6c39-bdb1-4e24-b45b-5172a3b02e43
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
Location: /v1/conversations/cnv_10ad5942-8447-405b-9133-9952b53d0cda
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_10ad5942-8447-405b-9133-9952b53d0cda","subject":"Error contract","status":"open","region":"eu","participants":["qa-06fd593d1e62","qa-622bf1157c69"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.129274937Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ac0d39ad-271d-46c8-8067-440020008506

--- request headers ---
Accept: application/json
X-Fault-Key: 11fea877-a8be-45fa-b5f1-2e73b1e0e3ed
X-Fault: unavailable-once
Idempotency-Key: qa-109e64f0f919474fb2da27c74662ee46
X-Correlation-Id: qa-ac0d39ad-271d-46c8-8067-440020008506
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 41 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac0d39ad-271d-46c8-8067-440020008506
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-ac0d39ad-271d-46c8-8067-440020008506"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9dc4a7b8-90cb-4d4e-8277-f7149b65a031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9dc4a7b8-90cb-4d4e-8277-f7149b65a031
Content-Type: application/json

--- request body ---
{"handle":"qa-622bf1157c69","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9dc4a7b8-90cb-4d4e-8277-f7149b65a031
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b4672ed6-4e9b-4f55-bffe-9aeeb93069ea"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4d80286-58ab-4489-a9c9-63ea753614e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4d80286-58ab-4489-a9c9-63ea753614e1
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4d80286-58ab-4489-a9c9-63ea753614e1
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
correlation: qa-45edf11c-3d2a-4245-87fc-e43ebbbcedc3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45edf11c-3d2a-4245-87fc-e43ebbbcedc3
Content-Type: application/json

--- request body ---
{"handle":"qa-622bf1157c69","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45edf11c-3d2a-4245-87fc-e43ebbbcedc3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45edf11c-3d2a-4245-87fc-e43ebbbcedc3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-afdc1442-367f-49cd-a13e-4399194df930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afdc1442-367f-49cd-a13e-4399194df930
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-afdc1442-367f-49cd-a13e-4399194df930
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
correlation: qa-7b97b157-63d6-445c-987b-7da98bfa204e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b97b157-63d6-445c-987b-7da98bfa204e
Content-Type: application/json

--- request body ---
{"handle":"qa-06fd593d1e62","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b97b157-63d6-445c-987b-7da98bfa204e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7b97b157-63d6-445c-987b-7da98bfa204e"}
```

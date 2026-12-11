# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-c6a56d07-1147-4185-8f95-878ba9e8365d` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-7b2d196a-3104-48ed-ba98-ba8950f0c0a6` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-f0c6203b-2e32-4cbf-b3ef-1519a0da7a97` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-71bfe62d-17e9-4175-9abf-82bd6dbd0806` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 15 | `qa-c7a25234-7962-4f86-a584-2853f694b0e6` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-362f5176-0509-495b-812f-ade992298127` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-073d7f9e-4ae6-4b67-9276-235c4a40d439` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-78da820f-d617-41b8-ac92-3d63e5a70266` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-8fecbc97-ebf5-4140-8675-817f925ae37d` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-78244a28-d5c5-4f9e-80e2-02b30a5ccd15` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c6a56d07-1147-4185-8f95-878ba9e8365d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6a56d07-1147-4185-8f95-878ba9e8365d
Content-Type: application/json

--- request body ---
{"handle":"qa-645c665d0623","displayName":"QA 645c665d0623","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6a56d07-1147-4185-8f95-878ba9e8365d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Location: /v1/accounts/qa-645c665d0623
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6a508cd4-2c89-4442-85bb-ecef60db52b4","handle":"qa-645c665d0623","displayName":"QA 645c665d0623","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.292614990Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7b2d196a-3104-48ed-ba98-ba8950f0c0a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b2d196a-3104-48ed-ba98-ba8950f0c0a6
Content-Type: application/json

--- request body ---
{"handle":"qa-08251be863f9","displayName":"QA 08251be863f9","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b2d196a-3104-48ed-ba98-ba8950f0c0a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 7
Location: /v1/accounts/qa-08251be863f9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a64b5e42-9589-40e5-8891-ac6cfb2310b0","handle":"qa-08251be863f9","displayName":"QA 08251be863f9","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.327377657Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f0c6203b-2e32-4cbf-b3ef-1519a0da7a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0c6203b-2e32-4cbf-b3ef-1519a0da7a97
Content-Type: application/json

--- request body ---
{"handle":"qa-645c665d0623","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-f0c6203b-2e32-4cbf-b3ef-1519a0da7a97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6a508cd4-2c89-4442-85bb-ecef60db52b4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-71bfe62d-17e9-4175-9abf-82bd6dbd0806

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71bfe62d-17e9-4175-9abf-82bd6dbd0806
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-08251be863f9","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-71bfe62d-17e9-4175-9abf-82bd6dbd0806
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
Location: /v1/conversations/cnv_8682b550-1d33-4e31-b105-66c0d3855ce3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8682b550-1d33-4e31-b105-66c0d3855ce3","subject":"Error contract","status":"open","region":"eu","participants":["qa-645c665d0623","qa-08251be863f9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.396192501Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8682b550-1d33-4e31-b105-66c0d3855ce3/close
correlation: qa-c7a25234-7962-4f86-a584-2853f694b0e6

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 02a29dbe-1562-499d-bd96-d9781cddf000
X-Correlation-Id: qa-c7a25234-7962-4f86-a584-2853f694b0e6
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7a25234-7962-4f86-a584-2853f694b0e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_8682b550-1d33-4e31-b105-66c0d3855ce3/close","correlationId":"qa-c7a25234-7962-4f86-a584-2853f694b0e6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-362f5176-0509-495b-812f-ade992298127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362f5176-0509-495b-812f-ade992298127
Content-Type: application/json

--- request body ---
{"handle":"qa-08251be863f9","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-362f5176-0509-495b-812f-ade992298127
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a64b5e42-9589-40e5-8891-ac6cfb2310b0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-073d7f9e-4ae6-4b67-9276-235c4a40d439

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-073d7f9e-4ae6-4b67-9276-235c4a40d439
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-073d7f9e-4ae6-4b67-9276-235c4a40d439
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
correlation: qa-78da820f-d617-41b8-ac92-3d63e5a70266

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78da820f-d617-41b8-ac92-3d63e5a70266
Content-Type: application/json

--- request body ---
{"handle":"qa-08251be863f9","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78da820f-d617-41b8-ac92-3d63e5a70266
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78da820f-d617-41b8-ac92-3d63e5a70266"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8fecbc97-ebf5-4140-8675-817f925ae37d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fecbc97-ebf5-4140-8675-817f925ae37d
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8fecbc97-ebf5-4140-8675-817f925ae37d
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
correlation: qa-78244a28-d5c5-4f9e-80e2-02b30a5ccd15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78244a28-d5c5-4f9e-80e2-02b30a5ccd15
Content-Type: application/json

--- request body ---
{"handle":"qa-645c665d0623","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78244a28-d5c5-4f9e-80e2-02b30a5ccd15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78244a28-d5c5-4f9e-80e2-02b30a5ccd15"}
```

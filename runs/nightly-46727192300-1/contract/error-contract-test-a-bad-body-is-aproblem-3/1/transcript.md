# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-26fd0441-2f0f-435a-ba32-0443421c7376` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-0ee43e30-48a5-4f9e-8e64-4ee7a9ff819f` |
| 3 | `POST /v1/auth/token` | 200 | 58 | `qa-c798e0ad-6beb-466e-9a34-8b1eefc57674` |
| 4 | `POST /v1/conversations` | 201 | 46 | `qa-cd883ae8-5319-45da-bd60-7a55d23d0dec` |
| 5 | `POST /v1/accounts` | 400 | 14 | `qa-e259d95e-fb19-4eff-8754-ef2e6d173ba0` |
| 6 | `POST /v1/auth/token` | 200 | 77 | `qa-be82ba79-4370-42cf-b68f-23026cb7f4de` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-dd76fd88-4f02-45b8-837d-610c2c7934fc` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-a94dc3bf-1ed6-4f52-a5d7-d4328a181bb8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 46 | `qa-6a56c31d-dafe-404c-b4f3-49aa4466628c` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-bc791e82-2e15-4041-aae9-fb1bdf5528cf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-26fd0441-2f0f-435a-ba32-0443421c7376

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26fd0441-2f0f-435a-ba32-0443421c7376
Content-Type: application/json

--- request body ---
{"handle":"qa-21fde4f50039","displayName":"QA 21fde4f50039","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-26fd0441-2f0f-435a-ba32-0443421c7376
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-21fde4f50039
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f2f47f0-caa9-4be8-ae12-3dde5445a034","handle":"qa-21fde4f50039","displayName":"QA 21fde4f50039","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.017228245Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0ee43e30-48a5-4f9e-8e64-4ee7a9ff819f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ee43e30-48a5-4f9e-8e64-4ee7a9ff819f
Content-Type: application/json

--- request body ---
{"handle":"qa-fc8e8762790d","displayName":"QA fc8e8762790d","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ee43e30-48a5-4f9e-8e64-4ee7a9ff819f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Location: /v1/accounts/qa-fc8e8762790d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14b6d56f-3c6e-48cf-be8e-030a0b5dfc38","handle":"qa-fc8e8762790d","displayName":"QA fc8e8762790d","region":"eu","role":"user","createdAt":"2026-12-01T19:31:40.097940971Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c798e0ad-6beb-466e-9a34-8b1eefc57674

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c798e0ad-6beb-466e-9a34-8b1eefc57674
Content-Type: application/json

--- request body ---
{"handle":"qa-21fde4f50039","password":"****"}

--- response: 200 in 58 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c798e0ad-6beb-466e-9a34-8b1eefc57674
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f2f47f0-caa9-4be8-ae12-3dde5445a034"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cd883ae8-5319-45da-bd60-7a55d23d0dec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd883ae8-5319-45da-bd60-7a55d23d0dec
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fc8e8762790d","subject":"Error contract","message":"Hi"}

--- response: 201 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd883ae8-5319-45da-bd60-7a55d23d0dec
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
Location: /v1/conversations/cnv_79f1105f-f671-4539-9d81-111c8e3bbe8e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_79f1105f-f671-4539-9d81-111c8e3bbe8e","subject":"Error contract","status":"open","region":"eu","participants":["qa-21fde4f50039","qa-fc8e8762790d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:40.269227286Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-e259d95e-fb19-4eff-8754-ef2e6d173ba0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e259d95e-fb19-4eff-8754-ef2e6d173ba0
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e259d95e-fb19-4eff-8754-ef2e6d173ba0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 533
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-e259d95e-fb19-4eff-8754-ef2e6d173ba0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-be82ba79-4370-42cf-b68f-23026cb7f4de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be82ba79-4370-42cf-b68f-23026cb7f4de
Content-Type: application/json

--- request body ---
{"handle":"qa-fc8e8762790d","password":"****"}

--- response: 200 in 77 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-be82ba79-4370-42cf-b68f-23026cb7f4de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14b6d56f-3c6e-48cf-be8e-030a0b5dfc38"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dd76fd88-4f02-45b8-837d-610c2c7934fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd76fd88-4f02-45b8-837d-610c2c7934fc
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dd76fd88-4f02-45b8-837d-610c2c7934fc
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
correlation: qa-a94dc3bf-1ed6-4f52-a5d7-d4328a181bb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a94dc3bf-1ed6-4f52-a5d7-d4328a181bb8
Content-Type: application/json

--- request body ---
{"handle":"qa-fc8e8762790d","password":"****"}

--- response: 401 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a94dc3bf-1ed6-4f52-a5d7-d4328a181bb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a94dc3bf-1ed6-4f52-a5d7-d4328a181bb8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6a56c31d-dafe-404c-b4f3-49aa4466628c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a56c31d-dafe-404c-b4f3-49aa4466628c
Content-Type: application/json

--- response: 204 in 46 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6a56c31d-dafe-404c-b4f3-49aa4466628c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-bc791e82-2e15-4041-aae9-fb1bdf5528cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc791e82-2e15-4041-aae9-fb1bdf5528cf
Content-Type: application/json

--- request body ---
{"handle":"qa-21fde4f50039","password":"****"}

--- response: 401 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc791e82-2e15-4041-aae9-fb1bdf5528cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc791e82-2e15-4041-aae9-fb1bdf5528cf"}
```

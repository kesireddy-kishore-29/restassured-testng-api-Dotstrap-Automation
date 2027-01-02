# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-b5027dab-f67c-47ee-91e6-838566a5c104` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-e0fe55ff-dd38-4ae4-bb76-76f8f54cf549` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-c7ae6eb6-f1db-42de-85a5-741aa7ee95e8` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-2212289e-5734-4196-8f6c-5d0f311ad6f4` |
| 5 | `GET /v1/conversations` | 503 | 25 | `qa-76295b52-5eba-4a09-a655-0a17db9e2874` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-09a56c40-0271-413a-870f-969cc0f20264` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7eeef703-2fcb-4610-98fb-c0019ba1ae2f` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-ec91463b-2842-42c4-95c8-afeaa9edd9f3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-fc0d1e2e-9a07-4029-a94e-cf34ee4bb244` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-8b284578-e2fa-4f6a-a391-7120bd927b95` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5027dab-f67c-47ee-91e6-838566a5c104

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5027dab-f67c-47ee-91e6-838566a5c104
Content-Type: application/json

--- request body ---
{"handle":"qa-dc99532be440","displayName":"QA dc99532be440","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5027dab-f67c-47ee-91e6-838566a5c104
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Location: /v1/accounts/qa-dc99532be440
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8949495c-de4b-45a4-a29e-291b23c75b66","handle":"qa-dc99532be440","displayName":"QA dc99532be440","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.201367830Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e0fe55ff-dd38-4ae4-bb76-76f8f54cf549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0fe55ff-dd38-4ae4-bb76-76f8f54cf549
Content-Type: application/json

--- request body ---
{"handle":"qa-c1615ecae6cf","displayName":"QA c1615ecae6cf","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0fe55ff-dd38-4ae4-bb76-76f8f54cf549
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Location: /v1/accounts/qa-c1615ecae6cf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_51af7348-5660-47d2-ba30-6af36f5d4411","handle":"qa-c1615ecae6cf","displayName":"QA c1615ecae6cf","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.247933327Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c7ae6eb6-f1db-42de-85a5-741aa7ee95e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ae6eb6-f1db-42de-85a5-741aa7ee95e8
Content-Type: application/json

--- request body ---
{"handle":"qa-dc99532be440","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7ae6eb6-f1db-42de-85a5-741aa7ee95e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8949495c-de4b-45a4-a29e-291b23c75b66"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2212289e-5734-4196-8f6c-5d0f311ad6f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2212289e-5734-4196-8f6c-5d0f311ad6f4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c1615ecae6cf","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2212289e-5734-4196-8f6c-5d0f311ad6f4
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
Location: /v1/conversations/cnv_dceb041b-c036-4e65-83fb-4c712a29dd9f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dceb041b-c036-4e65-83fb-4c712a29dd9f","subject":"Error contract","status":"open","region":"eu","participants":["qa-dc99532be440","qa-c1615ecae6cf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:22.356215528Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-76295b52-5eba-4a09-a655-0a17db9e2874

--- request headers ---
Accept: application/json
X-Fault-Key: 935bd8b6-9a4f-4bf4-9f41-ef84536fa169
X-Fault: unavailable-once
X-Correlation-Id: qa-76295b52-5eba-4a09-a655-0a17db9e2874
Content-Type: application/json

--- response: 503 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76295b52-5eba-4a09-a655-0a17db9e2874
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-76295b52-5eba-4a09-a655-0a17db9e2874"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-09a56c40-0271-413a-870f-969cc0f20264

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09a56c40-0271-413a-870f-969cc0f20264
Content-Type: application/json

--- request body ---
{"handle":"qa-c1615ecae6cf","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-09a56c40-0271-413a-870f-969cc0f20264
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_51af7348-5660-47d2-ba30-6af36f5d4411"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7eeef703-2fcb-4610-98fb-c0019ba1ae2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eeef703-2fcb-4610-98fb-c0019ba1ae2f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7eeef703-2fcb-4610-98fb-c0019ba1ae2f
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
correlation: qa-ec91463b-2842-42c4-95c8-afeaa9edd9f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec91463b-2842-42c4-95c8-afeaa9edd9f3
Content-Type: application/json

--- request body ---
{"handle":"qa-c1615ecae6cf","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ec91463b-2842-42c4-95c8-afeaa9edd9f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ec91463b-2842-42c4-95c8-afeaa9edd9f3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fc0d1e2e-9a07-4029-a94e-cf34ee4bb244

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc0d1e2e-9a07-4029-a94e-cf34ee4bb244
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fc0d1e2e-9a07-4029-a94e-cf34ee4bb244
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
correlation: qa-8b284578-e2fa-4f6a-a391-7120bd927b95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b284578-e2fa-4f6a-a391-7120bd927b95
Content-Type: application/json

--- request body ---
{"handle":"qa-dc99532be440","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b284578-e2fa-4f6a-a391-7120bd927b95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b284578-e2fa-4f6a-a391-7120bd927b95"}
```

# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-9f0b38f6-69b6-44f9-a779-0ece8df2c9ed` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-b20554ea-8911-4796-a97d-56a0d4af8aab` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-0cb9f914-da2f-4d9e-8222-5cb69cea6cd3` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-44cd5d62-9988-4a40-997d-3032244b195c` |
| 5 | `PATCH /v1/accounts/me` | 422 | 13 | `qa-b255321e-a058-4c49-b066-d1fe19b00a9f` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-ffc6b7d0-af38-4161-a964-92f4ea0ad9a6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-2591f6e2-ca34-4168-be62-d9006f89f4b3` |
| 8 | `POST /v1/auth/token` | 401 | 46 | `qa-d8d5642f-76c7-41fb-9f31-66b9d3033880` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-cfb78e1c-a17e-4ed6-95be-16c0174edb86` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-dbd3b8b2-115f-4cb5-975a-8ba02fc313f6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9f0b38f6-69b6-44f9-a779-0ece8df2c9ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f0b38f6-69b6-44f9-a779-0ece8df2c9ed
Content-Type: application/json

--- request body ---
{"handle":"qa-85690aa57c76","displayName":"QA 85690aa57c76","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f0b38f6-69b6-44f9-a779-0ece8df2c9ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Location: /v1/accounts/qa-85690aa57c76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a70f0b4-5895-42f9-a835-2cbed182178b","handle":"qa-85690aa57c76","displayName":"QA 85690aa57c76","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.644504531Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b20554ea-8911-4796-a97d-56a0d4af8aab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b20554ea-8911-4796-a97d-56a0d4af8aab
Content-Type: application/json

--- request body ---
{"handle":"qa-bcbcca030065","displayName":"QA bcbcca030065","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b20554ea-8911-4796-a97d-56a0d4af8aab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 424
RateLimit-Reset: 8
Location: /v1/accounts/qa-bcbcca030065
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b4e71a1-cca1-424d-9c4f-5f34abcd6fad","handle":"qa-bcbcca030065","displayName":"QA bcbcca030065","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.678989951Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0cb9f914-da2f-4d9e-8222-5cb69cea6cd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cb9f914-da2f-4d9e-8222-5cb69cea6cd3
Content-Type: application/json

--- request body ---
{"handle":"qa-85690aa57c76","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-0cb9f914-da2f-4d9e-8222-5cb69cea6cd3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a70f0b4-5895-42f9-a835-2cbed182178b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-44cd5d62-9988-4a40-997d-3032244b195c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44cd5d62-9988-4a40-997d-3032244b195c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bcbcca030065","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-44cd5d62-9988-4a40-997d-3032244b195c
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
Location: /v1/conversations/cnv_cdef27f3-6ac4-4120-850c-45c436a1e0c2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_cdef27f3-6ac4-4120-850c-45c436a1e0c2","subject":"Error contract","status":"open","region":"eu","participants":["qa-85690aa57c76","qa-bcbcca030065"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.743324640Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-b255321e-a058-4c49-b066-d1fe19b00a9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b255321e-a058-4c49-b066-d1fe19b00a9f
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 13 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b255321e-a058-4c49-b066-d1fe19b00a9f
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-b255321e-a058-4c49-b066-d1fe19b00a9f","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ffc6b7d0-af38-4161-a964-92f4ea0ad9a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffc6b7d0-af38-4161-a964-92f4ea0ad9a6
Content-Type: application/json

--- request body ---
{"handle":"qa-bcbcca030065","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffc6b7d0-af38-4161-a964-92f4ea0ad9a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b4e71a1-cca1-424d-9c4f-5f34abcd6fad"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2591f6e2-ca34-4168-be62-d9006f89f4b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2591f6e2-ca34-4168-be62-d9006f89f4b3
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2591f6e2-ca34-4168-be62-d9006f89f4b3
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
correlation: qa-d8d5642f-76c7-41fb-9f31-66b9d3033880

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8d5642f-76c7-41fb-9f31-66b9d3033880
Content-Type: application/json

--- request body ---
{"handle":"qa-bcbcca030065","password":"****"}

--- response: 401 in 46 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8d5642f-76c7-41fb-9f31-66b9d3033880
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d8d5642f-76c7-41fb-9f31-66b9d3033880"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfb78e1c-a17e-4ed6-95be-16c0174edb86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfb78e1c-a17e-4ed6-95be-16c0174edb86
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cfb78e1c-a17e-4ed6-95be-16c0174edb86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-dbd3b8b2-115f-4cb5-975a-8ba02fc313f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbd3b8b2-115f-4cb5-975a-8ba02fc313f6
Content-Type: application/json

--- request body ---
{"handle":"qa-85690aa57c76","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbd3b8b2-115f-4cb5-975a-8ba02fc313f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dbd3b8b2-115f-4cb5-975a-8ba02fc313f6"}
```

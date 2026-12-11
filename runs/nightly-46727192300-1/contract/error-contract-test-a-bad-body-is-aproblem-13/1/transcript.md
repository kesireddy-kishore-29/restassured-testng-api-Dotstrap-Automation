# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 62 | `qa-8ae066c4-8bb6-4045-9520-6c9b7cc02640` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-1261d6f0-121f-4b2c-9161-03204334d288` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-c34b4111-bd67-4e62-96ca-d2bb380183fc` |
| 4 | `POST /v1/conversations` | 201 | 39 | `qa-75774389-5e83-4f45-b0b5-541cbee60b3d` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 20 | `qa-bbc3ec9b-59a4-4526-8d09-54fa64f168bc` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-d257dd59-2e2a-4a23-95f2-3cc7159209f6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-d21db3fe-0e10-4d42-ac53-72f543135f21` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-36d47588-21cd-4a53-914d-a0d3d525beb4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-37913469-9248-43eb-b667-16c5358d4d0c` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-2a5f0cf3-3eae-40d9-a02f-f42332596b0c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8ae066c4-8bb6-4045-9520-6c9b7cc02640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ae066c4-8bb6-4045-9520-6c9b7cc02640
Content-Type: application/json

--- request body ---
{"handle":"qa-15921c0d1822","displayName":"QA 15921c0d1822","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ae066c4-8bb6-4045-9520-6c9b7cc02640
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 6
Location: /v1/accounts/qa-15921c0d1822
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6a52dca9-6b33-4d9a-8a7d-73066e232695","handle":"qa-15921c0d1822","displayName":"QA 15921c0d1822","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.171084470Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1261d6f0-121f-4b2c-9161-03204334d288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1261d6f0-121f-4b2c-9161-03204334d288
Content-Type: application/json

--- request body ---
{"handle":"qa-4e54d0973c56","displayName":"QA 4e54d0973c56","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1261d6f0-121f-4b2c-9161-03204334d288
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
Location: /v1/accounts/qa-4e54d0973c56
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c0bdebc5-df6c-4d31-815d-b15a78b965ca","handle":"qa-4e54d0973c56","displayName":"QA 4e54d0973c56","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.241607436Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c34b4111-bd67-4e62-96ca-d2bb380183fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c34b4111-bd67-4e62-96ca-d2bb380183fc
Content-Type: application/json

--- request body ---
{"handle":"qa-15921c0d1822","password":"****"}

--- response: 200 in 47 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c34b4111-bd67-4e62-96ca-d2bb380183fc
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6a52dca9-6b33-4d9a-8a7d-73066e232695"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-75774389-5e83-4f45-b0b5-541cbee60b3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75774389-5e83-4f45-b0b5-541cbee60b3d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4e54d0973c56","subject":"Error contract","message":"Hi"}

--- response: 201 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-75774389-5e83-4f45-b0b5-541cbee60b3d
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
Location: /v1/conversations/cnv_95d38846-a146-43b3-8669-58d65b9a6a2c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_95d38846-a146-43b3-8669-58d65b9a6a2c","subject":"Error contract","status":"open","region":"eu","participants":["qa-15921c0d1822","qa-4e54d0973c56"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.345152968Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_95d38846-a146-43b3-8669-58d65b9a6a2c/messages
correlation: qa-bbc3ec9b-59a4-4526-8d09-54fa64f168bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbc3ec9b-59a4-4526-8d09-54fa64f168bc
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bbc3ec9b-59a4-4526-8d09-54fa64f168bc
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_95d38846-a146-43b3-8669-58d65b9a6a2c/messages","correlationId":"qa-bbc3ec9b-59a4-4526-8d09-54fa64f168bc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d257dd59-2e2a-4a23-95f2-3cc7159209f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d257dd59-2e2a-4a23-95f2-3cc7159209f6
Content-Type: application/json

--- request body ---
{"handle":"qa-4e54d0973c56","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d257dd59-2e2a-4a23-95f2-3cc7159209f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c0bdebc5-df6c-4d31-815d-b15a78b965ca"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d21db3fe-0e10-4d42-ac53-72f543135f21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d21db3fe-0e10-4d42-ac53-72f543135f21
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d21db3fe-0e10-4d42-ac53-72f543135f21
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
correlation: qa-36d47588-21cd-4a53-914d-a0d3d525beb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36d47588-21cd-4a53-914d-a0d3d525beb4
Content-Type: application/json

--- request body ---
{"handle":"qa-4e54d0973c56","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36d47588-21cd-4a53-914d-a0d3d525beb4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36d47588-21cd-4a53-914d-a0d3d525beb4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-37913469-9248-43eb-b667-16c5358d4d0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37913469-9248-43eb-b667-16c5358d4d0c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-37913469-9248-43eb-b667-16c5358d4d0c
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
correlation: qa-2a5f0cf3-3eae-40d9-a02f-f42332596b0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a5f0cf3-3eae-40d9-a02f-f42332596b0c
Content-Type: application/json

--- request body ---
{"handle":"qa-15921c0d1822","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a5f0cf3-3eae-40d9-a02f-f42332596b0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a5f0cf3-3eae-40d9-a02f-f42332596b0c"}
```

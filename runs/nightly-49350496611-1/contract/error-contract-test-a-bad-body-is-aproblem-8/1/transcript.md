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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-cd5a4227-c708-4826-992f-00ccbb893313` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-ae776bcb-c365-42cf-b62c-ac6fc3e0fb6c` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-27f48ee1-da58-42f9-b484-bed88787a071` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-9d10cb6f-f2e4-4f10-8734-9c82648d9f86` |
| 5 | `PATCH /v1/accounts/me` | 422 | 8 | `qa-3162aa83-85be-4b37-9df6-736c4275724f` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-fb78c11c-6689-4272-8a48-3db2856ea6b4` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-b9038171-44ea-4744-a3c3-5fd31d5cf7eb` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-c4cc56cc-4bce-4a24-854b-e612a7ff2826` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-f8060b83-64b5-4ece-b8a8-9fce31847493` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-9c319995-2399-41a2-b322-ea748ab69f47` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd5a4227-c708-4826-992f-00ccbb893313

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd5a4227-c708-4826-992f-00ccbb893313
Content-Type: application/json

--- request body ---
{"handle":"qa-323295a1f739","displayName":"QA 323295a1f739","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd5a4227-c708-4826-992f-00ccbb893313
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
Location: /v1/accounts/qa-323295a1f739
X-Served-Region: eu
Content-Length: 181

{"id":"acc_503d8cff-4a18-41fe-97dd-454651871b29","handle":"qa-323295a1f739","displayName":"QA 323295a1f739","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.317566496Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ae776bcb-c365-42cf-b62c-ac6fc3e0fb6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae776bcb-c365-42cf-b62c-ac6fc3e0fb6c
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc423585705","displayName":"QA 6bc423585705","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae776bcb-c365-42cf-b62c-ac6fc3e0fb6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-6bc423585705
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0eb19dd2-1b05-41f2-9c7e-528f702f1868","handle":"qa-6bc423585705","displayName":"QA 6bc423585705","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.342639147Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-27f48ee1-da58-42f9-b484-bed88787a071

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27f48ee1-da58-42f9-b484-bed88787a071
Content-Type: application/json

--- request body ---
{"handle":"qa-323295a1f739","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-27f48ee1-da58-42f9-b484-bed88787a071
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_503d8cff-4a18-41fe-97dd-454651871b29"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9d10cb6f-f2e4-4f10-8734-9c82648d9f86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d10cb6f-f2e4-4f10-8734-9c82648d9f86
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6bc423585705","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d10cb6f-f2e4-4f10-8734-9c82648d9f86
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
Location: /v1/conversations/cnv_0d46525b-f776-462a-8dd8-e167aa85b10e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0d46525b-f776-462a-8dd8-e167aa85b10e","subject":"Error contract","status":"open","region":"eu","participants":["qa-323295a1f739","qa-6bc423585705"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.373279897Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3162aa83-85be-4b37-9df6-736c4275724f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3162aa83-85be-4b37-9df6-736c4275724f
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3162aa83-85be-4b37-9df6-736c4275724f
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-3162aa83-85be-4b37-9df6-736c4275724f","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb78c11c-6689-4272-8a48-3db2856ea6b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb78c11c-6689-4272-8a48-3db2856ea6b4
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc423585705","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb78c11c-6689-4272-8a48-3db2856ea6b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0eb19dd2-1b05-41f2-9c7e-528f702f1868"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b9038171-44ea-4744-a3c3-5fd31d5cf7eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9038171-44ea-4744-a3c3-5fd31d5cf7eb
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b9038171-44ea-4744-a3c3-5fd31d5cf7eb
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
correlation: qa-c4cc56cc-4bce-4a24-854b-e612a7ff2826

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4cc56cc-4bce-4a24-854b-e612a7ff2826
Content-Type: application/json

--- request body ---
{"handle":"qa-6bc423585705","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4cc56cc-4bce-4a24-854b-e612a7ff2826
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c4cc56cc-4bce-4a24-854b-e612a7ff2826"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8060b83-64b5-4ece-b8a8-9fce31847493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8060b83-64b5-4ece-b8a8-9fce31847493
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8060b83-64b5-4ece-b8a8-9fce31847493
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
correlation: qa-9c319995-2399-41a2-b322-ea748ab69f47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c319995-2399-41a2-b322-ea748ab69f47
Content-Type: application/json

--- request body ---
{"handle":"qa-323295a1f739","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c319995-2399-41a2-b322-ea748ab69f47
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c319995-2399-41a2-b322-ea748ab69f47"}
```

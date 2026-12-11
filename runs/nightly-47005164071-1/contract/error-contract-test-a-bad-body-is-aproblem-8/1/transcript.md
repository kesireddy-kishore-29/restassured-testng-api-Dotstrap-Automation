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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-3db8f908-ee4c-478c-bb99-587acae5b776` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-9ad461fc-004a-4661-a2d1-c0cdc6cb5a5a` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-7115e6f9-e055-4fbb-8614-9efa1f80fb2e` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-d7328fcc-c728-4213-8945-d57b8d05d725` |
| 5 | `PATCH /v1/accounts/me` | 422 | 10 | `qa-25d80072-7756-4f93-9916-98649319ab26` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-e36598b8-918e-4dd9-b9ba-c9083067f8a0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6bd910a1-3b17-44b6-bd60-8a5f32ab28b5` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-5d027301-b0c0-4af5-a464-39d4828968bb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-b3772976-b865-48f2-8351-68d63929b9d7` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-2480165d-6eac-4a0d-8d86-3371cbbfe973` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3db8f908-ee4c-478c-bb99-587acae5b776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3db8f908-ee4c-478c-bb99-587acae5b776
Content-Type: application/json

--- request body ---
{"handle":"qa-49964ef994cf","displayName":"QA 49964ef994cf","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-3db8f908-ee4c-478c-bb99-587acae5b776
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Location: /v1/accounts/qa-49964ef994cf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2376da40-4588-4399-bd6a-cae7a650bdc5","handle":"qa-49964ef994cf","displayName":"QA 49964ef994cf","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.393842706Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9ad461fc-004a-4661-a2d1-c0cdc6cb5a5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ad461fc-004a-4661-a2d1-c0cdc6cb5a5a
Content-Type: application/json

--- request body ---
{"handle":"qa-8b8bce44556e","displayName":"QA 8b8bce44556e","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ad461fc-004a-4661-a2d1-c0cdc6cb5a5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Location: /v1/accounts/qa-8b8bce44556e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8036c040-e3d8-4276-be6a-0f40597243a7","handle":"qa-8b8bce44556e","displayName":"QA 8b8bce44556e","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.415341425Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7115e6f9-e055-4fbb-8614-9efa1f80fb2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7115e6f9-e055-4fbb-8614-9efa1f80fb2e
Content-Type: application/json

--- request body ---
{"handle":"qa-49964ef994cf","password":"****"}

--- response: 200 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-7115e6f9-e055-4fbb-8614-9efa1f80fb2e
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2376da40-4588-4399-bd6a-cae7a650bdc5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d7328fcc-c728-4213-8945-d57b8d05d725

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7328fcc-c728-4213-8945-d57b8d05d725
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8b8bce44556e","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7328fcc-c728-4213-8945-d57b8d05d725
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
Location: /v1/conversations/cnv_f8bfdf4d-7288-4431-8a01-169ab222b858
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f8bfdf4d-7288-4431-8a01-169ab222b858","subject":"Error contract","status":"open","region":"eu","participants":["qa-49964ef994cf","qa-8b8bce44556e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.487227974Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-25d80072-7756-4f93-9916-98649319ab26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25d80072-7756-4f93-9916-98649319ab26
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25d80072-7756-4f93-9916-98649319ab26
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-25d80072-7756-4f93-9916-98649319ab26","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e36598b8-918e-4dd9-b9ba-c9083067f8a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e36598b8-918e-4dd9-b9ba-c9083067f8a0
Content-Type: application/json

--- request body ---
{"handle":"qa-8b8bce44556e","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e36598b8-918e-4dd9-b9ba-c9083067f8a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8036c040-e3d8-4276-be6a-0f40597243a7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6bd910a1-3b17-44b6-bd60-8a5f32ab28b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bd910a1-3b17-44b6-bd60-8a5f32ab28b5
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6bd910a1-3b17-44b6-bd60-8a5f32ab28b5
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
correlation: qa-5d027301-b0c0-4af5-a464-39d4828968bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d027301-b0c0-4af5-a464-39d4828968bb
Content-Type: application/json

--- request body ---
{"handle":"qa-8b8bce44556e","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d027301-b0c0-4af5-a464-39d4828968bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d027301-b0c0-4af5-a464-39d4828968bb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3772976-b865-48f2-8351-68d63929b9d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3772976-b865-48f2-8351-68d63929b9d7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3772976-b865-48f2-8351-68d63929b9d7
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
correlation: qa-2480165d-6eac-4a0d-8d86-3371cbbfe973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2480165d-6eac-4a0d-8d86-3371cbbfe973
Content-Type: application/json

--- request body ---
{"handle":"qa-49964ef994cf","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2480165d-6eac-4a0d-8d86-3371cbbfe973
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2480165d-6eac-4a0d-8d86-3371cbbfe973"}
```

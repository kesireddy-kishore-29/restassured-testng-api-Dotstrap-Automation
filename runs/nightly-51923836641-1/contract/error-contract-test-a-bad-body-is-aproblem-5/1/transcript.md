# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 87 | `qa-5347c1a5-aa9a-4538-af9e-abca07f5a4ca` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-f6e11bd3-8f1b-49b1-b5a1-67941ce8bcb9` |
| 3 | `POST /v1/auth/token` | 200 | 55 | `qa-426de01c-fbc7-46a7-98cc-708a9198d329` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-c4e12a4f-d9c2-4746-8cb4-d0dd64cbfd9f` |
| 5 | `POST /v1/accounts` | 422 | 31 | `qa-03b24c8b-ffc9-425c-b555-0787ed2b35a3` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-336a2d7d-b250-4f0a-8dbf-8eb9c065e30d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-38fe67a1-92a1-4399-aac4-ca6da827ecdc` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-487871ba-6640-4458-b332-8419a3b51f57` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-75511b26-8db4-4cb4-87be-53bfa8464e72` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-0d5c27c3-fd31-4b16-bed4-0be955c07c01` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5347c1a5-aa9a-4538-af9e-abca07f5a4ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5347c1a5-aa9a-4538-af9e-abca07f5a4ca
Content-Type: application/json

--- request body ---
{"handle":"qa-721792aabf09","displayName":"QA 721792aabf09","password":"****","region":"eu"}

--- response: 201 in 87 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-5347c1a5-aa9a-4538-af9e-abca07f5a4ca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 502
RateLimit-Reset: 8
Location: /v1/accounts/qa-721792aabf09
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9510abc3-9a19-4e56-a2bf-187a402046b1","handle":"qa-721792aabf09","displayName":"QA 721792aabf09","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.782905211Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f6e11bd3-8f1b-49b1-b5a1-67941ce8bcb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6e11bd3-8f1b-49b1-b5a1-67941ce8bcb9
Content-Type: application/json

--- request body ---
{"handle":"qa-4f1789fed12c","displayName":"QA 4f1789fed12c","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6e11bd3-8f1b-49b1-b5a1-67941ce8bcb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Location: /v1/accounts/qa-4f1789fed12c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b9842b6a-7aa0-4ccd-b62e-a7eb8bb71ee8","handle":"qa-4f1789fed12c","displayName":"QA 4f1789fed12c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.915423633Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-426de01c-fbc7-46a7-98cc-708a9198d329

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426de01c-fbc7-46a7-98cc-708a9198d329
Content-Type: application/json

--- request body ---
{"handle":"qa-721792aabf09","password":"****"}

--- response: 200 in 55 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-426de01c-fbc7-46a7-98cc-708a9198d329
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9510abc3-9a19-4e56-a2bf-187a402046b1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c4e12a4f-d9c2-4746-8cb4-d0dd64cbfd9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4e12a4f-d9c2-4746-8cb4-d0dd64cbfd9f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4f1789fed12c","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4e12a4f-d9c2-4746-8cb4-d0dd64cbfd9f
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
Location: /v1/conversations/cnv_3e0905df-aa6d-4a99-90bf-3dcfbdfe15dd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3e0905df-aa6d-4a99-90bf-3dcfbdfe15dd","subject":"Error contract","status":"open","region":"eu","participants":["qa-721792aabf09","qa-4f1789fed12c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.041230574Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-03b24c8b-ffc9-425c-b555-0787ed2b35a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03b24c8b-ffc9-425c-b555-0787ed2b35a3
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 31 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03b24c8b-ffc9-425c-b555-0787ed2b35a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-03b24c8b-ffc9-425c-b555-0787ed2b35a3","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-336a2d7d-b250-4f0a-8dbf-8eb9c065e30d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336a2d7d-b250-4f0a-8dbf-8eb9c065e30d
Content-Type: application/json

--- request body ---
{"handle":"qa-4f1789fed12c","password":"****"}

--- response: 200 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-336a2d7d-b250-4f0a-8dbf-8eb9c065e30d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b9842b6a-7aa0-4ccd-b62e-a7eb8bb71ee8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-38fe67a1-92a1-4399-aac4-ca6da827ecdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38fe67a1-92a1-4399-aac4-ca6da827ecdc
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-38fe67a1-92a1-4399-aac4-ca6da827ecdc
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
correlation: qa-487871ba-6640-4458-b332-8419a3b51f57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-487871ba-6640-4458-b332-8419a3b51f57
Content-Type: application/json

--- request body ---
{"handle":"qa-4f1789fed12c","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-487871ba-6640-4458-b332-8419a3b51f57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-487871ba-6640-4458-b332-8419a3b51f57"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75511b26-8db4-4cb4-87be-53bfa8464e72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75511b26-8db4-4cb4-87be-53bfa8464e72
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75511b26-8db4-4cb4-87be-53bfa8464e72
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
correlation: qa-0d5c27c3-fd31-4b16-bed4-0be955c07c01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d5c27c3-fd31-4b16-bed4-0be955c07c01
Content-Type: application/json

--- request body ---
{"handle":"qa-721792aabf09","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0d5c27c3-fd31-4b16-bed4-0be955c07c01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0d5c27c3-fd31-4b16-bed4-0be955c07c01"}
```

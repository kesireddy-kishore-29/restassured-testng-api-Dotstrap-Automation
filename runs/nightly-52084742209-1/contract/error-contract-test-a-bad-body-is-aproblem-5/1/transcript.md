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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-720a23b0-c5e0-4b42-acaf-9cb4e282543e` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-3b5a74bc-a010-4d28-ad79-026eed559566` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-12b834ab-a4a5-4d7d-86c2-ba2dbc38e944` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-9cf517bd-3bcf-46cb-9bab-f5a717db177e` |
| 5 | `POST /v1/accounts` | 422 | 9 | `qa-bde74d50-1c96-4217-9eb2-2bf8bd498fa0` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-b865758c-92f8-499d-b9e9-04071d025bc9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-ab47a8b8-6a08-44df-9b6e-e431bd062d4c` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-d475dbd9-d10e-49d2-8fed-697887ad4384` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-639e2f16-025f-47d0-aa6e-5add8b25632a` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-2a23a8fd-8b5d-4b5e-a4f7-1ad0aab07735` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-720a23b0-c5e0-4b42-acaf-9cb4e282543e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-720a23b0-c5e0-4b42-acaf-9cb4e282543e
Content-Type: application/json

--- request body ---
{"handle":"qa-8b05fa47717c","displayName":"QA 8b05fa47717c","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-720a23b0-c5e0-4b42-acaf-9cb4e282543e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 9
Location: /v1/accounts/qa-8b05fa47717c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cbbaf323-5367-4bbb-862e-239583a89d35","handle":"qa-8b05fa47717c","displayName":"QA 8b05fa47717c","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.476511833Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3b5a74bc-a010-4d28-ad79-026eed559566

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b5a74bc-a010-4d28-ad79-026eed559566
Content-Type: application/json

--- request body ---
{"handle":"qa-32134bc1a92f","displayName":"QA 32134bc1a92f","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b5a74bc-a010-4d28-ad79-026eed559566
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 9
Location: /v1/accounts/qa-32134bc1a92f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30250c51-a914-40dc-97bc-2fb68eb2867f","handle":"qa-32134bc1a92f","displayName":"QA 32134bc1a92f","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.496634097Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-12b834ab-a4a5-4d7d-86c2-ba2dbc38e944

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12b834ab-a4a5-4d7d-86c2-ba2dbc38e944
Content-Type: application/json

--- request body ---
{"handle":"qa-8b05fa47717c","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-12b834ab-a4a5-4d7d-86c2-ba2dbc38e944
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cbbaf323-5367-4bbb-862e-239583a89d35"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9cf517bd-3bcf-46cb-9bab-f5a717db177e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cf517bd-3bcf-46cb-9bab-f5a717db177e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-32134bc1a92f","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cf517bd-3bcf-46cb-9bab-f5a717db177e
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
Location: /v1/conversations/cnv_4ac69d0d-d0bd-4045-b9cb-7f1dd8d150e1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4ac69d0d-d0bd-4045-b9cb-7f1dd8d150e1","subject":"Error contract","status":"open","region":"eu","participants":["qa-8b05fa47717c","qa-32134bc1a92f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:58:59.570550058Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-bde74d50-1c96-4217-9eb2-2bf8bd498fa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bde74d50-1c96-4217-9eb2-2bf8bd498fa0
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 9 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bde74d50-1c96-4217-9eb2-2bf8bd498fa0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 9
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-bde74d50-1c96-4217-9eb2-2bf8bd498fa0","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b865758c-92f8-499d-b9e9-04071d025bc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b865758c-92f8-499d-b9e9-04071d025bc9
Content-Type: application/json

--- request body ---
{"handle":"qa-32134bc1a92f","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b865758c-92f8-499d-b9e9-04071d025bc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30250c51-a914-40dc-97bc-2fb68eb2867f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ab47a8b8-6a08-44df-9b6e-e431bd062d4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab47a8b8-6a08-44df-9b6e-e431bd062d4c
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ab47a8b8-6a08-44df-9b6e-e431bd062d4c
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
correlation: qa-d475dbd9-d10e-49d2-8fed-697887ad4384

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d475dbd9-d10e-49d2-8fed-697887ad4384
Content-Type: application/json

--- request body ---
{"handle":"qa-32134bc1a92f","password":"****"}

--- response: 401 in 19 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d475dbd9-d10e-49d2-8fed-697887ad4384
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d475dbd9-d10e-49d2-8fed-697887ad4384"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-639e2f16-025f-47d0-aa6e-5add8b25632a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-639e2f16-025f-47d0-aa6e-5add8b25632a
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-639e2f16-025f-47d0-aa6e-5add8b25632a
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
correlation: qa-2a23a8fd-8b5d-4b5e-a4f7-1ad0aab07735

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a23a8fd-8b5d-4b5e-a4f7-1ad0aab07735
Content-Type: application/json

--- request body ---
{"handle":"qa-8b05fa47717c","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a23a8fd-8b5d-4b5e-a4f7-1ad0aab07735
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a23a8fd-8b5d-4b5e-a4f7-1ad0aab07735"}
```

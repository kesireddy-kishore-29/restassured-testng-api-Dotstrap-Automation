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
| 1 | `POST /v1/accounts` | 201 | 68 | `qa-80b1fcff-1bc1-4286-b97f-a365599dda11` |
| 2 | `POST /v1/accounts` | 201 | 66 | `qa-6f360e8c-07d7-4cc6-8230-49723be738d4` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-b23806ed-f82f-4be3-aaad-512bc349e85c` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-ffaa24f4-666e-465b-ae54-a57072c3b876` |
| 5 | `POST /v1/accounts` | 422 | 14 | `qa-4ecb59ec-612a-47c3-ab68-c0456c727e9d` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-3522f407-1c6b-47bc-b54c-42baabdb9730` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f7658c22-c109-48f8-be5c-4000fcc1efd5` |
| 8 | `POST /v1/auth/token` | 401 | 49 | `qa-4e104ea7-17d6-4348-a5ed-343b53ed8081` |
| 9 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-8db5d4e9-1243-4f39-8b04-43dcda50ea7a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-7d8270be-0aca-429a-b01c-647dae1d9567` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-80b1fcff-1bc1-4286-b97f-a365599dda11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80b1fcff-1bc1-4286-b97f-a365599dda11
Content-Type: application/json

--- request body ---
{"handle":"qa-21b73bd48e0f","displayName":"QA 21b73bd48e0f","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-80b1fcff-1bc1-4286-b97f-a365599dda11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 476
RateLimit-Reset: 7
Location: /v1/accounts/qa-21b73bd48e0f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_42345306-9b76-4dad-9b9a-0c8d5d3360d1","handle":"qa-21b73bd48e0f","displayName":"QA 21b73bd48e0f","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.077137656Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6f360e8c-07d7-4cc6-8230-49723be738d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f360e8c-07d7-4cc6-8230-49723be738d4
Content-Type: application/json

--- request body ---
{"handle":"qa-d584aa7b7953","displayName":"QA d584aa7b7953","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f360e8c-07d7-4cc6-8230-49723be738d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 7
Location: /v1/accounts/qa-d584aa7b7953
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0161ffbd-894d-4453-ab66-f4e6114233ce","handle":"qa-d584aa7b7953","displayName":"QA d584aa7b7953","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.184511708Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b23806ed-f82f-4be3-aaad-512bc349e85c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b23806ed-f82f-4be3-aaad-512bc349e85c
Content-Type: application/json

--- request body ---
{"handle":"qa-21b73bd48e0f","password":"****"}

--- response: 200 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b23806ed-f82f-4be3-aaad-512bc349e85c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_42345306-9b76-4dad-9b9a-0c8d5d3360d1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ffaa24f4-666e-465b-ae54-a57072c3b876

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffaa24f4-666e-465b-ae54-a57072c3b876
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d584aa7b7953","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-ffaa24f4-666e-465b-ae54-a57072c3b876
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
Location: /v1/conversations/cnv_d2b57050-50e6-4c19-bd1b-8093125be5a9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d2b57050-50e6-4c19-bd1b-8093125be5a9","subject":"Error contract","status":"open","region":"eu","participants":["qa-21b73bd48e0f","qa-d584aa7b7953"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.289208416Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-4ecb59ec-612a-47c3-ab68-c0456c727e9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ecb59ec-612a-47c3-ab68-c0456c727e9d
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ecb59ec-612a-47c3-ab68-c0456c727e9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-4ecb59ec-612a-47c3-ab68-c0456c727e9d","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3522f407-1c6b-47bc-b54c-42baabdb9730

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3522f407-1c6b-47bc-b54c-42baabdb9730
Content-Type: application/json

--- request body ---
{"handle":"qa-d584aa7b7953","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-3522f407-1c6b-47bc-b54c-42baabdb9730
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0161ffbd-894d-4453-ab66-f4e6114233ce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7658c22-c109-48f8-be5c-4000fcc1efd5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7658c22-c109-48f8-be5c-4000fcc1efd5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7658c22-c109-48f8-be5c-4000fcc1efd5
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
correlation: qa-4e104ea7-17d6-4348-a5ed-343b53ed8081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e104ea7-17d6-4348-a5ed-343b53ed8081
Content-Type: application/json

--- request body ---
{"handle":"qa-d584aa7b7953","password":"****"}

--- response: 401 in 49 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e104ea7-17d6-4348-a5ed-343b53ed8081
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e104ea7-17d6-4348-a5ed-343b53ed8081"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8db5d4e9-1243-4f39-8b04-43dcda50ea7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8db5d4e9-1243-4f39-8b04-43dcda50ea7a
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8db5d4e9-1243-4f39-8b04-43dcda50ea7a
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
correlation: qa-7d8270be-0aca-429a-b01c-647dae1d9567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d8270be-0aca-429a-b01c-647dae1d9567
Content-Type: application/json

--- request body ---
{"handle":"qa-21b73bd48e0f","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d8270be-0aca-429a-b01c-647dae1d9567
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d8270be-0aca-429a-b01c-647dae1d9567"}
```

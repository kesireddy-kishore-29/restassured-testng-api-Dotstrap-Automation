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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-a4a57604-b8d9-40c9-92c8-4a0c7e069972` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-ab6b0345-d848-44d0-9e62-2efe0f913f95` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-ef94dbda-5dad-4bf0-883a-8b8a21f5b8e3` |
| 4 | `POST /v1/conversations` | 201 | 79 | `qa-f53f78ba-42cb-4e72-a405-664ee16c39df` |
| 5 | `POST /v1/accounts` | 422 | 31 | `qa-a4311af8-366f-4a33-9ce8-1537a0576cea` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-5d291bb4-7f7f-409c-a0ba-ef7fffefa237` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-da4dfc41-b4d6-4ba9-9754-6ec44a1f543c` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-45e55037-e251-47d7-b944-166b3f61bc20` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-4de04286-7d53-4199-941c-8d790ac49eed` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-df58f0dc-5036-476c-9867-97390efd6748` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a4a57604-b8d9-40c9-92c8-4a0c7e069972

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4a57604-b8d9-40c9-92c8-4a0c7e069972
Content-Type: application/json

--- request body ---
{"handle":"qa-75d1c01e397f","displayName":"QA 75d1c01e397f","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4a57604-b8d9-40c9-92c8-4a0c7e069972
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
Location: /v1/accounts/qa-75d1c01e397f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_50caec96-071b-4f33-be50-80a4875c1aa4","handle":"qa-75d1c01e397f","displayName":"QA 75d1c01e397f","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.785667426Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ab6b0345-d848-44d0-9e62-2efe0f913f95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab6b0345-d848-44d0-9e62-2efe0f913f95
Content-Type: application/json

--- request body ---
{"handle":"qa-85944ca79fc9","displayName":"QA 85944ca79fc9","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab6b0345-d848-44d0-9e62-2efe0f913f95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-85944ca79fc9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9af97fad-4e7d-48fa-bad3-8345059ad3c7","handle":"qa-85944ca79fc9","displayName":"QA 85944ca79fc9","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.870542306Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ef94dbda-5dad-4bf0-883a-8b8a21f5b8e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef94dbda-5dad-4bf0-883a-8b8a21f5b8e3
Content-Type: application/json

--- request body ---
{"handle":"qa-75d1c01e397f","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef94dbda-5dad-4bf0-883a-8b8a21f5b8e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_50caec96-071b-4f33-be50-80a4875c1aa4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f53f78ba-42cb-4e72-a405-664ee16c39df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f53f78ba-42cb-4e72-a405-664ee16c39df
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-85944ca79fc9","subject":"Error contract","message":"Hi"}

--- response: 201 in 79 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f53f78ba-42cb-4e72-a405-664ee16c39df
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
Location: /v1/conversations/cnv_8702e7b3-b6f0-40de-9dae-814fec4ada7c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8702e7b3-b6f0-40de-9dae-814fec4ada7c","subject":"Error contract","status":"open","region":"eu","participants":["qa-75d1c01e397f","qa-85944ca79fc9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.031852064Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-a4311af8-366f-4a33-9ce8-1537a0576cea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4311af8-366f-4a33-9ce8-1537a0576cea
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 31 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4311af8-366f-4a33-9ce8-1537a0576cea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-a4311af8-366f-4a33-9ce8-1537a0576cea","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5d291bb4-7f7f-409c-a0ba-ef7fffefa237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d291bb4-7f7f-409c-a0ba-ef7fffefa237
Content-Type: application/json

--- request body ---
{"handle":"qa-85944ca79fc9","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d291bb4-7f7f-409c-a0ba-ef7fffefa237
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9af97fad-4e7d-48fa-bad3-8345059ad3c7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da4dfc41-b4d6-4ba9-9754-6ec44a1f543c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da4dfc41-b4d6-4ba9-9754-6ec44a1f543c
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da4dfc41-b4d6-4ba9-9754-6ec44a1f543c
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
correlation: qa-45e55037-e251-47d7-b944-166b3f61bc20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45e55037-e251-47d7-b944-166b3f61bc20
Content-Type: application/json

--- request body ---
{"handle":"qa-85944ca79fc9","password":"****"}

--- response: 401 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45e55037-e251-47d7-b944-166b3f61bc20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45e55037-e251-47d7-b944-166b3f61bc20"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4de04286-7d53-4199-941c-8d790ac49eed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4de04286-7d53-4199-941c-8d790ac49eed
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4de04286-7d53-4199-941c-8d790ac49eed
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
correlation: qa-df58f0dc-5036-476c-9867-97390efd6748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df58f0dc-5036-476c-9867-97390efd6748
Content-Type: application/json

--- request body ---
{"handle":"qa-75d1c01e397f","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df58f0dc-5036-476c-9867-97390efd6748
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df58f0dc-5036-476c-9867-97390efd6748"}
```

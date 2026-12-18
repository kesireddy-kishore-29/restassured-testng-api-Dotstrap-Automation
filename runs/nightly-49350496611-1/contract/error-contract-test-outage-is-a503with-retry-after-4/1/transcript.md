# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-291af870-e3b6-4b1c-a5e9-19b3b3edac1e` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-7fe15424-6800-452a-9a73-be523dba32d3` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-4dc71ce1-80a5-45e7-ad46-bd99d97f5ade` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-4f1c04cb-4e4d-4cdc-867f-b83af8bd879f` |
| 5 | `DELETE /v1/accounts/me` | 503 | 36 | `qa-cfc5eada-e19c-47e5-a25d-b5a2ffddcd64` |
| 6 | `POST /v1/auth/token` | 200 | 29 | `qa-7c1d3e8c-ae9d-4d7a-8e88-0beed69a49b3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-3adc0ec2-834a-45dc-9944-80e772aa80ee` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-e533cc41-5c24-4944-a927-74f69cd92e20` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-8d7a9d29-5394-44e2-862c-5fd9f661fd12` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-7fcee0f3-f551-479f-b010-5eb0165a61d1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-291af870-e3b6-4b1c-a5e9-19b3b3edac1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-291af870-e3b6-4b1c-a5e9-19b3b3edac1e
Content-Type: application/json

--- request body ---
{"handle":"qa-8cadf498f400","displayName":"QA 8cadf498f400","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-291af870-e3b6-4b1c-a5e9-19b3b3edac1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 9
Location: /v1/accounts/qa-8cadf498f400
X-Served-Region: eu
Content-Length: 181

{"id":"acc_265a07b5-4dfb-4a66-906a-9e88cf70a4f5","handle":"qa-8cadf498f400","displayName":"QA 8cadf498f400","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.924959733Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7fe15424-6800-452a-9a73-be523dba32d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fe15424-6800-452a-9a73-be523dba32d3
Content-Type: application/json

--- request body ---
{"handle":"qa-8ae3a8e9d35a","displayName":"QA 8ae3a8e9d35a","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fe15424-6800-452a-9a73-be523dba32d3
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
Location: /v1/accounts/qa-8ae3a8e9d35a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d20b7d9e-5b42-4d86-879f-dffc951b2c80","handle":"qa-8ae3a8e9d35a","displayName":"QA 8ae3a8e9d35a","region":"eu","role":"user","createdAt":"2026-12-14T17:40:23.954366846Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4dc71ce1-80a5-45e7-ad46-bd99d97f5ade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dc71ce1-80a5-45e7-ad46-bd99d97f5ade
Content-Type: application/json

--- request body ---
{"handle":"qa-8cadf498f400","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dc71ce1-80a5-45e7-ad46-bd99d97f5ade
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_265a07b5-4dfb-4a66-906a-9e88cf70a4f5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4f1c04cb-4e4d-4cdc-867f-b83af8bd879f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f1c04cb-4e4d-4cdc-867f-b83af8bd879f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8ae3a8e9d35a","subject":"Error contract","message":"Hi"}

--- response: 201 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f1c04cb-4e4d-4cdc-867f-b83af8bd879f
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
Location: /v1/conversations/cnv_04c75cff-3843-4354-bae6-bf1d77391203
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_04c75cff-3843-4354-bae6-bf1d77391203","subject":"Error contract","status":"open","region":"eu","participants":["qa-8cadf498f400","qa-8ae3a8e9d35a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.047156493Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cfc5eada-e19c-47e5-a25d-b5a2ffddcd64

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0ab0a15e-ee4e-42ae-8ea3-001a2056fe2e
X-Correlation-Id: qa-cfc5eada-e19c-47e5-a25d-b5a2ffddcd64
Content-Type: application/json

--- response: 503 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfc5eada-e19c-47e5-a25d-b5a2ffddcd64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-cfc5eada-e19c-47e5-a25d-b5a2ffddcd64"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7c1d3e8c-ae9d-4d7a-8e88-0beed69a49b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c1d3e8c-ae9d-4d7a-8e88-0beed69a49b3
Content-Type: application/json

--- request body ---
{"handle":"qa-8ae3a8e9d35a","password":"****"}

--- response: 200 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c1d3e8c-ae9d-4d7a-8e88-0beed69a49b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d20b7d9e-5b42-4d86-879f-dffc951b2c80"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3adc0ec2-834a-45dc-9944-80e772aa80ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3adc0ec2-834a-45dc-9944-80e772aa80ee
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3adc0ec2-834a-45dc-9944-80e772aa80ee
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
correlation: qa-e533cc41-5c24-4944-a927-74f69cd92e20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e533cc41-5c24-4944-a927-74f69cd92e20
Content-Type: application/json

--- request body ---
{"handle":"qa-8ae3a8e9d35a","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e533cc41-5c24-4944-a927-74f69cd92e20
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e533cc41-5c24-4944-a927-74f69cd92e20"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d7a9d29-5394-44e2-862c-5fd9f661fd12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d7a9d29-5394-44e2-862c-5fd9f661fd12
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d7a9d29-5394-44e2-862c-5fd9f661fd12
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
correlation: qa-7fcee0f3-f551-479f-b010-5eb0165a61d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fcee0f3-f551-479f-b010-5eb0165a61d1
Content-Type: application/json

--- request body ---
{"handle":"qa-8cadf498f400","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7fcee0f3-f551-479f-b010-5eb0165a61d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7fcee0f3-f551-479f-b010-5eb0165a61d1"}
```

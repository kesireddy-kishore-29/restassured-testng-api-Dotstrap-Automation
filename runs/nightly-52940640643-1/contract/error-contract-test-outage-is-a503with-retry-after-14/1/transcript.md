# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-ea3dc9db-c173-4367-b868-d5727879ca8d` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-b90b7574-f204-418e-a9eb-f734c07335fd` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-dd3297a5-7a1c-4fd5-999c-7d1987e69b8c` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-9c79c018-d9ee-4d15-b4ea-b8b11d332ae1` |
| 5 | `GET /v1/credits/ledger` | 503 | 17 | `qa-a35b4e8a-99e3-4e7a-9d98-5a7345611741` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-65c4511a-0845-44fa-8fa1-4ee370ea034a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-70a6454d-c779-4847-a93c-b2020673672f` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-09b68631-8226-431f-b573-cec5917e6d6a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-d5b93958-27b9-467d-b70a-a7a1ea10b955` |
| 10 | `POST /v1/auth/token` | 401 | 34 | `qa-63fcea10-bc41-4765-abed-7963056562ea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ea3dc9db-c173-4367-b868-d5727879ca8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea3dc9db-c173-4367-b868-d5727879ca8d
Content-Type: application/json

--- request body ---
{"handle":"qa-62a4ccec04b7","displayName":"QA 62a4ccec04b7","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea3dc9db-c173-4367-b868-d5727879ca8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Location: /v1/accounts/qa-62a4ccec04b7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d319f527-ef58-431f-85f2-8a317628f2eb","handle":"qa-62a4ccec04b7","displayName":"QA 62a4ccec04b7","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.196558587Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b90b7574-f204-418e-a9eb-f734c07335fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b90b7574-f204-418e-a9eb-f734c07335fd
Content-Type: application/json

--- request body ---
{"handle":"qa-601c1a57d395","displayName":"QA 601c1a57d395","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-b90b7574-f204-418e-a9eb-f734c07335fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Location: /v1/accounts/qa-601c1a57d395
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1f2d9d4c-ae6c-4819-8f72-adaa0fc5fb71","handle":"qa-601c1a57d395","displayName":"QA 601c1a57d395","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.247037406Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dd3297a5-7a1c-4fd5-999c-7d1987e69b8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd3297a5-7a1c-4fd5-999c-7d1987e69b8c
Content-Type: application/json

--- request body ---
{"handle":"qa-62a4ccec04b7","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd3297a5-7a1c-4fd5-999c-7d1987e69b8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d319f527-ef58-431f-85f2-8a317628f2eb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9c79c018-d9ee-4d15-b4ea-b8b11d332ae1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c79c018-d9ee-4d15-b4ea-b8b11d332ae1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-601c1a57d395","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c79c018-d9ee-4d15-b4ea-b8b11d332ae1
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
Location: /v1/conversations/cnv_7062eb37-e702-411a-9ac8-18e8df024180
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7062eb37-e702-411a-9ac8-18e8df024180","subject":"Error contract","status":"open","region":"eu","participants":["qa-62a4ccec04b7","qa-601c1a57d395"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:27.329127619Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a35b4e8a-99e3-4e7a-9d98-5a7345611741

--- request headers ---
Accept: application/json
X-Fault-Key: d54c3652-3bc7-48d7-8336-eb6a9e2d068f
X-Fault: unavailable-once
X-Correlation-Id: qa-a35b4e8a-99e3-4e7a-9d98-5a7345611741
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a35b4e8a-99e3-4e7a-9d98-5a7345611741
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-a35b4e8a-99e3-4e7a-9d98-5a7345611741"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-65c4511a-0845-44fa-8fa1-4ee370ea034a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65c4511a-0845-44fa-8fa1-4ee370ea034a
Content-Type: application/json

--- request body ---
{"handle":"qa-601c1a57d395","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-65c4511a-0845-44fa-8fa1-4ee370ea034a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1f2d9d4c-ae6c-4819-8f72-adaa0fc5fb71"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70a6454d-c779-4847-a93c-b2020673672f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70a6454d-c779-4847-a93c-b2020673672f
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70a6454d-c779-4847-a93c-b2020673672f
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
correlation: qa-09b68631-8226-431f-b573-cec5917e6d6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09b68631-8226-431f-b573-cec5917e6d6a
Content-Type: application/json

--- request body ---
{"handle":"qa-601c1a57d395","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09b68631-8226-431f-b573-cec5917e6d6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-09b68631-8226-431f-b573-cec5917e6d6a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5b93958-27b9-467d-b70a-a7a1ea10b955

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5b93958-27b9-467d-b70a-a7a1ea10b955
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5b93958-27b9-467d-b70a-a7a1ea10b955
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
correlation: qa-63fcea10-bc41-4765-abed-7963056562ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63fcea10-bc41-4765-abed-7963056562ea
Content-Type: application/json

--- request body ---
{"handle":"qa-62a4ccec04b7","password":"****"}

--- response: 401 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-63fcea10-bc41-4765-abed-7963056562ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-63fcea10-bc41-4765-abed-7963056562ea"}
```

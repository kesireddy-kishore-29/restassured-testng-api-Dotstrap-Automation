# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-9d00874a-bda0-45d6-8645-d172d27dba5f` |
| 2 | `POST /v1/accounts` | 201 | 66 | `qa-725fa9af-3533-43a0-bff4-67e60c7fc60d` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-4b147176-d9cd-4ed0-89f0-dfdbfc7cc3d0` |
| 4 | `POST /v1/conversations` | 201 | 51 | `qa-a3c3b774-6882-4031-a4dd-7e7679c93a2e` |
| 5 | `POST /v1/auth/token` | 503 | 22 | `qa-f15788fc-cc88-40c9-9d44-516e258e27f0` |
| 6 | `POST /v1/auth/token` | 200 | 109 | `qa-f404bd6e-c10d-4db1-a94e-62e817c02ae2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-dee64b9b-9d30-4906-8ce1-85ddba23cb33` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-90229c80-0688-49a9-b69e-1ed3b232f1ee` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-d06c28f7-d87f-4aba-9452-16a435e624e1` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-f59d2e17-12db-4d57-ac49-e2c88e6a7870` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9d00874a-bda0-45d6-8645-d172d27dba5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d00874a-bda0-45d6-8645-d172d27dba5f
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac69990899b","displayName":"QA 3ac69990899b","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d00874a-bda0-45d6-8645-d172d27dba5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-3ac69990899b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_96051b9c-1302-4695-9da3-8af2427fba5b","handle":"qa-3ac69990899b","displayName":"QA 3ac69990899b","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.687489913Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-725fa9af-3533-43a0-bff4-67e60c7fc60d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-725fa9af-3533-43a0-bff4-67e60c7fc60d
Content-Type: application/json

--- request body ---
{"handle":"qa-9b7db74d151e","displayName":"QA 9b7db74d151e","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-725fa9af-3533-43a0-bff4-67e60c7fc60d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Location: /v1/accounts/qa-9b7db74d151e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_806c83b4-7326-4ab9-8ca2-bd82ee83d0d0","handle":"qa-9b7db74d151e","displayName":"QA 9b7db74d151e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.766764652Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4b147176-d9cd-4ed0-89f0-dfdbfc7cc3d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b147176-d9cd-4ed0-89f0-dfdbfc7cc3d0
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac69990899b","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b147176-d9cd-4ed0-89f0-dfdbfc7cc3d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_96051b9c-1302-4695-9da3-8af2427fba5b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a3c3b774-6882-4031-a4dd-7e7679c93a2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3c3b774-6882-4031-a4dd-7e7679c93a2e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9b7db74d151e","subject":"Error contract","message":"Hi"}

--- response: 201 in 51 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3c3b774-6882-4031-a4dd-7e7679c93a2e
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
Location: /v1/conversations/cnv_0fa59b03-4765-4158-a2f0-5667079517ea
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0fa59b03-4765-4158-a2f0-5667079517ea","subject":"Error contract","status":"open","region":"eu","participants":["qa-3ac69990899b","qa-9b7db74d151e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.890605949Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-f15788fc-cc88-40c9-9d44-516e258e27f0

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c65947e5-2138-4b51-89c2-caaadcb5b497
X-Correlation-Id: qa-f15788fc-cc88-40c9-9d44-516e258e27f0
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac69990899b","password":"****"}

--- response: 503 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f15788fc-cc88-40c9-9d44-516e258e27f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-f15788fc-cc88-40c9-9d44-516e258e27f0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f404bd6e-c10d-4db1-a94e-62e817c02ae2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f404bd6e-c10d-4db1-a94e-62e817c02ae2
Content-Type: application/json

--- request body ---
{"handle":"qa-9b7db74d151e","password":"****"}

--- response: 200 in 109 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f404bd6e-c10d-4db1-a94e-62e817c02ae2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_806c83b4-7326-4ab9-8ca2-bd82ee83d0d0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dee64b9b-9d30-4906-8ce1-85ddba23cb33

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dee64b9b-9d30-4906-8ce1-85ddba23cb33
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dee64b9b-9d30-4906-8ce1-85ddba23cb33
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
correlation: qa-90229c80-0688-49a9-b69e-1ed3b232f1ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90229c80-0688-49a9-b69e-1ed3b232f1ee
Content-Type: application/json

--- request body ---
{"handle":"qa-9b7db74d151e","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-90229c80-0688-49a9-b69e-1ed3b232f1ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-90229c80-0688-49a9-b69e-1ed3b232f1ee"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d06c28f7-d87f-4aba-9452-16a435e624e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d06c28f7-d87f-4aba-9452-16a435e624e1
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d06c28f7-d87f-4aba-9452-16a435e624e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f59d2e17-12db-4d57-ac49-e2c88e6a7870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f59d2e17-12db-4d57-ac49-e2c88e6a7870
Content-Type: application/json

--- request body ---
{"handle":"qa-3ac69990899b","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f59d2e17-12db-4d57-ac49-e2c88e6a7870
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f59d2e17-12db-4d57-ac49-e2c88e6a7870"}
```

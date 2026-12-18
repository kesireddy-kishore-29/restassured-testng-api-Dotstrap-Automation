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
| 1 | `POST /v1/accounts` | 201 | 95 | `qa-c60cbfc6-d30a-4ad0-98df-dfb5c125cd07` |
| 2 | `POST /v1/accounts` | 201 | 59 | `qa-8bc1bbd3-1265-45af-a9e4-586f596f52ea` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-8c57272f-0b94-48c8-9d33-ca6c25ab26fd` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-38fce27d-cb8d-41da-95f3-35ca78a71d93` |
| 5 | `POST /v1/auth/token` | 503 | 30 | `qa-cdb04813-e1cb-4241-972c-f068d8e618ac` |
| 6 | `POST /v1/auth/token` | 200 | 86 | `qa-2c71696e-7f9d-40ac-89a0-fbe32b584e21` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-44c544d8-357b-46b0-8b90-df5f67dfae9f` |
| 8 | `POST /v1/auth/token` | 401 | 45 | `qa-75d7782d-d914-4884-8d29-7a7873d4a22f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-2d005048-161e-4f88-921a-b48ce8a6e344` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-1993be97-8916-497a-8801-dbbdc7f6c9c1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c60cbfc6-d30a-4ad0-98df-dfb5c125cd07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c60cbfc6-d30a-4ad0-98df-dfb5c125cd07
Content-Type: application/json

--- request body ---
{"handle":"qa-f934c5570a93","displayName":"QA f934c5570a93","password":"****","region":"eu"}

--- response: 201 in 95 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-c60cbfc6-d30a-4ad0-98df-dfb5c125cd07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-f934c5570a93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_06e04367-0e40-42b6-8fad-9e924f7beb0e","handle":"qa-f934c5570a93","displayName":"QA f934c5570a93","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.856564467Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8bc1bbd3-1265-45af-a9e4-586f596f52ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bc1bbd3-1265-45af-a9e4-586f596f52ea
Content-Type: application/json

--- request body ---
{"handle":"qa-99602e9be992","displayName":"QA 99602e9be992","password":"****","region":"eu"}

--- response: 201 in 59 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bc1bbd3-1265-45af-a9e4-586f596f52ea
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
Location: /v1/accounts/qa-99602e9be992
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8e30a12-a525-4baa-8da1-d8a302f1e646","handle":"qa-99602e9be992","displayName":"QA 99602e9be992","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.945834161Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8c57272f-0b94-48c8-9d33-ca6c25ab26fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c57272f-0b94-48c8-9d33-ca6c25ab26fd
Content-Type: application/json

--- request body ---
{"handle":"qa-f934c5570a93","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c57272f-0b94-48c8-9d33-ca6c25ab26fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_06e04367-0e40-42b6-8fad-9e924f7beb0e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-38fce27d-cb8d-41da-95f3-35ca78a71d93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38fce27d-cb8d-41da-95f3-35ca78a71d93
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-99602e9be992","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-38fce27d-cb8d-41da-95f3-35ca78a71d93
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
Location: /v1/conversations/cnv_e686ea12-ee50-47fd-8ed5-8078e5117f5a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e686ea12-ee50-47fd-8ed5-8078e5117f5a","subject":"Error contract","status":"open","region":"eu","participants":["qa-f934c5570a93","qa-99602e9be992"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.036061999Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cdb04813-e1cb-4241-972c-f068d8e618ac

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: bc5aa6e7-65f1-431c-88f0-03b7f5568d55
X-Correlation-Id: qa-cdb04813-e1cb-4241-972c-f068d8e618ac
Content-Type: application/json

--- request body ---
{"handle":"qa-f934c5570a93","password":"****"}

--- response: 503 in 30 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cdb04813-e1cb-4241-972c-f068d8e618ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-cdb04813-e1cb-4241-972c-f068d8e618ac"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2c71696e-7f9d-40ac-89a0-fbe32b584e21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c71696e-7f9d-40ac-89a0-fbe32b584e21
Content-Type: application/json

--- request body ---
{"handle":"qa-99602e9be992","password":"****"}

--- response: 200 in 86 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c71696e-7f9d-40ac-89a0-fbe32b584e21
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8e30a12-a525-4baa-8da1-d8a302f1e646"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-44c544d8-357b-46b0-8b90-df5f67dfae9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44c544d8-357b-46b0-8b90-df5f67dfae9f
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-44c544d8-357b-46b0-8b90-df5f67dfae9f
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
correlation: qa-75d7782d-d914-4884-8d29-7a7873d4a22f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75d7782d-d914-4884-8d29-7a7873d4a22f
Content-Type: application/json

--- request body ---
{"handle":"qa-99602e9be992","password":"****"}

--- response: 401 in 45 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75d7782d-d914-4884-8d29-7a7873d4a22f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75d7782d-d914-4884-8d29-7a7873d4a22f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2d005048-161e-4f88-921a-b48ce8a6e344

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d005048-161e-4f88-921a-b48ce8a6e344
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2d005048-161e-4f88-921a-b48ce8a6e344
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
correlation: qa-1993be97-8916-497a-8801-dbbdc7f6c9c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1993be97-8916-497a-8801-dbbdc7f6c9c1
Content-Type: application/json

--- request body ---
{"handle":"qa-f934c5570a93","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1993be97-8916-497a-8801-dbbdc7f6c9c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1993be97-8916-497a-8801-dbbdc7f6c9c1"}
```

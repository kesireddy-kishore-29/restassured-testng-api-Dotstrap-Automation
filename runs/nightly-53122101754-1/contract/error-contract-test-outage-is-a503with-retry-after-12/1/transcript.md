# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-249d056f-f5f0-4567-921c-b5493e9b231f` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-5812afba-1582-431d-96c7-e55926b39959` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-bb09b231-adb7-4d99-b0c5-1e6767c601e1` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-a53d3e34-aff3-4c8a-a7f5-c0679cc3fa97` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 20 | `qa-4ef16945-49de-405c-9952-99aec3922f42` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-a881728f-3260-40ee-8d0b-f88ab884ff87` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-31ea38c0-3549-4e2a-a39e-23a07c7c140f` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-fdb4dd2a-65d5-4d39-b8b4-34690bf23f0b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-87b72e68-9caa-4186-bda9-c7bdc798572f` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-86927371-48f5-48af-8f1b-7b2bdc2cd082` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-249d056f-f5f0-4567-921c-b5493e9b231f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-249d056f-f5f0-4567-921c-b5493e9b231f
Content-Type: application/json

--- request body ---
{"handle":"qa-810ccb83925f","displayName":"QA 810ccb83925f","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 01 Jan 2027 09:55:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-249d056f-f5f0-4567-921c-b5493e9b231f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Location: /v1/accounts/qa-810ccb83925f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a895cf62-65a0-42cd-a439-f4dee5164f0a","handle":"qa-810ccb83925f","displayName":"QA 810ccb83925f","region":"eu","role":"user","createdAt":"2027-01-01T09:55:11.992215156Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5812afba-1582-431d-96c7-e55926b39959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5812afba-1582-431d-96c7-e55926b39959
Content-Type: application/json

--- request body ---
{"handle":"qa-f1078a6a522f","displayName":"QA f1078a6a522f","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-5812afba-1582-431d-96c7-e55926b39959
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Location: /v1/accounts/qa-f1078a6a522f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bc975dfe-25b3-4fbe-ae4b-61bbeb1416be","handle":"qa-f1078a6a522f","displayName":"QA f1078a6a522f","region":"eu","role":"user","createdAt":"2027-01-01T09:55:12.039817885Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bb09b231-adb7-4d99-b0c5-1e6767c601e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb09b231-adb7-4d99-b0c5-1e6767c601e1
Content-Type: application/json

--- request body ---
{"handle":"qa-810ccb83925f","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb09b231-adb7-4d99-b0c5-1e6767c601e1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a895cf62-65a0-42cd-a439-f4dee5164f0a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a53d3e34-aff3-4c8a-a7f5-c0679cc3fa97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a53d3e34-aff3-4c8a-a7f5-c0679cc3fa97
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f1078a6a522f","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a53d3e34-aff3-4c8a-a7f5-c0679cc3fa97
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
Location: /v1/conversations/cnv_bbbcec3f-63d7-4e9a-a773-7ab8c79066c1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bbbcec3f-63d7-4e9a-a773-7ab8c79066c1","subject":"Error contract","status":"open","region":"eu","participants":["qa-810ccb83925f","qa-f1078a6a522f"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:12.143930323Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_bbbcec3f-63d7-4e9a-a773-7ab8c79066c1/close
correlation: qa-4ef16945-49de-405c-9952-99aec3922f42

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c6c9dada-ecc3-422b-857e-57fced8c03d5
X-Correlation-Id: qa-4ef16945-49de-405c-9952-99aec3922f42
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ef16945-49de-405c-9952-99aec3922f42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_bbbcec3f-63d7-4e9a-a773-7ab8c79066c1/close","correlationId":"qa-4ef16945-49de-405c-9952-99aec3922f42"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a881728f-3260-40ee-8d0b-f88ab884ff87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a881728f-3260-40ee-8d0b-f88ab884ff87
Content-Type: application/json

--- request body ---
{"handle":"qa-f1078a6a522f","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a881728f-3260-40ee-8d0b-f88ab884ff87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc975dfe-25b3-4fbe-ae4b-61bbeb1416be"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31ea38c0-3549-4e2a-a39e-23a07c7c140f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31ea38c0-3549-4e2a-a39e-23a07c7c140f
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31ea38c0-3549-4e2a-a39e-23a07c7c140f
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
correlation: qa-fdb4dd2a-65d5-4d39-b8b4-34690bf23f0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdb4dd2a-65d5-4d39-b8b4-34690bf23f0b
Content-Type: application/json

--- request body ---
{"handle":"qa-f1078a6a522f","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fdb4dd2a-65d5-4d39-b8b4-34690bf23f0b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fdb4dd2a-65d5-4d39-b8b4-34690bf23f0b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87b72e68-9caa-4186-bda9-c7bdc798572f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87b72e68-9caa-4186-bda9-c7bdc798572f
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87b72e68-9caa-4186-bda9-c7bdc798572f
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
correlation: qa-86927371-48f5-48af-8f1b-7b2bdc2cd082

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86927371-48f5-48af-8f1b-7b2bdc2cd082
Content-Type: application/json

--- request body ---
{"handle":"qa-810ccb83925f","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86927371-48f5-48af-8f1b-7b2bdc2cd082
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-86927371-48f5-48af-8f1b-7b2bdc2cd082"}
```

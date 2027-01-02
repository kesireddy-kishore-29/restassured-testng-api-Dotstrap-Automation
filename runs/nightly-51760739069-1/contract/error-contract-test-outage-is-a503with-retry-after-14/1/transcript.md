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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-f29401c7-1ff2-4bac-b584-bece0a9e1e46` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-30e46160-9f8f-4a63-9d01-9c22969da3c9` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-b638038a-0053-46fc-a8d2-0e6989c8d28e` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-5beda315-212d-46ba-8688-42caaa408907` |
| 5 | `GET /v1/credits/ledger` | 503 | 22 | `qa-01c229fd-c3ff-4927-9e4a-6bb6cf388d2c` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-af8ef637-3285-41ac-a9a5-842db8e80f1a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-554032af-750e-44d3-974a-cd570f920f39` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-f5e03db3-f197-4023-b161-a1939fe6b80e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-36b92cb1-2f5b-462d-bd0f-4707aa953721` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-22c732b2-47c8-4385-92e8-15b5fa45497b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f29401c7-1ff2-4bac-b584-bece0a9e1e46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f29401c7-1ff2-4bac-b584-bece0a9e1e46
Content-Type: application/json

--- request body ---
{"handle":"qa-99b5f39b94be","displayName":"QA 99b5f39b94be","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-f29401c7-1ff2-4bac-b584-bece0a9e1e46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Location: /v1/accounts/qa-99b5f39b94be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9d8a5c8b-bd7d-486a-8bf5-5188eebf903a","handle":"qa-99b5f39b94be","displayName":"QA 99b5f39b94be","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.949314770Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-30e46160-9f8f-4a63-9d01-9c22969da3c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30e46160-9f8f-4a63-9d01-9c22969da3c9
Content-Type: application/json

--- request body ---
{"handle":"qa-6552d4eecc21","displayName":"QA 6552d4eecc21","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-30e46160-9f8f-4a63-9d01-9c22969da3c9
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
Location: /v1/accounts/qa-6552d4eecc21
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c88b1ace-9869-4123-ad91-138758efb706","handle":"qa-6552d4eecc21","displayName":"QA 6552d4eecc21","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.005148072Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b638038a-0053-46fc-a8d2-0e6989c8d28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b638038a-0053-46fc-a8d2-0e6989c8d28e
Content-Type: application/json

--- request body ---
{"handle":"qa-99b5f39b94be","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-b638038a-0053-46fc-a8d2-0e6989c8d28e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9d8a5c8b-bd7d-486a-8bf5-5188eebf903a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5beda315-212d-46ba-8688-42caaa408907

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5beda315-212d-46ba-8688-42caaa408907
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6552d4eecc21","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5beda315-212d-46ba-8688-42caaa408907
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
Location: /v1/conversations/cnv_81d4617e-71e9-43b6-bbf9-4cb4d4719ae0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_81d4617e-71e9-43b6-bbf9-4cb4d4719ae0","subject":"Error contract","status":"open","region":"eu","participants":["qa-99b5f39b94be","qa-6552d4eecc21"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.070768821Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-01c229fd-c3ff-4927-9e4a-6bb6cf388d2c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: eabb63ae-5b71-44b7-9eda-38cc7ff80dbc
X-Correlation-Id: qa-01c229fd-c3ff-4927-9e4a-6bb6cf388d2c
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-01c229fd-c3ff-4927-9e4a-6bb6cf388d2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-01c229fd-c3ff-4927-9e4a-6bb6cf388d2c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-af8ef637-3285-41ac-a9a5-842db8e80f1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af8ef637-3285-41ac-a9a5-842db8e80f1a
Content-Type: application/json

--- request body ---
{"handle":"qa-6552d4eecc21","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-af8ef637-3285-41ac-a9a5-842db8e80f1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c88b1ace-9869-4123-ad91-138758efb706"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-554032af-750e-44d3-974a-cd570f920f39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-554032af-750e-44d3-974a-cd570f920f39
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-554032af-750e-44d3-974a-cd570f920f39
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
correlation: qa-f5e03db3-f197-4023-b161-a1939fe6b80e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5e03db3-f197-4023-b161-a1939fe6b80e
Content-Type: application/json

--- request body ---
{"handle":"qa-6552d4eecc21","password":"****"}

--- response: 401 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5e03db3-f197-4023-b161-a1939fe6b80e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f5e03db3-f197-4023-b161-a1939fe6b80e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-36b92cb1-2f5b-462d-bd0f-4707aa953721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b92cb1-2f5b-462d-bd0f-4707aa953721
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-36b92cb1-2f5b-462d-bd0f-4707aa953721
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
correlation: qa-22c732b2-47c8-4385-92e8-15b5fa45497b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22c732b2-47c8-4385-92e8-15b5fa45497b
Content-Type: application/json

--- request body ---
{"handle":"qa-99b5f39b94be","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-22c732b2-47c8-4385-92e8-15b5fa45497b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-22c732b2-47c8-4385-92e8-15b5fa45497b"}
```

# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-a7f13b61-a326-4ce2-b2fd-d5113beeaef7` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-ab77bc46-d7c9-47e1-9c1c-9f9122f0e484` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-08c421b6-9c4d-4e3e-802d-d6e875e9eaf1` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-461d4b17-3803-4aa2-8294-f73f5619a7bf` |
| 5 | `GET /v1/conversations` | 503 | 93 | `qa-9a0b1813-2989-4076-bf6d-c7d401f96857` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-aa75f14d-22d5-4588-a297-f3604093f838` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-792453f6-e989-472c-bb49-52464bf81d80` |
| 8 | `POST /v1/auth/token` | 401 | 37 | `qa-e45c6658-b65c-4ae3-b1b9-aba997486af1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-6870ce17-15e9-41c6-a029-90b53d9b9133` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-4d1a84b3-5196-45bc-8473-b7ca303a2286` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a7f13b61-a326-4ce2-b2fd-d5113beeaef7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7f13b61-a326-4ce2-b2fd-d5113beeaef7
Content-Type: application/json

--- request body ---
{"handle":"qa-4cd265c53961","displayName":"QA 4cd265c53961","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7f13b61-a326-4ce2-b2fd-d5113beeaef7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 8
Location: /v1/accounts/qa-4cd265c53961
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e34f5992-e1da-43c9-91c9-7ca83fd319d5","handle":"qa-4cd265c53961","displayName":"QA 4cd265c53961","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.524732581Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ab77bc46-d7c9-47e1-9c1c-9f9122f0e484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab77bc46-d7c9-47e1-9c1c-9f9122f0e484
Content-Type: application/json

--- request body ---
{"handle":"qa-d6aafbf4c130","displayName":"QA d6aafbf4c130","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab77bc46-d7c9-47e1-9c1c-9f9122f0e484
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Location: /v1/accounts/qa-d6aafbf4c130
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe064c7d-745f-4a26-9e6e-60486689146d","handle":"qa-d6aafbf4c130","displayName":"QA d6aafbf4c130","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.595078648Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-08c421b6-9c4d-4e3e-802d-d6e875e9eaf1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08c421b6-9c4d-4e3e-802d-d6e875e9eaf1
Content-Type: application/json

--- request body ---
{"handle":"qa-4cd265c53961","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-08c421b6-9c4d-4e3e-802d-d6e875e9eaf1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e34f5992-e1da-43c9-91c9-7ca83fd319d5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-461d4b17-3803-4aa2-8294-f73f5619a7bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-461d4b17-3803-4aa2-8294-f73f5619a7bf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d6aafbf4c130","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-461d4b17-3803-4aa2-8294-f73f5619a7bf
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
Location: /v1/conversations/cnv_334173b4-3794-4c3a-97a0-2a34ea4726e3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_334173b4-3794-4c3a-97a0-2a34ea4726e3","subject":"Error contract","status":"open","region":"eu","participants":["qa-4cd265c53961","qa-d6aafbf4c130"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:13.748691387Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-9a0b1813-2989-4076-bf6d-c7d401f96857

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 751fa844-b50d-4f31-93e0-47cde1abe86e
X-Correlation-Id: qa-9a0b1813-2989-4076-bf6d-c7d401f96857
Content-Type: application/json

--- response: 503 in 93 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9a0b1813-2989-4076-bf6d-c7d401f96857
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-9a0b1813-2989-4076-bf6d-c7d401f96857"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-aa75f14d-22d5-4588-a297-f3604093f838

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa75f14d-22d5-4588-a297-f3604093f838
Content-Type: application/json

--- request body ---
{"handle":"qa-d6aafbf4c130","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa75f14d-22d5-4588-a297-f3604093f838
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe064c7d-745f-4a26-9e6e-60486689146d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-792453f6-e989-472c-bb49-52464bf81d80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-792453f6-e989-472c-bb49-52464bf81d80
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-792453f6-e989-472c-bb49-52464bf81d80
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
correlation: qa-e45c6658-b65c-4ae3-b1b9-aba997486af1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e45c6658-b65c-4ae3-b1b9-aba997486af1
Content-Type: application/json

--- request body ---
{"handle":"qa-d6aafbf4c130","password":"****"}

--- response: 401 in 37 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e45c6658-b65c-4ae3-b1b9-aba997486af1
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e45c6658-b65c-4ae3-b1b9-aba997486af1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6870ce17-15e9-41c6-a029-90b53d9b9133

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6870ce17-15e9-41c6-a029-90b53d9b9133
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6870ce17-15e9-41c6-a029-90b53d9b9133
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
correlation: qa-4d1a84b3-5196-45bc-8473-b7ca303a2286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d1a84b3-5196-45bc-8473-b7ca303a2286
Content-Type: application/json

--- request body ---
{"handle":"qa-4cd265c53961","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d1a84b3-5196-45bc-8473-b7ca303a2286
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d1a84b3-5196-45bc-8473-b7ca303a2286"}
```

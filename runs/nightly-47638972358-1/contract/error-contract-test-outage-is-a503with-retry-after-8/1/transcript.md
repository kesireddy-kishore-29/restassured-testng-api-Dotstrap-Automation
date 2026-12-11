# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-3c38779c-615b-4e00-a106-765b87ff3742` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-8b46fcaa-5213-4781-a3ad-04c1e6d3bfb3` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-b554b3e9-cc71-4ec4-a587-e20556144b18` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-2071dbb6-152d-429a-be8f-94ccd097b2d1` |
| 5 | `GET /v1/conversations/{id}` | 503 | 34 | `qa-322bbadb-31a7-4629-afe0-76b0a59c7329` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-f09ab96c-b037-40f4-967f-539a76b12927` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-3359a1ca-62f6-43de-b205-6741af7beb0a` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-d89f158b-20e5-44e6-9123-15e5adcd6b5c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-2830d79c-de72-43a6-b426-2485b212387c` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-8d29306a-6d02-4411-83c6-19c7301bb8ab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3c38779c-615b-4e00-a106-765b87ff3742

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c38779c-615b-4e00-a106-765b87ff3742
Content-Type: application/json

--- request body ---
{"handle":"qa-5eaabfb2debd","displayName":"QA 5eaabfb2debd","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c38779c-615b-4e00-a106-765b87ff3742
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Location: /v1/accounts/qa-5eaabfb2debd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_361d689b-a5e2-4fd5-8230-c81a9717d64a","handle":"qa-5eaabfb2debd","displayName":"QA 5eaabfb2debd","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.693273425Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8b46fcaa-5213-4781-a3ad-04c1e6d3bfb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b46fcaa-5213-4781-a3ad-04c1e6d3bfb3
Content-Type: application/json

--- request body ---
{"handle":"qa-bf1757bb9229","displayName":"QA bf1757bb9229","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b46fcaa-5213-4781-a3ad-04c1e6d3bfb3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Location: /v1/accounts/qa-bf1757bb9229
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2448a648-2ef7-4c7f-8279-c5b95ea4a971","handle":"qa-bf1757bb9229","displayName":"QA bf1757bb9229","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.743196824Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b554b3e9-cc71-4ec4-a587-e20556144b18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b554b3e9-cc71-4ec4-a587-e20556144b18
Content-Type: application/json

--- request body ---
{"handle":"qa-5eaabfb2debd","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b554b3e9-cc71-4ec4-a587-e20556144b18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_361d689b-a5e2-4fd5-8230-c81a9717d64a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2071dbb6-152d-429a-be8f-94ccd097b2d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2071dbb6-152d-429a-be8f-94ccd097b2d1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf1757bb9229","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-2071dbb6-152d-429a-be8f-94ccd097b2d1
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
Location: /v1/conversations/cnv_19e1718f-760c-41bc-9d83-3650c6df1b7a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_19e1718f-760c-41bc-9d83-3650c6df1b7a","subject":"Error contract","status":"open","region":"eu","participants":["qa-5eaabfb2debd","qa-bf1757bb9229"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.835321510Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_19e1718f-760c-41bc-9d83-3650c6df1b7a
correlation: qa-322bbadb-31a7-4629-afe0-76b0a59c7329

--- request headers ---
Accept: application/json
X-Fault-Key: f9ea9bdd-d431-4e8d-89f7-773c49d17ec1
X-Fault: unavailable-once
X-Correlation-Id: qa-322bbadb-31a7-4629-afe0-76b0a59c7329
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-322bbadb-31a7-4629-afe0-76b0a59c7329
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_19e1718f-760c-41bc-9d83-3650c6df1b7a","correlationId":"qa-322bbadb-31a7-4629-afe0-76b0a59c7329"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f09ab96c-b037-40f4-967f-539a76b12927

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f09ab96c-b037-40f4-967f-539a76b12927
Content-Type: application/json

--- request body ---
{"handle":"qa-bf1757bb9229","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-f09ab96c-b037-40f4-967f-539a76b12927
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2448a648-2ef7-4c7f-8279-c5b95ea4a971"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3359a1ca-62f6-43de-b205-6741af7beb0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3359a1ca-62f6-43de-b205-6741af7beb0a
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3359a1ca-62f6-43de-b205-6741af7beb0a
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
correlation: qa-d89f158b-20e5-44e6-9123-15e5adcd6b5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d89f158b-20e5-44e6-9123-15e5adcd6b5c
Content-Type: application/json

--- request body ---
{"handle":"qa-bf1757bb9229","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d89f158b-20e5-44e6-9123-15e5adcd6b5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d89f158b-20e5-44e6-9123-15e5adcd6b5c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2830d79c-de72-43a6-b426-2485b212387c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2830d79c-de72-43a6-b426-2485b212387c
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2830d79c-de72-43a6-b426-2485b212387c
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
correlation: qa-8d29306a-6d02-4411-83c6-19c7301bb8ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d29306a-6d02-4411-83c6-19c7301bb8ab
Content-Type: application/json

--- request body ---
{"handle":"qa-5eaabfb2debd","password":"****"}

--- response: 401 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d29306a-6d02-4411-83c6-19c7301bb8ab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d29306a-6d02-4411-83c6-19c7301bb8ab"}
```

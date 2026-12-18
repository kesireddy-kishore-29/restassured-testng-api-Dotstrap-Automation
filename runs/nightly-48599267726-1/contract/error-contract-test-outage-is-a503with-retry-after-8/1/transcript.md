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
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-82865337-4fc6-4315-93d5-86bf2bfecf66` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-b563d942-b826-4492-8ce3-56817a9206ae` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-a64ba567-dd36-46d5-aca8-4e47990205e2` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-6fa0979b-93c9-4305-b373-f49a16549ab8` |
| 5 | `GET /v1/conversations/{id}` | 503 | 9 | `qa-09b6212e-8681-41a2-b782-79e6d178368b` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-f98dab2b-6b67-4bd3-828c-6a64102f30c0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-68341188-cee9-4e08-ba51-a3bc792c4ae6` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-c1da761a-12a6-40d3-ab7b-7ea4dedab906` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8207ac61-1d68-4a9b-b72f-d1f58a367f4e` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-28376607-5a07-4859-8444-e2d1c0453253` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-82865337-4fc6-4315-93d5-86bf2bfecf66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82865337-4fc6-4315-93d5-86bf2bfecf66
Content-Type: application/json

--- request body ---
{"handle":"qa-6aa152c4d26c","displayName":"QA 6aa152c4d26c","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-82865337-4fc6-4315-93d5-86bf2bfecf66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 7
Location: /v1/accounts/qa-6aa152c4d26c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a0ae0ca9-3395-4016-baa2-9c2b59636059","handle":"qa-6aa152c4d26c","displayName":"QA 6aa152c4d26c","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.040849457Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b563d942-b826-4492-8ce3-56817a9206ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b563d942-b826-4492-8ce3-56817a9206ae
Content-Type: application/json

--- request body ---
{"handle":"qa-d712a1aa7acd","displayName":"QA d712a1aa7acd","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b563d942-b826-4492-8ce3-56817a9206ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Location: /v1/accounts/qa-d712a1aa7acd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e451338-9042-49ff-b034-85532257a27e","handle":"qa-d712a1aa7acd","displayName":"QA d712a1aa7acd","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.096160379Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a64ba567-dd36-46d5-aca8-4e47990205e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a64ba567-dd36-46d5-aca8-4e47990205e2
Content-Type: application/json

--- request body ---
{"handle":"qa-6aa152c4d26c","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a64ba567-dd36-46d5-aca8-4e47990205e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a0ae0ca9-3395-4016-baa2-9c2b59636059"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6fa0979b-93c9-4305-b373-f49a16549ab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fa0979b-93c9-4305-b373-f49a16549ab8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d712a1aa7acd","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fa0979b-93c9-4305-b373-f49a16549ab8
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
Location: /v1/conversations/cnv_56089f9a-bbca-420d-bfb8-f36bcf5c64d1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_56089f9a-bbca-420d-bfb8-f36bcf5c64d1","subject":"Error contract","status":"open","region":"eu","participants":["qa-6aa152c4d26c","qa-d712a1aa7acd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.182686512Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_56089f9a-bbca-420d-bfb8-f36bcf5c64d1
correlation: qa-09b6212e-8681-41a2-b782-79e6d178368b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4387524f-48c9-4467-abe0-c354a419c028
X-Correlation-Id: qa-09b6212e-8681-41a2-b782-79e6d178368b
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-09b6212e-8681-41a2-b782-79e6d178368b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_56089f9a-bbca-420d-bfb8-f36bcf5c64d1","correlationId":"qa-09b6212e-8681-41a2-b782-79e6d178368b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f98dab2b-6b67-4bd3-828c-6a64102f30c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f98dab2b-6b67-4bd3-828c-6a64102f30c0
Content-Type: application/json

--- request body ---
{"handle":"qa-d712a1aa7acd","password":"****"}

--- response: 200 in 38 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f98dab2b-6b67-4bd3-828c-6a64102f30c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e451338-9042-49ff-b034-85532257a27e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-68341188-cee9-4e08-ba51-a3bc792c4ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68341188-cee9-4e08-ba51-a3bc792c4ae6
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-68341188-cee9-4e08-ba51-a3bc792c4ae6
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
correlation: qa-c1da761a-12a6-40d3-ab7b-7ea4dedab906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1da761a-12a6-40d3-ab7b-7ea4dedab906
Content-Type: application/json

--- request body ---
{"handle":"qa-d712a1aa7acd","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1da761a-12a6-40d3-ab7b-7ea4dedab906
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c1da761a-12a6-40d3-ab7b-7ea4dedab906"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8207ac61-1d68-4a9b-b72f-d1f58a367f4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8207ac61-1d68-4a9b-b72f-d1f58a367f4e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8207ac61-1d68-4a9b-b72f-d1f58a367f4e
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
correlation: qa-28376607-5a07-4859-8444-e2d1c0453253

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28376607-5a07-4859-8444-e2d1c0453253
Content-Type: application/json

--- request body ---
{"handle":"qa-6aa152c4d26c","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28376607-5a07-4859-8444-e2d1c0453253
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28376607-5a07-4859-8444-e2d1c0453253"}
```

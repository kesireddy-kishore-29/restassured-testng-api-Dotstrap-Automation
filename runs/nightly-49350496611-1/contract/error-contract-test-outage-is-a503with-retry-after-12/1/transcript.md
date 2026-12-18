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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-07a3e5de-3bf5-4572-a4ab-819a1a1610b4` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-04b4bf81-c874-4064-9a76-ab11ee383755` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-b90b3cdc-a9cb-49c1-a010-86482247d60b` |
| 4 | `POST /v1/conversations` | 201 | 39 | `qa-be2a9c9c-35c9-40d5-a13f-9f0425737783` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 35 | `qa-781ac7b6-1796-46e3-92b2-5a791e10791c` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-23aa50bd-9f82-4a1c-976e-285e68b27619` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-bad538f6-5665-4952-9ffd-d791aec0d851` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-af8c578b-51b7-47e9-9da3-5f0ce5aca0c6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-81326355-ab1c-4e62-bb9b-a29e73e079af` |
| 10 | `POST /v1/auth/token` | 401 | 11 | `qa-f34f58f5-dba9-4224-abf8-6fc580c73654` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-07a3e5de-3bf5-4572-a4ab-819a1a1610b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07a3e5de-3bf5-4572-a4ab-819a1a1610b4
Content-Type: application/json

--- request body ---
{"handle":"qa-ed035198a0db","displayName":"QA ed035198a0db","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-07a3e5de-3bf5-4572-a4ab-819a1a1610b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 8
Location: /v1/accounts/qa-ed035198a0db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_44a08d5b-a922-47a2-adbb-93395686f974","handle":"qa-ed035198a0db","displayName":"QA ed035198a0db","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.694574988Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-04b4bf81-c874-4064-9a76-ab11ee383755

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04b4bf81-c874-4064-9a76-ab11ee383755
Content-Type: application/json

--- request body ---
{"handle":"qa-0bf17a056e34","displayName":"QA 0bf17a056e34","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-04b4bf81-c874-4064-9a76-ab11ee383755
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 8
Location: /v1/accounts/qa-0bf17a056e34
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8112b1f-5b6a-47bf-827c-1d7cf2b7e39c","handle":"qa-0bf17a056e34","displayName":"QA 0bf17a056e34","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.716401624Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b90b3cdc-a9cb-49c1-a010-86482247d60b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b90b3cdc-a9cb-49c1-a010-86482247d60b
Content-Type: application/json

--- request body ---
{"handle":"qa-ed035198a0db","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b90b3cdc-a9cb-49c1-a010-86482247d60b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_44a08d5b-a922-47a2-adbb-93395686f974"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-be2a9c9c-35c9-40d5-a13f-9f0425737783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be2a9c9c-35c9-40d5-a13f-9f0425737783
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0bf17a056e34","subject":"Error contract","message":"Hi"}

--- response: 201 in 39 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-be2a9c9c-35c9-40d5-a13f-9f0425737783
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
Location: /v1/conversations/cnv_87120831-a109-47a3-baee-0623881d13b4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_87120831-a109-47a3-baee-0623881d13b4","subject":"Error contract","status":"open","region":"eu","participants":["qa-ed035198a0db","qa-0bf17a056e34"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.783036523Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_87120831-a109-47a3-baee-0623881d13b4/close
correlation: qa-781ac7b6-1796-46e3-92b2-5a791e10791c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 995a6942-4a63-4777-a107-e7575b9f52f3
X-Correlation-Id: qa-781ac7b6-1796-46e3-92b2-5a791e10791c
Content-Type: application/json

--- response: 503 in 35 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-781ac7b6-1796-46e3-92b2-5a791e10791c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_87120831-a109-47a3-baee-0623881d13b4/close","correlationId":"qa-781ac7b6-1796-46e3-92b2-5a791e10791c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-23aa50bd-9f82-4a1c-976e-285e68b27619

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23aa50bd-9f82-4a1c-976e-285e68b27619
Content-Type: application/json

--- request body ---
{"handle":"qa-0bf17a056e34","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-23aa50bd-9f82-4a1c-976e-285e68b27619
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8112b1f-5b6a-47bf-827c-1d7cf2b7e39c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bad538f6-5665-4952-9ffd-d791aec0d851

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bad538f6-5665-4952-9ffd-d791aec0d851
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bad538f6-5665-4952-9ffd-d791aec0d851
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
correlation: qa-af8c578b-51b7-47e9-9da3-5f0ce5aca0c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af8c578b-51b7-47e9-9da3-5f0ce5aca0c6
Content-Type: application/json

--- request body ---
{"handle":"qa-0bf17a056e34","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af8c578b-51b7-47e9-9da3-5f0ce5aca0c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af8c578b-51b7-47e9-9da3-5f0ce5aca0c6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81326355-ab1c-4e62-bb9b-a29e73e079af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81326355-ab1c-4e62-bb9b-a29e73e079af
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-81326355-ab1c-4e62-bb9b-a29e73e079af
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
correlation: qa-f34f58f5-dba9-4224-abf8-6fc580c73654

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f34f58f5-dba9-4224-abf8-6fc580c73654
Content-Type: application/json

--- request body ---
{"handle":"qa-ed035198a0db","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f34f58f5-dba9-4224-abf8-6fc580c73654
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f34f58f5-dba9-4224-abf8-6fc580c73654"}
```

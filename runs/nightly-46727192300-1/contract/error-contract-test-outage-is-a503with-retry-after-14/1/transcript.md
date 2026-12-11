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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-169bb09d-dde4-4818-976f-6ba9a69c39fc` |
| 2 | `POST /v1/accounts` | 201 | 54 | `qa-7b3b741e-0048-48fc-921c-53e454ee619c` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-5cf4080a-568b-4fee-b3d1-8426ecdaecbc` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-bd883c18-f109-43d5-a6ed-2a3c758cdf32` |
| 5 | `GET /v1/credits/ledger` | 503 | 18 | `qa-886e6cbb-f59d-4ef1-84bb-04f1d8c77d4f` |
| 6 | `POST /v1/auth/token` | 200 | 74 | `qa-63c3ad6d-c4fb-400b-bf26-7962008354db` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-01e8bfe4-3232-449e-9ae9-804c52749cd4` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-6a7470b4-58c4-44cf-bfe3-0a3c47a24d50` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-544b43f8-2677-48a9-bd82-3e6779320257` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-65e0e391-2214-4aa2-9727-42fd5b7e6a8d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-169bb09d-dde4-4818-976f-6ba9a69c39fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-169bb09d-dde4-4818-976f-6ba9a69c39fc
Content-Type: application/json

--- request body ---
{"handle":"qa-8679cb5b7169","displayName":"QA 8679cb5b7169","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-169bb09d-dde4-4818-976f-6ba9a69c39fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 358
RateLimit-Reset: 6
Location: /v1/accounts/qa-8679cb5b7169
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1eadb266-4358-4a7a-989b-03952b260259","handle":"qa-8679cb5b7169","displayName":"QA 8679cb5b7169","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.116126170Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7b3b741e-0048-48fc-921c-53e454ee619c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b3b741e-0048-48fc-921c-53e454ee619c
Content-Type: application/json

--- request body ---
{"handle":"qa-54c6dd8b8f47","displayName":"QA 54c6dd8b8f47","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b3b741e-0048-48fc-921c-53e454ee619c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 6
Location: /v1/accounts/qa-54c6dd8b8f47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_08ea4935-8d08-4f4e-90d5-c01480737fcf","handle":"qa-54c6dd8b8f47","displayName":"QA 54c6dd8b8f47","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.156610339Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5cf4080a-568b-4fee-b3d1-8426ecdaecbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cf4080a-568b-4fee-b3d1-8426ecdaecbc
Content-Type: application/json

--- request body ---
{"handle":"qa-8679cb5b7169","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cf4080a-568b-4fee-b3d1-8426ecdaecbc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1eadb266-4358-4a7a-989b-03952b260259"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bd883c18-f109-43d5-a6ed-2a3c758cdf32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd883c18-f109-43d5-a6ed-2a3c758cdf32
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-54c6dd8b8f47","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd883c18-f109-43d5-a6ed-2a3c758cdf32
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
Location: /v1/conversations/cnv_73645b17-50cb-4389-b6e8-476ebadef911
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_73645b17-50cb-4389-b6e8-476ebadef911","subject":"Error contract","status":"open","region":"eu","participants":["qa-8679cb5b7169","qa-54c6dd8b8f47"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.264397627Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-886e6cbb-f59d-4ef1-84bb-04f1d8c77d4f

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 91d8fb18-c471-42de-ae33-cf5551baffd5
X-Correlation-Id: qa-886e6cbb-f59d-4ef1-84bb-04f1d8c77d4f
Content-Type: application/json

--- response: 503 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-886e6cbb-f59d-4ef1-84bb-04f1d8c77d4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-886e6cbb-f59d-4ef1-84bb-04f1d8c77d4f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-63c3ad6d-c4fb-400b-bf26-7962008354db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63c3ad6d-c4fb-400b-bf26-7962008354db
Content-Type: application/json

--- request body ---
{"handle":"qa-54c6dd8b8f47","password":"****"}

--- response: 200 in 74 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-63c3ad6d-c4fb-400b-bf26-7962008354db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_08ea4935-8d08-4f4e-90d5-c01480737fcf"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01e8bfe4-3232-449e-9ae9-804c52749cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01e8bfe4-3232-449e-9ae9-804c52749cd4
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01e8bfe4-3232-449e-9ae9-804c52749cd4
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
correlation: qa-6a7470b4-58c4-44cf-bfe3-0a3c47a24d50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a7470b4-58c4-44cf-bfe3-0a3c47a24d50
Content-Type: application/json

--- request body ---
{"handle":"qa-54c6dd8b8f47","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6a7470b4-58c4-44cf-bfe3-0a3c47a24d50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6a7470b4-58c4-44cf-bfe3-0a3c47a24d50"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-544b43f8-2677-48a9-bd82-3e6779320257

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-544b43f8-2677-48a9-bd82-3e6779320257
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-544b43f8-2677-48a9-bd82-3e6779320257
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
correlation: qa-65e0e391-2214-4aa2-9727-42fd5b7e6a8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65e0e391-2214-4aa2-9727-42fd5b7e6a8d
Content-Type: application/json

--- request body ---
{"handle":"qa-8679cb5b7169","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-65e0e391-2214-4aa2-9727-42fd5b7e6a8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-65e0e391-2214-4aa2-9727-42fd5b7e6a8d"}
```

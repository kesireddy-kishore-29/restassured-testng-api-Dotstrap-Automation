# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-c27c8dfe-a4ca-4e13-bf6e-74b8b37d9d82` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-d9443a4e-6fa5-4f03-a210-eb450828d247` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-4aac52c1-fc90-4de0-a411-65de666f9824` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-fbf6d7e3-c8fd-4668-859b-49e582dcdce7` |
| 5 | `POST /v1/conversations` | 503 | 16 | `qa-7de3969b-5cde-46b0-b5cd-2ef802d37b48` |
| 6 | `POST /v1/auth/token` | 200 | 64 | `qa-584770b7-9d10-434e-a42a-a67bf35a386b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-fa67f64b-47c3-4d84-90a1-1c26b1486116` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-37dde3a7-bcec-4db7-8936-8d728ba29d05` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-9477d9da-caf3-4f2f-8789-bea81873cbbf` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-1d1e731c-43db-4d78-a598-c4941fe3a1af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c27c8dfe-a4ca-4e13-bf6e-74b8b37d9d82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c27c8dfe-a4ca-4e13-bf6e-74b8b37d9d82
Content-Type: application/json

--- request body ---
{"handle":"qa-7802ab3b0177","displayName":"QA 7802ab3b0177","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c27c8dfe-a4ca-4e13-bf6e-74b8b37d9d82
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
Location: /v1/accounts/qa-7802ab3b0177
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eb5183df-626b-4823-8425-b1533b8f9423","handle":"qa-7802ab3b0177","displayName":"QA 7802ab3b0177","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.492008958Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d9443a4e-6fa5-4f03-a210-eb450828d247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9443a4e-6fa5-4f03-a210-eb450828d247
Content-Type: application/json

--- request body ---
{"handle":"qa-ddae8a69a9c7","displayName":"QA ddae8a69a9c7","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9443a4e-6fa5-4f03-a210-eb450828d247
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 8
Location: /v1/accounts/qa-ddae8a69a9c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1ea590c-08b9-4702-9310-6ea28495e37e","handle":"qa-ddae8a69a9c7","displayName":"QA ddae8a69a9c7","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.542647102Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4aac52c1-fc90-4de0-a411-65de666f9824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4aac52c1-fc90-4de0-a411-65de666f9824
Content-Type: application/json

--- request body ---
{"handle":"qa-7802ab3b0177","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-4aac52c1-fc90-4de0-a411-65de666f9824
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eb5183df-626b-4823-8425-b1533b8f9423"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fbf6d7e3-c8fd-4668-859b-49e582dcdce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbf6d7e3-c8fd-4668-859b-49e582dcdce7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ddae8a69a9c7","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbf6d7e3-c8fd-4668-859b-49e582dcdce7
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
Location: /v1/conversations/cnv_77abf108-8796-43b5-8298-57381bac8d9a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_77abf108-8796-43b5-8298-57381bac8d9a","subject":"Error contract","status":"open","region":"eu","participants":["qa-7802ab3b0177","qa-ddae8a69a9c7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.608468866Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7de3969b-5cde-46b0-b5cd-2ef802d37b48

--- request headers ---
Accept: application/json
X-Fault-Key: d2dac3a1-af9f-4844-bdf4-7127b077938f
X-Fault: unavailable-once
X-Correlation-Id: qa-7de3969b-5cde-46b0-b5cd-2ef802d37b48
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7802ab3b0177","subject":"Probe","message":"Hi"}

--- response: 503 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7de3969b-5cde-46b0-b5cd-2ef802d37b48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-7de3969b-5cde-46b0-b5cd-2ef802d37b48"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-584770b7-9d10-434e-a42a-a67bf35a386b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584770b7-9d10-434e-a42a-a67bf35a386b
Content-Type: application/json

--- request body ---
{"handle":"qa-ddae8a69a9c7","password":"****"}

--- response: 200 in 64 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-584770b7-9d10-434e-a42a-a67bf35a386b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 442
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1ea590c-08b9-4702-9310-6ea28495e37e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa67f64b-47c3-4d84-90a1-1c26b1486116

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa67f64b-47c3-4d84-90a1-1c26b1486116
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa67f64b-47c3-4d84-90a1-1c26b1486116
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
correlation: qa-37dde3a7-bcec-4db7-8936-8d728ba29d05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37dde3a7-bcec-4db7-8936-8d728ba29d05
Content-Type: application/json

--- request body ---
{"handle":"qa-ddae8a69a9c7","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37dde3a7-bcec-4db7-8936-8d728ba29d05
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37dde3a7-bcec-4db7-8936-8d728ba29d05"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9477d9da-caf3-4f2f-8789-bea81873cbbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9477d9da-caf3-4f2f-8789-bea81873cbbf
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9477d9da-caf3-4f2f-8789-bea81873cbbf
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
correlation: qa-1d1e731c-43db-4d78-a598-c4941fe3a1af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d1e731c-43db-4d78-a598-c4941fe3a1af
Content-Type: application/json

--- request body ---
{"handle":"qa-7802ab3b0177","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d1e731c-43db-4d78-a598-c4941fe3a1af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1d1e731c-43db-4d78-a598-c4941fe3a1af"}
```

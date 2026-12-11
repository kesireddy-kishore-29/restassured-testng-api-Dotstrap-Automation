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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-12e674e7-d685-4f09-a707-30e469b2b02f` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-70b8f571-426d-4208-b05a-c9b777891a53` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-b2f00e3f-5177-419c-91fb-f28f1ce1c9b4` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-359b465b-6fc5-43a2-aadb-ca1d9f2f6549` |
| 5 | `POST /v1/conversations` | 503 | 24 | `qa-b080bc0b-cc6e-4c7e-8066-f0b3c5fd2562` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-fa86b75c-9f66-4c14-8b25-bcbd4d487355` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-5d22c1b4-43a6-4397-b3bf-ca5f34b72143` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-c69fc241-94a0-4deb-8da5-7360660f72e6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-c676964f-f1bb-4a3c-9635-1e814abc3cbe` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-f875e142-20a2-4156-b403-f5252aff38cd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-12e674e7-d685-4f09-a707-30e469b2b02f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12e674e7-d685-4f09-a707-30e469b2b02f
Content-Type: application/json

--- request body ---
{"handle":"qa-d587a5e49d35","displayName":"QA d587a5e49d35","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-12e674e7-d685-4f09-a707-30e469b2b02f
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
Location: /v1/accounts/qa-d587a5e49d35
X-Served-Region: eu
Content-Length: 181

{"id":"acc_eab6125a-d737-4cec-9cf7-4d44c57dd0bb","handle":"qa-d587a5e49d35","displayName":"QA d587a5e49d35","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.397938322Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-70b8f571-426d-4208-b05a-c9b777891a53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70b8f571-426d-4208-b05a-c9b777891a53
Content-Type: application/json

--- request body ---
{"handle":"qa-b7dc4e7ce14b","displayName":"QA b7dc4e7ce14b","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-70b8f571-426d-4208-b05a-c9b777891a53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 8
Location: /v1/accounts/qa-b7dc4e7ce14b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f45e2cf4-de64-4f46-95bb-63317518e926","handle":"qa-b7dc4e7ce14b","displayName":"QA b7dc4e7ce14b","region":"eu","role":"user","createdAt":"2026-12-06T10:33:02.424586038Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b2f00e3f-5177-419c-91fb-f28f1ce1c9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2f00e3f-5177-419c-91fb-f28f1ce1c9b4
Content-Type: application/json

--- request body ---
{"handle":"qa-d587a5e49d35","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2f00e3f-5177-419c-91fb-f28f1ce1c9b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_eab6125a-d737-4cec-9cf7-4d44c57dd0bb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-359b465b-6fc5-43a2-aadb-ca1d9f2f6549

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-359b465b-6fc5-43a2-aadb-ca1d9f2f6549
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b7dc4e7ce14b","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-359b465b-6fc5-43a2-aadb-ca1d9f2f6549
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
Location: /v1/conversations/cnv_c8975ea1-b928-4b17-aa45-034bb04e33ba
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8975ea1-b928-4b17-aa45-034bb04e33ba","subject":"Error contract","status":"open","region":"eu","participants":["qa-d587a5e49d35","qa-b7dc4e7ce14b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:02.486432007Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b080bc0b-cc6e-4c7e-8066-f0b3c5fd2562

--- request headers ---
Accept: application/json
X-Fault-Key: 66e92be2-a7ac-45f9-8bd6-dd0d393dcf5e
X-Fault: unavailable-once
X-Correlation-Id: qa-b080bc0b-cc6e-4c7e-8066-f0b3c5fd2562
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d587a5e49d35","subject":"Probe","message":"Hi"}

--- response: 503 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b080bc0b-cc6e-4c7e-8066-f0b3c5fd2562
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-b080bc0b-cc6e-4c7e-8066-f0b3c5fd2562"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fa86b75c-9f66-4c14-8b25-bcbd4d487355

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa86b75c-9f66-4c14-8b25-bcbd4d487355
Content-Type: application/json

--- request body ---
{"handle":"qa-b7dc4e7ce14b","password":"****"}

--- response: 200 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa86b75c-9f66-4c14-8b25-bcbd4d487355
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f45e2cf4-de64-4f46-95bb-63317518e926"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5d22c1b4-43a6-4397-b3bf-ca5f34b72143

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d22c1b4-43a6-4397-b3bf-ca5f34b72143
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5d22c1b4-43a6-4397-b3bf-ca5f34b72143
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
correlation: qa-c69fc241-94a0-4deb-8da5-7360660f72e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c69fc241-94a0-4deb-8da5-7360660f72e6
Content-Type: application/json

--- request body ---
{"handle":"qa-b7dc4e7ce14b","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c69fc241-94a0-4deb-8da5-7360660f72e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 420
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c69fc241-94a0-4deb-8da5-7360660f72e6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c676964f-f1bb-4a3c-9635-1e814abc3cbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c676964f-f1bb-4a3c-9635-1e814abc3cbe
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c676964f-f1bb-4a3c-9635-1e814abc3cbe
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
correlation: qa-f875e142-20a2-4156-b403-f5252aff38cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f875e142-20a2-4156-b403-f5252aff38cd
Content-Type: application/json

--- request body ---
{"handle":"qa-d587a5e49d35","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f875e142-20a2-4156-b403-f5252aff38cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f875e142-20a2-4156-b403-f5252aff38cd"}
```

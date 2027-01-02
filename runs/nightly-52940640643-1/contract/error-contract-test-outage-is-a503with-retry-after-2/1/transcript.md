# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 588 | `qa-63e95ac5-1705-4886-96c0-dcc1503157fa` |
| 2 | `POST /v1/accounts` | 201 | 46 | `qa-51471144-896b-469a-ba88-7b534543b160` |
| 3 | `POST /v1/auth/token` | 200 | 104 | `qa-1d75a1cd-185e-4b2c-a400-2b3ab4f60c3b` |
| 4 | `POST /v1/conversations` | 201 | 94 | `qa-7df1b7ea-c1d2-4f74-baa1-2cb24f06c637` |
| 5 | `GET /v1/accounts/me` | 503 | 44 | `qa-c1858e8e-a5a2-4f08-9c33-0800ce26f802` |
| 6 | `POST /v1/auth/token` | 200 | 56 | `qa-754f10f4-b1da-4256-a996-1140d610d894` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-8dad5ca4-e17b-417e-b3f6-438424a72e2b` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-3c1ed929-640b-4132-8ca2-7c62ada85f25` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-7ed8728b-9dae-4bd1-b35e-865fccc1ecdb` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-0830b31b-6949-4887-a5eb-8cd7f165f31f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63e95ac5-1705-4886-96c0-dcc1503157fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63e95ac5-1705-4886-96c0-dcc1503157fa
Content-Type: application/json

--- request body ---
{"handle":"qa-0d621cf2ec31","displayName":"QA 0d621cf2ec31","password":"****","region":"eu"}

--- response: 201 in 588 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-63e95ac5-1705-4886-96c0-dcc1503157fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-0d621cf2ec31
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1519f4b2-cd57-497e-9dc4-1714392fd3ad","handle":"qa-0d621cf2ec31","displayName":"QA 0d621cf2ec31","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.581195567Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-51471144-896b-469a-ba88-7b534543b160

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51471144-896b-469a-ba88-7b534543b160
Content-Type: application/json

--- request body ---
{"handle":"qa-0cdf483a41ca","displayName":"QA 0cdf483a41ca","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-51471144-896b-469a-ba88-7b534543b160
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-0cdf483a41ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_255a3c8f-f9e6-4533-9e47-5923fafcdd2d","handle":"qa-0cdf483a41ca","displayName":"QA 0cdf483a41ca","region":"eu","role":"user","createdAt":"2026-12-31T09:35:23.999761774Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1d75a1cd-185e-4b2c-a400-2b3ab4f60c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d75a1cd-185e-4b2c-a400-2b3ab4f60c3b
Content-Type: application/json

--- request body ---
{"handle":"qa-0d621cf2ec31","password":"****"}

--- response: 200 in 104 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d75a1cd-185e-4b2c-a400-2b3ab4f60c3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1519f4b2-cd57-497e-9dc4-1714392fd3ad"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7df1b7ea-c1d2-4f74-baa1-2cb24f06c637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7df1b7ea-c1d2-4f74-baa1-2cb24f06c637
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0cdf483a41ca","subject":"Error contract","message":"Hi"}

--- response: 201 in 94 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7df1b7ea-c1d2-4f74-baa1-2cb24f06c637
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
Location: /v1/conversations/cnv_98809498-ad2c-40f7-95bc-111a00614f88
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_98809498-ad2c-40f7-95bc-111a00614f88","subject":"Error contract","status":"open","region":"eu","participants":["qa-0d621cf2ec31","qa-0cdf483a41ca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:24.322562105Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-c1858e8e-a5a2-4f08-9c33-0800ce26f802

--- request headers ---
Accept: application/json
X-Fault-Key: d2e2ea8f-a434-48d3-9ece-11029f42ea6a
X-Fault: unavailable-once
X-Correlation-Id: qa-c1858e8e-a5a2-4f08-9c33-0800ce26f802
Content-Type: application/json

--- response: 503 in 44 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1858e8e-a5a2-4f08-9c33-0800ce26f802
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-c1858e8e-a5a2-4f08-9c33-0800ce26f802"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-754f10f4-b1da-4256-a996-1140d610d894

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-754f10f4-b1da-4256-a996-1140d610d894
Content-Type: application/json

--- request body ---
{"handle":"qa-0cdf483a41ca","password":"****"}

--- response: 200 in 56 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-754f10f4-b1da-4256-a996-1140d610d894
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_255a3c8f-f9e6-4533-9e47-5923fafcdd2d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8dad5ca4-e17b-417e-b3f6-438424a72e2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dad5ca4-e17b-417e-b3f6-438424a72e2b
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8dad5ca4-e17b-417e-b3f6-438424a72e2b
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
correlation: qa-3c1ed929-640b-4132-8ca2-7c62ada85f25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c1ed929-640b-4132-8ca2-7c62ada85f25
Content-Type: application/json

--- request body ---
{"handle":"qa-0cdf483a41ca","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c1ed929-640b-4132-8ca2-7c62ada85f25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 532
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c1ed929-640b-4132-8ca2-7c62ada85f25"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ed8728b-9dae-4bd1-b35e-865fccc1ecdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ed8728b-9dae-4bd1-b35e-865fccc1ecdb
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ed8728b-9dae-4bd1-b35e-865fccc1ecdb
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
correlation: qa-0830b31b-6949-4887-a5eb-8cd7f165f31f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0830b31b-6949-4887-a5eb-8cd7f165f31f
Content-Type: application/json

--- request body ---
{"handle":"qa-0d621cf2ec31","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0830b31b-6949-4887-a5eb-8cd7f165f31f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0830b31b-6949-4887-a5eb-8cd7f165f31f"}
```

# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 72 | `qa-d6b241d2-4815-47d4-a50e-ea66ed6dcd91` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-16c6b67a-0453-4b14-8c16-1b76296f43fa` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-c0db7f54-3540-4c04-ac4e-9207d71960b0` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-9c5dc54e-c956-4e39-8e6f-73de11e39c26` |
| 5 | `POST /v1/auth/token` | 503 | 19 | `qa-d520026a-f352-453d-b1e7-a239b7bcaacc` |
| 6 | `POST /v1/auth/token` | 200 | 59 | `qa-e480bdda-abe5-48ca-aea6-9bf54bbfc95b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-2278805c-3a8a-4f38-99f9-50c619f1910e` |
| 8 | `POST /v1/auth/token` | 401 | 38 | `qa-a8309eaa-016b-427a-9531-40021f6311fd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 50 | `qa-d70d6d3a-aa1f-4943-9892-ce6f4fbbd8b6` |
| 10 | `POST /v1/auth/token` | 401 | 25 | `qa-597f0844-19bb-48fa-86f3-2e0b3dd83fda` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d6b241d2-4815-47d4-a50e-ea66ed6dcd91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6b241d2-4815-47d4-a50e-ea66ed6dcd91
Content-Type: application/json

--- request body ---
{"handle":"qa-e6720636b44f","displayName":"QA e6720636b44f","password":"****","region":"eu"}

--- response: 201 in 72 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6b241d2-4815-47d4-a50e-ea66ed6dcd91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-e6720636b44f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e80687e-01e0-4229-addc-6c88b36d3a3d","handle":"qa-e6720636b44f","displayName":"QA e6720636b44f","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.665655244Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-16c6b67a-0453-4b14-8c16-1b76296f43fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16c6b67a-0453-4b14-8c16-1b76296f43fa
Content-Type: application/json

--- request body ---
{"handle":"qa-1da0b694ece1","displayName":"QA 1da0b694ece1","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-16c6b67a-0453-4b14-8c16-1b76296f43fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Location: /v1/accounts/qa-1da0b694ece1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_768ec8c5-3236-45a3-abbc-9a36ecd2c06a","handle":"qa-1da0b694ece1","displayName":"QA 1da0b694ece1","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.762586950Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c0db7f54-3540-4c04-ac4e-9207d71960b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0db7f54-3540-4c04-ac4e-9207d71960b0
Content-Type: application/json

--- request body ---
{"handle":"qa-e6720636b44f","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0db7f54-3540-4c04-ac4e-9207d71960b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e80687e-01e0-4229-addc-6c88b36d3a3d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9c5dc54e-c956-4e39-8e6f-73de11e39c26

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c5dc54e-c956-4e39-8e6f-73de11e39c26
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1da0b694ece1","subject":"Error contract","message":"Hi"}

--- response: 201 in 52 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c5dc54e-c956-4e39-8e6f-73de11e39c26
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
Location: /v1/conversations/cnv_4716643a-2591-47d1-a90b-3d716b3d1405
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4716643a-2591-47d1-a90b-3d716b3d1405","subject":"Error contract","status":"open","region":"eu","participants":["qa-e6720636b44f","qa-1da0b694ece1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.905200491Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d520026a-f352-453d-b1e7-a239b7bcaacc

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d529f55d-8d47-4860-8441-1d56afbc2bd3
X-Correlation-Id: qa-d520026a-f352-453d-b1e7-a239b7bcaacc
Content-Type: application/json

--- request body ---
{"handle":"qa-e6720636b44f","password":"****"}

--- response: 503 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d520026a-f352-453d-b1e7-a239b7bcaacc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-d520026a-f352-453d-b1e7-a239b7bcaacc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e480bdda-abe5-48ca-aea6-9bf54bbfc95b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e480bdda-abe5-48ca-aea6-9bf54bbfc95b
Content-Type: application/json

--- request body ---
{"handle":"qa-1da0b694ece1","password":"****"}

--- response: 200 in 59 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e480bdda-abe5-48ca-aea6-9bf54bbfc95b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_768ec8c5-3236-45a3-abbc-9a36ecd2c06a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2278805c-3a8a-4f38-99f9-50c619f1910e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2278805c-3a8a-4f38-99f9-50c619f1910e
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2278805c-3a8a-4f38-99f9-50c619f1910e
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
correlation: qa-a8309eaa-016b-427a-9531-40021f6311fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8309eaa-016b-427a-9531-40021f6311fd
Content-Type: application/json

--- request body ---
{"handle":"qa-1da0b694ece1","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8309eaa-016b-427a-9531-40021f6311fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a8309eaa-016b-427a-9531-40021f6311fd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d70d6d3a-aa1f-4943-9892-ce6f4fbbd8b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d70d6d3a-aa1f-4943-9892-ce6f4fbbd8b6
Content-Type: application/json

--- response: 204 in 50 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d70d6d3a-aa1f-4943-9892-ce6f4fbbd8b6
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
correlation: qa-597f0844-19bb-48fa-86f3-2e0b3dd83fda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-597f0844-19bb-48fa-86f3-2e0b3dd83fda
Content-Type: application/json

--- request body ---
{"handle":"qa-e6720636b44f","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-597f0844-19bb-48fa-86f3-2e0b3dd83fda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-597f0844-19bb-48fa-86f3-2e0b3dd83fda"}
```

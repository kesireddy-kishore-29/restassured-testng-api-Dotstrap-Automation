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
| 1 | `POST /v1/accounts` | 201 | 65 | `qa-0538b85e-8bd4-4343-a512-380a10fb9484` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-ed1dd8ac-622b-45db-9587-0ef8c132835f` |
| 3 | `POST /v1/auth/token` | 200 | 53 | `qa-5ed690d2-5aa6-4d6f-be59-d4ccd18b9db3` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-d5c0d02c-ba96-4a6d-b753-0b65215bee3b` |
| 5 | `POST /v1/auth/token` | 503 | 38 | `qa-b0ce2228-60fb-4eea-b236-0c6915dc60d2` |
| 6 | `POST /v1/auth/token` | 200 | 51 | `qa-e0e3b0ed-5f0a-43ad-8ac4-2fa621e39997` |
| 7 | `DELETE /v1/accounts/me` | 204 | 52 | `qa-585f89f2-d81a-45ef-8b2e-682c10b3a2f9` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-91e88ace-8286-4802-bb90-eb346d7b4b23` |
| 9 | `DELETE /v1/accounts/me` | 204 | 55 | `qa-3483f8b3-0950-417d-aef6-1644b72b19a2` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-c4f2ec77-df30-4658-be76-06b15d884500` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0538b85e-8bd4-4343-a512-380a10fb9484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0538b85e-8bd4-4343-a512-380a10fb9484
Content-Type: application/json

--- request body ---
{"handle":"qa-f07f3c83f310","displayName":"QA f07f3c83f310","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-0538b85e-8bd4-4343-a512-380a10fb9484
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-f07f3c83f310
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13bba792-70c6-4d71-b64e-407d62814423","handle":"qa-f07f3c83f310","displayName":"QA f07f3c83f310","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.895372745Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ed1dd8ac-622b-45db-9587-0ef8c132835f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed1dd8ac-622b-45db-9587-0ef8c132835f
Content-Type: application/json

--- request body ---
{"handle":"qa-88d541b552c5","displayName":"QA 88d541b552c5","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed1dd8ac-622b-45db-9587-0ef8c132835f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Location: /v1/accounts/qa-88d541b552c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0b2d587-0ebc-4f68-ad73-946f027606ae","handle":"qa-88d541b552c5","displayName":"QA 88d541b552c5","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.936974701Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5ed690d2-5aa6-4d6f-be59-d4ccd18b9db3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ed690d2-5aa6-4d6f-be59-d4ccd18b9db3
Content-Type: application/json

--- request body ---
{"handle":"qa-f07f3c83f310","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ed690d2-5aa6-4d6f-be59-d4ccd18b9db3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13bba792-70c6-4d71-b64e-407d62814423"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d5c0d02c-ba96-4a6d-b753-0b65215bee3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5c0d02c-ba96-4a6d-b753-0b65215bee3b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-88d541b552c5","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5c0d02c-ba96-4a6d-b753-0b65215bee3b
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
Location: /v1/conversations/cnv_22741e4d-27b3-4880-8648-d3c14289e796
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_22741e4d-27b3-4880-8648-d3c14289e796","subject":"Error contract","status":"open","region":"eu","participants":["qa-f07f3c83f310","qa-88d541b552c5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.044894544Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b0ce2228-60fb-4eea-b236-0c6915dc60d2

--- request headers ---
Accept: application/json
X-Fault-Key: 621a1405-7a9d-463e-a449-f6073efdad5d
X-Fault: unavailable-once
X-Correlation-Id: qa-b0ce2228-60fb-4eea-b236-0c6915dc60d2
Content-Type: application/json

--- request body ---
{"handle":"qa-f07f3c83f310","password":"****"}

--- response: 503 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0ce2228-60fb-4eea-b236-0c6915dc60d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-b0ce2228-60fb-4eea-b236-0c6915dc60d2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e0e3b0ed-5f0a-43ad-8ac4-2fa621e39997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0e3b0ed-5f0a-43ad-8ac4-2fa621e39997
Content-Type: application/json

--- request body ---
{"handle":"qa-88d541b552c5","password":"****"}

--- response: 200 in 51 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0e3b0ed-5f0a-43ad-8ac4-2fa621e39997
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0b2d587-0ebc-4f68-ad73-946f027606ae"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-585f89f2-d81a-45ef-8b2e-682c10b3a2f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-585f89f2-d81a-45ef-8b2e-682c10b3a2f9
Content-Type: application/json

--- response: 204 in 52 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-585f89f2-d81a-45ef-8b2e-682c10b3a2f9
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
correlation: qa-91e88ace-8286-4802-bb90-eb346d7b4b23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91e88ace-8286-4802-bb90-eb346d7b4b23
Content-Type: application/json

--- request body ---
{"handle":"qa-88d541b552c5","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91e88ace-8286-4802-bb90-eb346d7b4b23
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91e88ace-8286-4802-bb90-eb346d7b4b23"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3483f8b3-0950-417d-aef6-1644b72b19a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3483f8b3-0950-417d-aef6-1644b72b19a2
Content-Type: application/json

--- response: 204 in 55 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3483f8b3-0950-417d-aef6-1644b72b19a2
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
correlation: qa-c4f2ec77-df30-4658-be76-06b15d884500

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4f2ec77-df30-4658-be76-06b15d884500
Content-Type: application/json

--- request body ---
{"handle":"qa-f07f3c83f310","password":"****"}

--- response: 401 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4f2ec77-df30-4658-be76-06b15d884500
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c4f2ec77-df30-4658-be76-06b15d884500"}
```

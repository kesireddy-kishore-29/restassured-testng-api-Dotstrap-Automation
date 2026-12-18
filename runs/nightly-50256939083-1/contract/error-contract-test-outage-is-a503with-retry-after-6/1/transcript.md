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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-cd191aa2-db36-4adf-b671-dcaab356400c` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-193edfe8-6783-4abc-bc73-1674fe17dc5d` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-3cd470d1-5d00-465d-8a8c-9ba8d156e7c4` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-bb3b9a7e-cba0-4442-9e57-d607edabdaa6` |
| 5 | `POST /v1/conversations` | 503 | 17 | `qa-3d66454f-830d-4c44-9534-a9d0a1ff8f2e` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-ff75a765-15e3-422a-8396-f1fa75b1838b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-8aaf03b7-10ce-471e-9edf-b97ec6319f99` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-2f416fc1-01fd-4f41-8b96-6895a816fd50` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-d1c15ebd-53de-42e7-a368-a1d6fab5becf` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-eaedb8f1-b7d3-45f7-8000-3829eb6a2881` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd191aa2-db36-4adf-b671-dcaab356400c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd191aa2-db36-4adf-b671-dcaab356400c
Content-Type: application/json

--- request body ---
{"handle":"qa-f0cedee28dc8","displayName":"QA f0cedee28dc8","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd191aa2-db36-4adf-b671-dcaab356400c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 9
Location: /v1/accounts/qa-f0cedee28dc8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2a6754d6-89f4-4eaf-bac3-3360ea6fb9c4","handle":"qa-f0cedee28dc8","displayName":"QA f0cedee28dc8","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.646786760Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-193edfe8-6783-4abc-bc73-1674fe17dc5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-193edfe8-6783-4abc-bc73-1674fe17dc5d
Content-Type: application/json

--- request body ---
{"handle":"qa-d10342c22d16","displayName":"QA d10342c22d16","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-193edfe8-6783-4abc-bc73-1674fe17dc5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 9
Location: /v1/accounts/qa-d10342c22d16
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b5e70ec-786a-49b8-9949-b4c1140fe579","handle":"qa-d10342c22d16","displayName":"QA d10342c22d16","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.705295139Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3cd470d1-5d00-465d-8a8c-9ba8d156e7c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cd470d1-5d00-465d-8a8c-9ba8d156e7c4
Content-Type: application/json

--- request body ---
{"handle":"qa-f0cedee28dc8","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cd470d1-5d00-465d-8a8c-9ba8d156e7c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2a6754d6-89f4-4eaf-bac3-3360ea6fb9c4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bb3b9a7e-cba0-4442-9e57-d607edabdaa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb3b9a7e-cba0-4442-9e57-d607edabdaa6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d10342c22d16","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb3b9a7e-cba0-4442-9e57-d607edabdaa6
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
Location: /v1/conversations/cnv_2f1c41d9-86cc-493e-b1dc-7c6c11cff525
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2f1c41d9-86cc-493e-b1dc-7c6c11cff525","subject":"Error contract","status":"open","region":"eu","participants":["qa-f0cedee28dc8","qa-d10342c22d16"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.772192056Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3d66454f-830d-4c44-9534-a9d0a1ff8f2e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: aa8889a2-365f-4018-aea5-6b635991b3c5
X-Correlation-Id: qa-3d66454f-830d-4c44-9534-a9d0a1ff8f2e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f0cedee28dc8","subject":"Probe","message":"Hi"}

--- response: 503 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d66454f-830d-4c44-9534-a9d0a1ff8f2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-3d66454f-830d-4c44-9534-a9d0a1ff8f2e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ff75a765-15e3-422a-8396-f1fa75b1838b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff75a765-15e3-422a-8396-f1fa75b1838b
Content-Type: application/json

--- request body ---
{"handle":"qa-d10342c22d16","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff75a765-15e3-422a-8396-f1fa75b1838b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b5e70ec-786a-49b8-9949-b4c1140fe579"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8aaf03b7-10ce-471e-9edf-b97ec6319f99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aaf03b7-10ce-471e-9edf-b97ec6319f99
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8aaf03b7-10ce-471e-9edf-b97ec6319f99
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
correlation: qa-2f416fc1-01fd-4f41-8b96-6895a816fd50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f416fc1-01fd-4f41-8b96-6895a816fd50
Content-Type: application/json

--- request body ---
{"handle":"qa-d10342c22d16","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f416fc1-01fd-4f41-8b96-6895a816fd50
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f416fc1-01fd-4f41-8b96-6895a816fd50"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1c15ebd-53de-42e7-a368-a1d6fab5becf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1c15ebd-53de-42e7-a368-a1d6fab5becf
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1c15ebd-53de-42e7-a368-a1d6fab5becf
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
correlation: qa-eaedb8f1-b7d3-45f7-8000-3829eb6a2881

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaedb8f1-b7d3-45f7-8000-3829eb6a2881
Content-Type: application/json

--- request body ---
{"handle":"qa-f0cedee28dc8","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eaedb8f1-b7d3-45f7-8000-3829eb6a2881
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eaedb8f1-b7d3-45f7-8000-3829eb6a2881"}
```

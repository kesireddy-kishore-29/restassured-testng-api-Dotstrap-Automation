# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-27e5bec6-8050-4654-93b0-9d79788b83c8` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-f97dc348-6bdc-40e6-8225-0b5c92503713` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-e0922817-ae40-4a2b-adaa-956cee7b4357` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-15bd58d5-1d4e-4c4f-af8d-0e7e2476e25d` |
| 5 | `GET /v1/conversations` | 503 | 48 | `qa-36e6f4c9-7bd8-489f-a6dd-18ad3cbe5463` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-189b5312-242b-4482-8147-4f2cc6dfcb98` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-453e5354-d716-4d08-9b51-d506bfc66052` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-30e96c38-357e-4f9b-ae1d-4ea1ecda1976` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-da913e89-bac3-4199-9c0d-83be3759b3ca` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-c54f249f-338f-4fa7-bf75-4e4592d74ce7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-27e5bec6-8050-4654-93b0-9d79788b83c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27e5bec6-8050-4654-93b0-9d79788b83c8
Content-Type: application/json

--- request body ---
{"handle":"qa-3af10e3435f6","displayName":"QA 3af10e3435f6","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-27e5bec6-8050-4654-93b0-9d79788b83c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 9
Location: /v1/accounts/qa-3af10e3435f6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_35d38a82-c492-4c3a-b789-3e54d7b84bb4","handle":"qa-3af10e3435f6","displayName":"QA 3af10e3435f6","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.742682885Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f97dc348-6bdc-40e6-8225-0b5c92503713

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f97dc348-6bdc-40e6-8225-0b5c92503713
Content-Type: application/json

--- request body ---
{"handle":"qa-1556b05387db","displayName":"QA 1556b05387db","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f97dc348-6bdc-40e6-8225-0b5c92503713
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 9
Location: /v1/accounts/qa-1556b05387db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c5345f76-c2f8-4d58-933c-3a3cda341196","handle":"qa-1556b05387db","displayName":"QA 1556b05387db","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.784996037Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e0922817-ae40-4a2b-adaa-956cee7b4357

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0922817-ae40-4a2b-adaa-956cee7b4357
Content-Type: application/json

--- request body ---
{"handle":"qa-3af10e3435f6","password":"****"}

--- response: 200 in 44 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0922817-ae40-4a2b-adaa-956cee7b4357
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_35d38a82-c492-4c3a-b789-3e54d7b84bb4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-15bd58d5-1d4e-4c4f-af8d-0e7e2476e25d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15bd58d5-1d4e-4c4f-af8d-0e7e2476e25d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1556b05387db","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-15bd58d5-1d4e-4c4f-af8d-0e7e2476e25d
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
Location: /v1/conversations/cnv_c8a806f3-f669-4a42-822b-68ff1663d0d4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c8a806f3-f669-4a42-822b-68ff1663d0d4","subject":"Error contract","status":"open","region":"eu","participants":["qa-3af10e3435f6","qa-1556b05387db"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:24.904106896Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-36e6f4c9-7bd8-489f-a6dd-18ad3cbe5463

--- request headers ---
Accept: application/json
X-Fault-Key: c87c6f02-a562-4fc0-ba66-2ed0a57d183a
X-Fault: unavailable-once
X-Correlation-Id: qa-36e6f4c9-7bd8-489f-a6dd-18ad3cbe5463
Content-Type: application/json

--- response: 503 in 48 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36e6f4c9-7bd8-489f-a6dd-18ad3cbe5463
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-36e6f4c9-7bd8-489f-a6dd-18ad3cbe5463"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-189b5312-242b-4482-8147-4f2cc6dfcb98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-189b5312-242b-4482-8147-4f2cc6dfcb98
Content-Type: application/json

--- request body ---
{"handle":"qa-1556b05387db","password":"****"}

--- response: 200 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-189b5312-242b-4482-8147-4f2cc6dfcb98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c5345f76-c2f8-4d58-933c-3a3cda341196"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-453e5354-d716-4d08-9b51-d506bfc66052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-453e5354-d716-4d08-9b51-d506bfc66052
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-453e5354-d716-4d08-9b51-d506bfc66052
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
correlation: qa-30e96c38-357e-4f9b-ae1d-4ea1ecda1976

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30e96c38-357e-4f9b-ae1d-4ea1ecda1976
Content-Type: application/json

--- request body ---
{"handle":"qa-1556b05387db","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30e96c38-357e-4f9b-ae1d-4ea1ecda1976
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30e96c38-357e-4f9b-ae1d-4ea1ecda1976"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da913e89-bac3-4199-9c0d-83be3759b3ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da913e89-bac3-4199-9c0d-83be3759b3ca
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da913e89-bac3-4199-9c0d-83be3759b3ca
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
correlation: qa-c54f249f-338f-4fa7-bf75-4e4592d74ce7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c54f249f-338f-4fa7-bf75-4e4592d74ce7
Content-Type: application/json

--- request body ---
{"handle":"qa-3af10e3435f6","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c54f249f-338f-4fa7-bf75-4e4592d74ce7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 443
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c54f249f-338f-4fa7-bf75-4e4592d74ce7"}
```

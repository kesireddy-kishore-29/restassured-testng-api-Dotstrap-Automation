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
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-2a18f37c-8097-4e09-a8d5-2e074d393bbe` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-6753ca3c-23a3-4d17-b2fc-0fbc162197f9` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-dc6ccf8f-f429-4c28-aa84-1dcdc84afd47` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-7236e788-c8bd-427f-b8d0-156c548edc63` |
| 5 | `GET /v1/conversations/{id}` | 503 | 19 | `qa-efb20866-42b4-4162-8355-83e4d0f14b81` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-c8b1f4a9-1d1a-480e-9a44-0613a33bff56` |
| 7 | `DELETE /v1/accounts/me` | 204 | 47 | `qa-29159702-8417-490c-b474-97dcc5d3d362` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-2720fc40-2521-4199-b166-9891a90d0f31` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-75cd4a23-967c-4cf9-98eb-316534ebd2b3` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-138853cb-5e52-4832-8d65-921f595c633c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2a18f37c-8097-4e09-a8d5-2e074d393bbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a18f37c-8097-4e09-a8d5-2e074d393bbe
Content-Type: application/json

--- request body ---
{"handle":"qa-51cfa72a47ca","displayName":"QA 51cfa72a47ca","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a18f37c-8097-4e09-a8d5-2e074d393bbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Location: /v1/accounts/qa-51cfa72a47ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b9a1965-f039-4a9a-8cca-5c4e5f44bae6","handle":"qa-51cfa72a47ca","displayName":"QA 51cfa72a47ca","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.868526155Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6753ca3c-23a3-4d17-b2fc-0fbc162197f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6753ca3c-23a3-4d17-b2fc-0fbc162197f9
Content-Type: application/json

--- request body ---
{"handle":"qa-e061c5e6afe7","displayName":"QA e061c5e6afe7","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6753ca3c-23a3-4d17-b2fc-0fbc162197f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Location: /v1/accounts/qa-e061c5e6afe7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6452eac-a6b6-481d-8408-8062b190db28","handle":"qa-e061c5e6afe7","displayName":"QA e061c5e6afe7","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.930988632Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dc6ccf8f-f429-4c28-aa84-1dcdc84afd47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc6ccf8f-f429-4c28-aa84-1dcdc84afd47
Content-Type: application/json

--- request body ---
{"handle":"qa-51cfa72a47ca","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc6ccf8f-f429-4c28-aa84-1dcdc84afd47
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b9a1965-f039-4a9a-8cca-5c4e5f44bae6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7236e788-c8bd-427f-b8d0-156c548edc63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7236e788-c8bd-427f-b8d0-156c548edc63
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e061c5e6afe7","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7236e788-c8bd-427f-b8d0-156c548edc63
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
Location: /v1/conversations/cnv_271c8098-62eb-4984-91e6-35695b390733
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_271c8098-62eb-4984-91e6-35695b390733","subject":"Error contract","status":"open","region":"eu","participants":["qa-51cfa72a47ca","qa-e061c5e6afe7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.026277791Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_271c8098-62eb-4984-91e6-35695b390733
correlation: qa-efb20866-42b4-4162-8355-83e4d0f14b81

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f4d7a4d3-b80f-4d33-a364-d48a0f89fc9e
X-Correlation-Id: qa-efb20866-42b4-4162-8355-83e4d0f14b81
Content-Type: application/json

--- response: 503 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-efb20866-42b4-4162-8355-83e4d0f14b81
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_271c8098-62eb-4984-91e6-35695b390733","correlationId":"qa-efb20866-42b4-4162-8355-83e4d0f14b81"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c8b1f4a9-1d1a-480e-9a44-0613a33bff56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8b1f4a9-1d1a-480e-9a44-0613a33bff56
Content-Type: application/json

--- request body ---
{"handle":"qa-e061c5e6afe7","password":"****"}

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8b1f4a9-1d1a-480e-9a44-0613a33bff56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6452eac-a6b6-481d-8408-8062b190db28"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29159702-8417-490c-b474-97dcc5d3d362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29159702-8417-490c-b474-97dcc5d3d362
Content-Type: application/json

--- response: 204 in 47 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29159702-8417-490c-b474-97dcc5d3d362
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
correlation: qa-2720fc40-2521-4199-b166-9891a90d0f31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2720fc40-2521-4199-b166-9891a90d0f31
Content-Type: application/json

--- request body ---
{"handle":"qa-e061c5e6afe7","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2720fc40-2521-4199-b166-9891a90d0f31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2720fc40-2521-4199-b166-9891a90d0f31"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75cd4a23-967c-4cf9-98eb-316534ebd2b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75cd4a23-967c-4cf9-98eb-316534ebd2b3
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75cd4a23-967c-4cf9-98eb-316534ebd2b3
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
correlation: qa-138853cb-5e52-4832-8d65-921f595c633c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-138853cb-5e52-4832-8d65-921f595c633c
Content-Type: application/json

--- request body ---
{"handle":"qa-51cfa72a47ca","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-138853cb-5e52-4832-8d65-921f595c633c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-138853cb-5e52-4832-8d65-921f595c633c"}
```

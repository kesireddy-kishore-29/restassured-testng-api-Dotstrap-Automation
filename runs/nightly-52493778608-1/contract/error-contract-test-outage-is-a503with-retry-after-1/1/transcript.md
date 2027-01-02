# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 580 | `qa-91f83e47-35e5-4098-a9d6-e998884d0c60` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-3f642ea0-457a-469d-9437-d9c03d9f1c29` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-8401b3a9-0ff7-40c2-969a-d53c9917fefc` |
| 4 | `POST /v1/conversations` | 201 | 119 | `qa-559de84c-2304-4f74-bffd-fcd50e336b71` |
| 5 | `POST /v1/accounts` | 503 | 28 | `qa-f357a060-07c9-4133-9895-9b696b8ad5c9` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-412e5715-1a98-4096-b859-dc1c4ba2af23` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-c92932d8-7833-44e1-9a08-68dc0b2cc4f6` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-f592c981-19c8-4d8e-82f7-d4a315bd11ff` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-5022642c-5f15-4880-94a8-bdeaedb7d709` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-0e2f1f8f-e1a6-4b07-b315-136ba67570b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-91f83e47-35e5-4098-a9d6-e998884d0c60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91f83e47-35e5-4098-a9d6-e998884d0c60
Content-Type: application/json

--- request body ---
{"handle":"qa-0bad10d64cba","displayName":"QA 0bad10d64cba","password":"****","region":"eu"}

--- response: 201 in 580 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-91f83e47-35e5-4098-a9d6-e998884d0c60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 11
Location: /v1/accounts/qa-0bad10d64cba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1449a169-a793-4e4a-b4f1-73bbef7a269e","handle":"qa-0bad10d64cba","displayName":"QA 0bad10d64cba","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.209419572Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3f642ea0-457a-469d-9437-d9c03d9f1c29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f642ea0-457a-469d-9437-d9c03d9f1c29
Content-Type: application/json

--- request body ---
{"handle":"qa-e5c9bec91608","displayName":"QA e5c9bec91608","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f642ea0-457a-469d-9437-d9c03d9f1c29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-e5c9bec91608
X-Served-Region: eu
Content-Length: 181

{"id":"acc_223437fc-d9fe-4a9f-a627-3755f756c6f3","handle":"qa-e5c9bec91608","displayName":"QA e5c9bec91608","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.676793517Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8401b3a9-0ff7-40c2-969a-d53c9917fefc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8401b3a9-0ff7-40c2-969a-d53c9917fefc
Content-Type: application/json

--- request body ---
{"handle":"qa-0bad10d64cba","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8401b3a9-0ff7-40c2-969a-d53c9917fefc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1449a169-a793-4e4a-b4f1-73bbef7a269e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-559de84c-2304-4f74-bffd-fcd50e336b71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-559de84c-2304-4f74-bffd-fcd50e336b71
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e5c9bec91608","subject":"Error contract","message":"Hi"}

--- response: 201 in 119 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-559de84c-2304-4f74-bffd-fcd50e336b71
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
Location: /v1/conversations/cnv_adf0ac8e-7650-4b6d-9de5-f9963e2779a9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_adf0ac8e-7650-4b6d-9de5-f9963e2779a9","subject":"Error contract","status":"open","region":"eu","participants":["qa-0bad10d64cba","qa-e5c9bec91608"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:20.871438747Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-f357a060-07c9-4133-9895-9b696b8ad5c9

--- request headers ---
Accept: application/json
X-Fault-Key: d0873578-dfaf-4e82-b555-d220ab75cc7d
X-Fault: unavailable-once
X-Correlation-Id: qa-f357a060-07c9-4133-9895-9b696b8ad5c9
Content-Type: application/json

--- request body ---
{"handle":"qa-e34473e8cae9","displayName":"QA e34473e8cae9","password":"****","region":"eu"}

--- response: 503 in 28 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f357a060-07c9-4133-9895-9b696b8ad5c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-f357a060-07c9-4133-9895-9b696b8ad5c9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-412e5715-1a98-4096-b859-dc1c4ba2af23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-412e5715-1a98-4096-b859-dc1c4ba2af23
Content-Type: application/json

--- request body ---
{"handle":"qa-e5c9bec91608","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-412e5715-1a98-4096-b859-dc1c4ba2af23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_223437fc-d9fe-4a9f-a627-3755f756c6f3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c92932d8-7833-44e1-9a08-68dc0b2cc4f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c92932d8-7833-44e1-9a08-68dc0b2cc4f6
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c92932d8-7833-44e1-9a08-68dc0b2cc4f6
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
correlation: qa-f592c981-19c8-4d8e-82f7-d4a315bd11ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f592c981-19c8-4d8e-82f7-d4a315bd11ff
Content-Type: application/json

--- request body ---
{"handle":"qa-e5c9bec91608","password":"****"}

--- response: 401 in 22 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f592c981-19c8-4d8e-82f7-d4a315bd11ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f592c981-19c8-4d8e-82f7-d4a315bd11ff"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5022642c-5f15-4880-94a8-bdeaedb7d709

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5022642c-5f15-4880-94a8-bdeaedb7d709
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5022642c-5f15-4880-94a8-bdeaedb7d709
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
correlation: qa-0e2f1f8f-e1a6-4b07-b315-136ba67570b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e2f1f8f-e1a6-4b07-b315-136ba67570b1
Content-Type: application/json

--- request body ---
{"handle":"qa-0bad10d64cba","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e2f1f8f-e1a6-4b07-b315-136ba67570b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e2f1f8f-e1a6-4b07-b315-136ba67570b1"}
```

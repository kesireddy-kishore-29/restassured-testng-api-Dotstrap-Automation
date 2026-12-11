# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-d9c10d4a-d0df-4e8c-b302-dcffcf7c96d8` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-fa8329e2-067d-4fc9-8518-433cd6d8d9d0` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-d8f2bc3b-2d73-4867-b50a-ee41c87ba0c1` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-b2d13b53-1e39-4cf5-9115-24efe07d1c72` |
| 5 | `GET /v1/admin/stats` | 503 | 7 | `qa-c1e683a0-366f-462c-9df6-2ff67daad6aa` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-5e33192b-3e98-4382-9fac-6e92eab36fc9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-d7c0fe20-9402-4f36-917c-34bd41c0a656` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-edf8f32b-6cc5-476a-bac9-cf8298f5ae48` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-db502542-7ebd-47e3-b6aa-8eb98775f081` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-b34db4d2-95bf-4841-a25d-f585159c762a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d9c10d4a-d0df-4e8c-b302-dcffcf7c96d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9c10d4a-d0df-4e8c-b302-dcffcf7c96d8
Content-Type: application/json

--- request body ---
{"handle":"qa-4ef4b7aa233f","displayName":"QA 4ef4b7aa233f","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9c10d4a-d0df-4e8c-b302-dcffcf7c96d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Location: /v1/accounts/qa-4ef4b7aa233f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fc3b0883-6379-403a-88a7-dff730d46424","handle":"qa-4ef4b7aa233f","displayName":"QA 4ef4b7aa233f","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.598681664Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fa8329e2-067d-4fc9-8518-433cd6d8d9d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa8329e2-067d-4fc9-8518-433cd6d8d9d0
Content-Type: application/json

--- request body ---
{"handle":"qa-2314de2bafdd","displayName":"QA 2314de2bafdd","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa8329e2-067d-4fc9-8518-433cd6d8d9d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Location: /v1/accounts/qa-2314de2bafdd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_15d924f2-1add-47f4-8400-1ee7f0d19b82","handle":"qa-2314de2bafdd","displayName":"QA 2314de2bafdd","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.616559793Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d8f2bc3b-2d73-4867-b50a-ee41c87ba0c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8f2bc3b-2d73-4867-b50a-ee41c87ba0c1
Content-Type: application/json

--- request body ---
{"handle":"qa-4ef4b7aa233f","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8f2bc3b-2d73-4867-b50a-ee41c87ba0c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc3b0883-6379-403a-88a7-dff730d46424"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b2d13b53-1e39-4cf5-9115-24efe07d1c72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d13b53-1e39-4cf5-9115-24efe07d1c72
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2314de2bafdd","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d13b53-1e39-4cf5-9115-24efe07d1c72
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
Location: /v1/conversations/cnv_7fd61e78-ea13-48a4-b5e9-19f7fbd080c0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7fd61e78-ea13-48a4-b5e9-19f7fbd080c0","subject":"Error contract","status":"open","region":"eu","participants":["qa-4ef4b7aa233f","qa-2314de2bafdd"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.649995262Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-c1e683a0-366f-462c-9df6-2ff67daad6aa

--- request headers ---
Accept: application/json
X-Fault-Key: f55a1cb3-4201-48f0-a312-12e9e6681131
X-Fault: unavailable-once
X-Correlation-Id: qa-c1e683a0-366f-462c-9df6-2ff67daad6aa
Content-Type: application/json

--- response: 503 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1e683a0-366f-462c-9df6-2ff67daad6aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-c1e683a0-366f-462c-9df6-2ff67daad6aa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5e33192b-3e98-4382-9fac-6e92eab36fc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e33192b-3e98-4382-9fac-6e92eab36fc9
Content-Type: application/json

--- request body ---
{"handle":"qa-2314de2bafdd","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e33192b-3e98-4382-9fac-6e92eab36fc9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_15d924f2-1add-47f4-8400-1ee7f0d19b82"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d7c0fe20-9402-4f36-917c-34bd41c0a656

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7c0fe20-9402-4f36-917c-34bd41c0a656
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d7c0fe20-9402-4f36-917c-34bd41c0a656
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
correlation: qa-edf8f32b-6cc5-476a-bac9-cf8298f5ae48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edf8f32b-6cc5-476a-bac9-cf8298f5ae48
Content-Type: application/json

--- request body ---
{"handle":"qa-2314de2bafdd","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edf8f32b-6cc5-476a-bac9-cf8298f5ae48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-edf8f32b-6cc5-476a-bac9-cf8298f5ae48"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db502542-7ebd-47e3-b6aa-8eb98775f081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db502542-7ebd-47e3-b6aa-8eb98775f081
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db502542-7ebd-47e3-b6aa-8eb98775f081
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
correlation: qa-b34db4d2-95bf-4841-a25d-f585159c762a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b34db4d2-95bf-4841-a25d-f585159c762a
Content-Type: application/json

--- request body ---
{"handle":"qa-4ef4b7aa233f","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b34db4d2-95bf-4841-a25d-f585159c762a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b34db4d2-95bf-4841-a25d-f585159c762a"}
```

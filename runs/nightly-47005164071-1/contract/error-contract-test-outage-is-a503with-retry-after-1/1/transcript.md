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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-2044dfc3-cabe-4548-82f2-f873202c4983` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-096de264-6ba3-4d57-9f33-e0f76dd1f6aa` |
| 3 | `POST /v1/auth/token` | 200 | 6 | `qa-d42738a3-f538-4841-b56b-49628bf599a9` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-2fec2327-27e8-49e3-bbf8-d30d62e7fcb6` |
| 5 | `POST /v1/accounts` | 503 | 13 | `qa-f65fc834-3a6d-44dd-ba11-03727da29469` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-54812813-6a66-45b4-a7ad-fe7231c393d2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-36eea2d6-8f4e-45e7-85ab-8e204f485d24` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-a5696334-3b61-4b6e-a249-4a0771a55e0f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-b603154c-00e0-40a1-8354-e511d35131cd` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-80da01d6-20fd-487a-b500-76085c51b178` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2044dfc3-cabe-4548-82f2-f873202c4983

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2044dfc3-cabe-4548-82f2-f873202c4983
Content-Type: application/json

--- request body ---
{"handle":"qa-bcf790e5d56f","displayName":"QA bcf790e5d56f","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-2044dfc3-cabe-4548-82f2-f873202c4983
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
Location: /v1/accounts/qa-bcf790e5d56f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_86288cdb-570b-456a-8b37-3c777ded3eee","handle":"qa-bcf790e5d56f","displayName":"QA bcf790e5d56f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.907451175Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-096de264-6ba3-4d57-9f33-e0f76dd1f6aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-096de264-6ba3-4d57-9f33-e0f76dd1f6aa
Content-Type: application/json

--- request body ---
{"handle":"qa-747adaf7375f","displayName":"QA 747adaf7375f","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-096de264-6ba3-4d57-9f33-e0f76dd1f6aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-747adaf7375f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3f2661bb-1b19-484c-8cfe-e69c810f9fd1","handle":"qa-747adaf7375f","displayName":"QA 747adaf7375f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.926400422Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d42738a3-f538-4841-b56b-49628bf599a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d42738a3-f538-4841-b56b-49628bf599a9
Content-Type: application/json

--- request body ---
{"handle":"qa-bcf790e5d56f","password":"****"}

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-d42738a3-f538-4841-b56b-49628bf599a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_86288cdb-570b-456a-8b37-3c777ded3eee"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2fec2327-27e8-49e3-bbf8-d30d62e7fcb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fec2327-27e8-49e3-bbf8-d30d62e7fcb6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-747adaf7375f","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fec2327-27e8-49e3-bbf8-d30d62e7fcb6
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
Location: /v1/conversations/cnv_10947d55-7efc-4d39-992f-0a4e3d8cee31
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_10947d55-7efc-4d39-992f-0a4e3d8cee31","subject":"Error contract","status":"open","region":"eu","participants":["qa-bcf790e5d56f","qa-747adaf7375f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.971589632Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-f65fc834-3a6d-44dd-ba11-03727da29469

--- request headers ---
Accept: application/json
X-Fault-Key: 3936d061-0bed-4efc-b32d-036f340150e4
X-Fault: unavailable-once
X-Correlation-Id: qa-f65fc834-3a6d-44dd-ba11-03727da29469
Content-Type: application/json

--- request body ---
{"handle":"qa-330b0175a2fc","displayName":"QA 330b0175a2fc","password":"****","region":"eu"}

--- response: 503 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f65fc834-3a6d-44dd-ba11-03727da29469
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-f65fc834-3a6d-44dd-ba11-03727da29469"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-54812813-6a66-45b4-a7ad-fe7231c393d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54812813-6a66-45b4-a7ad-fe7231c393d2
Content-Type: application/json

--- request body ---
{"handle":"qa-747adaf7375f","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-54812813-6a66-45b4-a7ad-fe7231c393d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3f2661bb-1b19-484c-8cfe-e69c810f9fd1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-36eea2d6-8f4e-45e7-85ab-8e204f485d24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36eea2d6-8f4e-45e7-85ab-8e204f485d24
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-36eea2d6-8f4e-45e7-85ab-8e204f485d24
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
correlation: qa-a5696334-3b61-4b6e-a249-4a0771a55e0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5696334-3b61-4b6e-a249-4a0771a55e0f
Content-Type: application/json

--- request body ---
{"handle":"qa-747adaf7375f","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5696334-3b61-4b6e-a249-4a0771a55e0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 510
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a5696334-3b61-4b6e-a249-4a0771a55e0f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b603154c-00e0-40a1-8354-e511d35131cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b603154c-00e0-40a1-8354-e511d35131cd
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b603154c-00e0-40a1-8354-e511d35131cd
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
correlation: qa-80da01d6-20fd-487a-b500-76085c51b178

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80da01d6-20fd-487a-b500-76085c51b178
Content-Type: application/json

--- request body ---
{"handle":"qa-bcf790e5d56f","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80da01d6-20fd-487a-b500-76085c51b178
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80da01d6-20fd-487a-b500-76085c51b178"}
```

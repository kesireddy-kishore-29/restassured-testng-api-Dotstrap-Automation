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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-931921f6-5c09-42f3-8807-975d9fc6e06b` |
| 2 | `POST /v1/accounts` | 201 | 20 | `qa-a8f76eb4-0519-4064-b8c6-a49cc45b25cc` |
| 3 | `POST /v1/auth/token` | 200 | 8 | `qa-188595b8-3925-4e93-af42-5a8abefbf406` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-cb71cb89-c446-468a-b872-77b090872b31` |
| 5 | `GET /v1/admin/stats` | 503 | 7 | `qa-1ea7adf2-8fb5-472a-be56-d9d6c6a2cfb6` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-ed269796-ce3d-43be-baf7-dd7dc183bac6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-c7a867d4-b158-460a-a4bd-ae5d168cad5a` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-c3c55f9f-1b1f-46b8-b99e-70968749a89d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-4a4ca4ad-6be2-4c45-ba8d-726b7f7e882c` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-4a512d0c-8824-4402-a4c4-8f277069fbbc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-931921f6-5c09-42f3-8807-975d9fc6e06b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-931921f6-5c09-42f3-8807-975d9fc6e06b
Content-Type: application/json

--- request body ---
{"handle":"qa-d058067c9804","displayName":"QA d058067c9804","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-931921f6-5c09-42f3-8807-975d9fc6e06b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 7
Location: /v1/accounts/qa-d058067c9804
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d156a54c-0d13-4e70-9dbd-6077f6271dff","handle":"qa-d058067c9804","displayName":"QA d058067c9804","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.933717062Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a8f76eb4-0519-4064-b8c6-a49cc45b25cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8f76eb4-0519-4064-b8c6-a49cc45b25cc
Content-Type: application/json

--- request body ---
{"handle":"qa-7ee87748825f","displayName":"QA 7ee87748825f","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8f76eb4-0519-4064-b8c6-a49cc45b25cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Location: /v1/accounts/qa-7ee87748825f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c463d2a7-f059-4856-8574-5064da322b9a","handle":"qa-7ee87748825f","displayName":"QA 7ee87748825f","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.966814656Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-188595b8-3925-4e93-af42-5a8abefbf406

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-188595b8-3925-4e93-af42-5a8abefbf406
Content-Type: application/json

--- request body ---
{"handle":"qa-d058067c9804","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-188595b8-3925-4e93-af42-5a8abefbf406
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d156a54c-0d13-4e70-9dbd-6077f6271dff"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cb71cb89-c446-468a-b872-77b090872b31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb71cb89-c446-468a-b872-77b090872b31
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7ee87748825f","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb71cb89-c446-468a-b872-77b090872b31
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
Location: /v1/conversations/cnv_65c86356-6c3f-474f-9236-104bae69cb73
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_65c86356-6c3f-474f-9236-104bae69cb73","subject":"Error contract","status":"open","region":"eu","participants":["qa-d058067c9804","qa-7ee87748825f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:20.006254963Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-1ea7adf2-8fb5-472a-be56-d9d6c6a2cfb6

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 26b037d4-35d7-41e1-bd04-fa76167d28e7
X-Correlation-Id: qa-1ea7adf2-8fb5-472a-be56-d9d6c6a2cfb6
Content-Type: application/json

--- response: 503 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1ea7adf2-8fb5-472a-be56-d9d6c6a2cfb6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-1ea7adf2-8fb5-472a-be56-d9d6c6a2cfb6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ed269796-ce3d-43be-baf7-dd7dc183bac6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed269796-ce3d-43be-baf7-dd7dc183bac6
Content-Type: application/json

--- request body ---
{"handle":"qa-7ee87748825f","password":"****"}

--- response: 200 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed269796-ce3d-43be-baf7-dd7dc183bac6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c463d2a7-f059-4856-8574-5064da322b9a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c7a867d4-b158-460a-a4bd-ae5d168cad5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7a867d4-b158-460a-a4bd-ae5d168cad5a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c7a867d4-b158-460a-a4bd-ae5d168cad5a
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
correlation: qa-c3c55f9f-1b1f-46b8-b99e-70968749a89d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3c55f9f-1b1f-46b8-b99e-70968749a89d
Content-Type: application/json

--- request body ---
{"handle":"qa-7ee87748825f","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3c55f9f-1b1f-46b8-b99e-70968749a89d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c3c55f9f-1b1f-46b8-b99e-70968749a89d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4a4ca4ad-6be2-4c45-ba8d-726b7f7e882c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a4ca4ad-6be2-4c45-ba8d-726b7f7e882c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4a4ca4ad-6be2-4c45-ba8d-726b7f7e882c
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
correlation: qa-4a512d0c-8824-4402-a4c4-8f277069fbbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a512d0c-8824-4402-a4c4-8f277069fbbc
Content-Type: application/json

--- request body ---
{"handle":"qa-d058067c9804","password":"****"}

--- response: 401 in 38 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a512d0c-8824-4402-a4c4-8f277069fbbc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4a512d0c-8824-4402-a4c4-8f277069fbbc"}
```

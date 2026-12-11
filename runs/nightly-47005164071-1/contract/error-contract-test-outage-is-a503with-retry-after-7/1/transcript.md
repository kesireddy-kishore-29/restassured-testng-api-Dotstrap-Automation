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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-44242ce1-69b9-42cd-aac0-76025f8eebdf` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-b2d99e05-cce0-4d7e-b354-2f9c03f93761` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-ccedafd5-7d3a-466e-bce4-af63367471ea` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-0ea44b54-ca2c-4963-ae66-0c845b53ef16` |
| 5 | `GET /v1/conversations` | 503 | 14 | `qa-6ca5b029-7cc7-46a4-8529-b23bb03acb9e` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-35992e48-ada8-49b7-97d2-539a9e0336f8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-ac5c8a16-d267-4819-9e84-8e8114f75d5f` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-7c72b2bb-1ff1-4952-935d-f3a28345cf87` |
| 9 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-58c43c0c-33ba-44f8-b5d2-bde1637d3b83` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-279ff6dd-d6ec-43af-9356-2d171a3068cd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-44242ce1-69b9-42cd-aac0-76025f8eebdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44242ce1-69b9-42cd-aac0-76025f8eebdf
Content-Type: application/json

--- request body ---
{"handle":"qa-09cd8c13edcd","displayName":"QA 09cd8c13edcd","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-44242ce1-69b9-42cd-aac0-76025f8eebdf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 8
Location: /v1/accounts/qa-09cd8c13edcd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8d390ed2-1136-4745-935a-736ff8f0031e","handle":"qa-09cd8c13edcd","displayName":"QA 09cd8c13edcd","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.110293402Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b2d99e05-cce0-4d7e-b354-2f9c03f93761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2d99e05-cce0-4d7e-b354-2f9c03f93761
Content-Type: application/json

--- request body ---
{"handle":"qa-ebd2f29c87fc","displayName":"QA ebd2f29c87fc","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2d99e05-cce0-4d7e-b354-2f9c03f93761
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Location: /v1/accounts/qa-ebd2f29c87fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55160ee6-4914-48f9-9ab8-ff2f9421e6ca","handle":"qa-ebd2f29c87fc","displayName":"QA ebd2f29c87fc","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.140203674Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ccedafd5-7d3a-466e-bce4-af63367471ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccedafd5-7d3a-466e-bce4-af63367471ea
Content-Type: application/json

--- request body ---
{"handle":"qa-09cd8c13edcd","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccedafd5-7d3a-466e-bce4-af63367471ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8d390ed2-1136-4745-935a-736ff8f0031e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0ea44b54-ca2c-4963-ae66-0c845b53ef16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ea44b54-ca2c-4963-ae66-0c845b53ef16
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ebd2f29c87fc","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ea44b54-ca2c-4963-ae66-0c845b53ef16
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
Location: /v1/conversations/cnv_78c611f2-621a-487a-9409-9210d8c36a5c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_78c611f2-621a-487a-9409-9210d8c36a5c","subject":"Error contract","status":"open","region":"eu","participants":["qa-09cd8c13edcd","qa-ebd2f29c87fc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.208969525Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-6ca5b029-7cc7-46a4-8529-b23bb03acb9e

--- request headers ---
Accept: application/json
X-Fault-Key: aec8cd4d-fd2b-42ee-8378-a65502a54b90
X-Fault: unavailable-once
X-Correlation-Id: qa-6ca5b029-7cc7-46a4-8529-b23bb03acb9e
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ca5b029-7cc7-46a4-8529-b23bb03acb9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-6ca5b029-7cc7-46a4-8529-b23bb03acb9e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-35992e48-ada8-49b7-97d2-539a9e0336f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35992e48-ada8-49b7-97d2-539a9e0336f8
Content-Type: application/json

--- request body ---
{"handle":"qa-ebd2f29c87fc","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-35992e48-ada8-49b7-97d2-539a9e0336f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55160ee6-4914-48f9-9ab8-ff2f9421e6ca"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac5c8a16-d267-4819-9e84-8e8114f75d5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac5c8a16-d267-4819-9e84-8e8114f75d5f
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac5c8a16-d267-4819-9e84-8e8114f75d5f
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
correlation: qa-7c72b2bb-1ff1-4952-935d-f3a28345cf87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c72b2bb-1ff1-4952-935d-f3a28345cf87
Content-Type: application/json

--- request body ---
{"handle":"qa-ebd2f29c87fc","password":"****"}

--- response: 401 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c72b2bb-1ff1-4952-935d-f3a28345cf87
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c72b2bb-1ff1-4952-935d-f3a28345cf87"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-58c43c0c-33ba-44f8-b5d2-bde1637d3b83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58c43c0c-33ba-44f8-b5d2-bde1637d3b83
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-58c43c0c-33ba-44f8-b5d2-bde1637d3b83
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
correlation: qa-279ff6dd-d6ec-43af-9356-2d171a3068cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-279ff6dd-d6ec-43af-9356-2d171a3068cd
Content-Type: application/json

--- request body ---
{"handle":"qa-09cd8c13edcd","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-279ff6dd-d6ec-43af-9356-2d171a3068cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-279ff6dd-d6ec-43af-9356-2d171a3068cd"}
```

# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-cbce28bd-f385-4535-98d7-4f7360eb08ce` |
| 2 | `POST /v1/accounts` | 201 | 82 | `qa-7e095a0a-34e7-4c83-a834-d42f720be3e5` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-f31b02ff-197e-4de5-9db9-af4caa4e4942` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-aab98e88-cf9b-4b55-aeff-c74fe82181de` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 16 | `qa-21260364-3531-46ed-ae27-732a692ad3e6` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-54bb5fc3-b497-47af-ba4d-6d6057ffaea2` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-a4515088-1c2c-4301-8a08-d50a53d12e6b` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-a58efb89-e102-4f77-849c-6db6702fb6d8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-22ca21a6-4c5d-4849-9ed9-2ea3570e28e7` |
| 10 | `POST /v1/auth/token` | 401 | 46 | `qa-b84307da-b910-45f6-9c1a-9fd7c2da76e8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cbce28bd-f385-4535-98d7-4f7360eb08ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbce28bd-f385-4535-98d7-4f7360eb08ce
Content-Type: application/json

--- request body ---
{"handle":"qa-64dbc43f6526","displayName":"QA 64dbc43f6526","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbce28bd-f385-4535-98d7-4f7360eb08ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Location: /v1/accounts/qa-64dbc43f6526
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3df2f353-e957-4470-bf00-53b8cac04f66","handle":"qa-64dbc43f6526","displayName":"QA 64dbc43f6526","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.621510481Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7e095a0a-34e7-4c83-a834-d42f720be3e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e095a0a-34e7-4c83-a834-d42f720be3e5
Content-Type: application/json

--- request body ---
{"handle":"qa-b9c2f7abc7e4","displayName":"QA b9c2f7abc7e4","password":"****","region":"eu"}

--- response: 201 in 82 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e095a0a-34e7-4c83-a834-d42f720be3e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Location: /v1/accounts/qa-b9c2f7abc7e4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_81915cb5-4d04-41e4-a973-4b33d25bbea7","handle":"qa-b9c2f7abc7e4","displayName":"QA b9c2f7abc7e4","region":"eu","role":"user","createdAt":"2026-12-31T09:35:26.704033399Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f31b02ff-197e-4de5-9db9-af4caa4e4942

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f31b02ff-197e-4de5-9db9-af4caa4e4942
Content-Type: application/json

--- request body ---
{"handle":"qa-64dbc43f6526","password":"****"}

--- response: 200 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f31b02ff-197e-4de5-9db9-af4caa4e4942
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3df2f353-e957-4470-bf00-53b8cac04f66"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-aab98e88-cf9b-4b55-aeff-c74fe82181de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aab98e88-cf9b-4b55-aeff-c74fe82181de
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b9c2f7abc7e4","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-aab98e88-cf9b-4b55-aeff-c74fe82181de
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
Location: /v1/conversations/cnv_be85365f-ac61-4fc5-8644-b9e5eb24db00
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be85365f-ac61-4fc5-8644-b9e5eb24db00","subject":"Error contract","status":"open","region":"eu","participants":["qa-64dbc43f6526","qa-b9c2f7abc7e4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:26.842749199Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_be85365f-ac61-4fc5-8644-b9e5eb24db00/messages
correlation: qa-21260364-3531-46ed-ae27-732a692ad3e6

--- request headers ---
Accept: application/json
X-Fault-Key: 8e577584-668e-4693-90ad-4c233363aa2f
X-Fault: unavailable-once
X-Correlation-Id: qa-21260364-3531-46ed-ae27-732a692ad3e6
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21260364-3531-46ed-ae27-732a692ad3e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_be85365f-ac61-4fc5-8644-b9e5eb24db00/messages","correlationId":"qa-21260364-3531-46ed-ae27-732a692ad3e6"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-54bb5fc3-b497-47af-ba4d-6d6057ffaea2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54bb5fc3-b497-47af-ba4d-6d6057ffaea2
Content-Type: application/json

--- request body ---
{"handle":"qa-b9c2f7abc7e4","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-54bb5fc3-b497-47af-ba4d-6d6057ffaea2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_81915cb5-4d04-41e4-a973-4b33d25bbea7"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4515088-1c2c-4301-8a08-d50a53d12e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4515088-1c2c-4301-8a08-d50a53d12e6b
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4515088-1c2c-4301-8a08-d50a53d12e6b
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
correlation: qa-a58efb89-e102-4f77-849c-6db6702fb6d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a58efb89-e102-4f77-849c-6db6702fb6d8
Content-Type: application/json

--- request body ---
{"handle":"qa-b9c2f7abc7e4","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a58efb89-e102-4f77-849c-6db6702fb6d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a58efb89-e102-4f77-849c-6db6702fb6d8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22ca21a6-4c5d-4849-9ed9-2ea3570e28e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22ca21a6-4c5d-4849-9ed9-2ea3570e28e7
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22ca21a6-4c5d-4849-9ed9-2ea3570e28e7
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
correlation: qa-b84307da-b910-45f6-9c1a-9fd7c2da76e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b84307da-b910-45f6-9c1a-9fd7c2da76e8
Content-Type: application/json

--- request body ---
{"handle":"qa-64dbc43f6526","password":"****"}

--- response: 401 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b84307da-b910-45f6-9c1a-9fd7c2da76e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b84307da-b910-45f6-9c1a-9fd7c2da76e8"}
```

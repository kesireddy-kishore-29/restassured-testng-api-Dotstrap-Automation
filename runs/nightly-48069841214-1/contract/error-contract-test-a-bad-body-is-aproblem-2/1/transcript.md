# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-768b0876-8026-4f61-93f9-6f2de63ce8c5` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-9fea11f1-4110-493d-9567-c95232790289` |
| 3 | `POST /v1/auth/token` | 200 | 72 | `qa-1bb3e0d8-e844-40aa-9393-3fc49596307b` |
| 4 | `POST /v1/conversations` | 201 | 50 | `qa-f2d90583-592f-4e97-8cf0-16b18c642b1c` |
| 5 | `POST /v1/auth/token` | 422 | 53 | `qa-9419bdff-8e6b-4e7c-b57e-a73677b6b456` |
| 6 | `POST /v1/auth/token` | 200 | 55 | `qa-dc44c860-8319-427b-b8da-4dee32e66cba` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-f169748c-3337-47a3-bdfc-140ebafcd94f` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-13549aaf-f378-4573-9a95-41635d095ec8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 51 | `qa-81b200fd-1333-4db2-87d1-f4197e6a132e` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-eb992e3e-fcb5-4ff3-8594-0c4c8aaf68e8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-768b0876-8026-4f61-93f9-6f2de63ce8c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-768b0876-8026-4f61-93f9-6f2de63ce8c5
Content-Type: application/json

--- request body ---
{"handle":"qa-51648798de8d","displayName":"QA 51648798de8d","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-768b0876-8026-4f61-93f9-6f2de63ce8c5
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
Location: /v1/accounts/qa-51648798de8d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_abb1559a-126c-4907-99a6-8b3b9f0f0759","handle":"qa-51648798de8d","displayName":"QA 51648798de8d","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.740453369Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9fea11f1-4110-493d-9567-c95232790289

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fea11f1-4110-493d-9567-c95232790289
Content-Type: application/json

--- request body ---
{"handle":"qa-3419a3ab24ba","displayName":"QA 3419a3ab24ba","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fea11f1-4110-493d-9567-c95232790289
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
Location: /v1/accounts/qa-3419a3ab24ba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_00f5ebac-a534-4e27-860f-5dad8759d1bb","handle":"qa-3419a3ab24ba","displayName":"QA 3419a3ab24ba","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.785007602Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1bb3e0d8-e844-40aa-9393-3fc49596307b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bb3e0d8-e844-40aa-9393-3fc49596307b
Content-Type: application/json

--- request body ---
{"handle":"qa-51648798de8d","password":"****"}

--- response: 200 in 72 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bb3e0d8-e844-40aa-9393-3fc49596307b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_abb1559a-126c-4907-99a6-8b3b9f0f0759"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f2d90583-592f-4e97-8cf0-16b18c642b1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2d90583-592f-4e97-8cf0-16b18c642b1c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3419a3ab24ba","subject":"Error contract","message":"Hi"}

--- response: 201 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2d90583-592f-4e97-8cf0-16b18c642b1c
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
Location: /v1/conversations/cnv_4fe86bfb-7bdd-41e8-874d-ac8e158fda21
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4fe86bfb-7bdd-41e8-874d-ac8e158fda21","subject":"Error contract","status":"open","region":"eu","participants":["qa-51648798de8d","qa-3419a3ab24ba"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.930380804Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9419bdff-8e6b-4e7c-b57e-a73677b6b456

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9419bdff-8e6b-4e7c-b57e-a73677b6b456
Content-Type: application/json

--- request body ---
{"handle":"qa-51648798de8d","password":"****","ttlSeconds":0}

--- response: 422 in 53 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9419bdff-8e6b-4e7c-b57e-a73677b6b456
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 534
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-9419bdff-8e6b-4e7c-b57e-a73677b6b456","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dc44c860-8319-427b-b8da-4dee32e66cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc44c860-8319-427b-b8da-4dee32e66cba
Content-Type: application/json

--- request body ---
{"handle":"qa-3419a3ab24ba","password":"****"}

--- response: 200 in 55 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc44c860-8319-427b-b8da-4dee32e66cba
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_00f5ebac-a534-4e27-860f-5dad8759d1bb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f169748c-3337-47a3-bdfc-140ebafcd94f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f169748c-3337-47a3-bdfc-140ebafcd94f
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f169748c-3337-47a3-bdfc-140ebafcd94f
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
correlation: qa-13549aaf-f378-4573-9a95-41635d095ec8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13549aaf-f378-4573-9a95-41635d095ec8
Content-Type: application/json

--- request body ---
{"handle":"qa-3419a3ab24ba","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13549aaf-f378-4573-9a95-41635d095ec8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-13549aaf-f378-4573-9a95-41635d095ec8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-81b200fd-1333-4db2-87d1-f4197e6a132e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b200fd-1333-4db2-87d1-f4197e6a132e
Content-Type: application/json

--- response: 204 in 51 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-81b200fd-1333-4db2-87d1-f4197e6a132e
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
correlation: qa-eb992e3e-fcb5-4ff3-8594-0c4c8aaf68e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb992e3e-fcb5-4ff3-8594-0c4c8aaf68e8
Content-Type: application/json

--- request body ---
{"handle":"qa-51648798de8d","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eb992e3e-fcb5-4ff3-8594-0c4c8aaf68e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eb992e3e-fcb5-4ff3-8594-0c4c8aaf68e8"}
```

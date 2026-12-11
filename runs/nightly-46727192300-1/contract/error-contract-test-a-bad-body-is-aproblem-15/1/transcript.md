# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[15]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-9f689247-4121-4ab8-a71a-cb121185443a` |
| 2 | `POST /v1/accounts` | 201 | 67 | `qa-25f465f6-1edf-47da-abd7-d31830e0c1ed` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-f4a93875-7d57-4102-9c7a-755add08c741` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-d0dce2c8-5051-43bd-b6a4-4e12cd24613d` |
| 5 | `POST /v1/credits/purchases` | 400 | 24 | `qa-eed921dc-a41e-45eb-93ca-5fc6e7601dfd` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-f2068f95-66b8-4dea-b570-2c35e7be5f7b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-bb7ffb97-96ba-4ebf-a7db-f9ae459a91c4` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-1f7e2d80-d6d0-48fc-a860-6a6346bb69f9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3b2ec17c-5719-4a5c-81a6-49616fd2c398` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-64f49941-8693-47ee-96ac-51d1278166a2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9f689247-4121-4ab8-a71a-cb121185443a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f689247-4121-4ab8-a71a-cb121185443a
Content-Type: application/json

--- request body ---
{"handle":"qa-fcb81007bfc5","displayName":"QA fcb81007bfc5","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f689247-4121-4ab8-a71a-cb121185443a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Location: /v1/accounts/qa-fcb81007bfc5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fb9a2b60-544b-43a8-89a7-625d00177b62","handle":"qa-fcb81007bfc5","displayName":"QA fcb81007bfc5","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.277800367Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-25f465f6-1edf-47da-abd7-d31830e0c1ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25f465f6-1edf-47da-abd7-d31830e0c1ed
Content-Type: application/json

--- request body ---
{"handle":"qa-a23085d57754","displayName":"QA a23085d57754","password":"****","region":"eu"}

--- response: 201 in 67 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-25f465f6-1edf-47da-abd7-d31830e0c1ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Location: /v1/accounts/qa-a23085d57754
X-Served-Region: eu
Content-Length: 181

{"id":"acc_38406d36-9189-4f4c-9062-ac8adae7e025","handle":"qa-a23085d57754","displayName":"QA a23085d57754","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.366186365Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f4a93875-7d57-4102-9c7a-755add08c741

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4a93875-7d57-4102-9c7a-755add08c741
Content-Type: application/json

--- request body ---
{"handle":"qa-fcb81007bfc5","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4a93875-7d57-4102-9c7a-755add08c741
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fb9a2b60-544b-43a8-89a7-625d00177b62"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d0dce2c8-5051-43bd-b6a4-4e12cd24613d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0dce2c8-5051-43bd-b6a4-4e12cd24613d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a23085d57754","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0dce2c8-5051-43bd-b6a4-4e12cd24613d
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
Location: /v1/conversations/cnv_a1b651ca-a6f5-4a66-bf47-26254153ae33
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a1b651ca-a6f5-4a66-bf47-26254153ae33","subject":"Error contract","status":"open","region":"eu","participants":["qa-fcb81007bfc5","qa-a23085d57754"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.451054166Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-eed921dc-a41e-45eb-93ca-5fc6e7601dfd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fa7e6e383be14db89d1eab462fe931ef
X-Correlation-Id: qa-eed921dc-a41e-45eb-93ca-5fc6e7601dfd
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eed921dc-a41e-45eb-93ca-5fc6e7601dfd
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
Content-Length: 262

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/credits/purchases","correlationId":"qa-eed921dc-a41e-45eb-93ca-5fc6e7601dfd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-f2068f95-66b8-4dea-b570-2c35e7be5f7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2068f95-66b8-4dea-b570-2c35e7be5f7b
Content-Type: application/json

--- request body ---
{"handle":"qa-a23085d57754","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2068f95-66b8-4dea-b570-2c35e7be5f7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_38406d36-9189-4f4c-9062-ac8adae7e025"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb7ffb97-96ba-4ebf-a7db-f9ae459a91c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb7ffb97-96ba-4ebf-a7db-f9ae459a91c4
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb7ffb97-96ba-4ebf-a7db-f9ae459a91c4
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
correlation: qa-1f7e2d80-d6d0-48fc-a860-6a6346bb69f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f7e2d80-d6d0-48fc-a860-6a6346bb69f9
Content-Type: application/json

--- request body ---
{"handle":"qa-a23085d57754","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f7e2d80-d6d0-48fc-a860-6a6346bb69f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f7e2d80-d6d0-48fc-a860-6a6346bb69f9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3b2ec17c-5719-4a5c-81a6-49616fd2c398

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b2ec17c-5719-4a5c-81a6-49616fd2c398
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3b2ec17c-5719-4a5c-81a6-49616fd2c398
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-64f49941-8693-47ee-96ac-51d1278166a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64f49941-8693-47ee-96ac-51d1278166a2
Content-Type: application/json

--- request body ---
{"handle":"qa-fcb81007bfc5","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64f49941-8693-47ee-96ac-51d1278166a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64f49941-8693-47ee-96ac-51d1278166a2"}
```

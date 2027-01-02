# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 395 | `qa-84b8439d-507f-448a-b007-15e6e0265df7` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-74263a80-3d14-4e86-8cee-4ed2af183fdc` |
| 3 | `POST /v1/auth/token` | 200 | 51 | `qa-db82eb4a-22ee-4db2-8e9f-66fc4e3734f1` |
| 4 | `POST /v1/conversations` | 201 | 47 | `qa-2ad65b6f-0fbb-41ff-8162-13a067928efb` |
| 5 | `GET /v1/accounts/me` | 503 | 43 | `qa-241908c1-a82a-4ee9-a4d1-9bf4ae802126` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-6017604b-b7e4-4ed2-a8e7-82d963dce145` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-23e0a9b3-2195-4df6-a2aa-b8a32df9d5a2` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-2e0c5593-cd2a-44b5-a449-95d2fc03f197` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ffbbce3a-5b8b-4150-8796-fce7934914ad` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-3a57d6ef-929e-44bd-ba93-19d29976bd68` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-84b8439d-507f-448a-b007-15e6e0265df7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84b8439d-507f-448a-b007-15e6e0265df7
Content-Type: application/json

--- request body ---
{"handle":"qa-1e1ddc2634f5","displayName":"QA 1e1ddc2634f5","password":"****","region":"eu"}

--- response: 201 in 395 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-84b8439d-507f-448a-b007-15e6e0265df7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-1e1ddc2634f5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_11948159-b502-4b62-9c46-a54202a3dd0f","handle":"qa-1e1ddc2634f5","displayName":"QA 1e1ddc2634f5","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.360673221Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-74263a80-3d14-4e86-8cee-4ed2af183fdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74263a80-3d14-4e86-8cee-4ed2af183fdc
Content-Type: application/json

--- request body ---
{"handle":"qa-6b792ee7883d","displayName":"QA 6b792ee7883d","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-74263a80-3d14-4e86-8cee-4ed2af183fdc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-6b792ee7883d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_622e540b-b1ef-47ed-9344-7e6add7b7457","handle":"qa-6b792ee7883d","displayName":"QA 6b792ee7883d","region":"eu","role":"user","createdAt":"2026-12-30T09:31:16.824885571Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-db82eb4a-22ee-4db2-8e9f-66fc4e3734f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db82eb4a-22ee-4db2-8e9f-66fc4e3734f1
Content-Type: application/json

--- request body ---
{"handle":"qa-1e1ddc2634f5","password":"****"}

--- response: 200 in 51 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-db82eb4a-22ee-4db2-8e9f-66fc4e3734f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11948159-b502-4b62-9c46-a54202a3dd0f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2ad65b6f-0fbb-41ff-8162-13a067928efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ad65b6f-0fbb-41ff-8162-13a067928efb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6b792ee7883d","subject":"Error contract","message":"Hi"}

--- response: 201 in 47 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ad65b6f-0fbb-41ff-8162-13a067928efb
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
Location: /v1/conversations/cnv_ba890b74-b7c6-448e-8a3d-5546f7007cd0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ba890b74-b7c6-448e-8a3d-5546f7007cd0","subject":"Error contract","status":"open","region":"eu","participants":["qa-1e1ddc2634f5","qa-6b792ee7883d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:17.017864547Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-241908c1-a82a-4ee9-a4d1-9bf4ae802126

--- request headers ---
Accept: application/json
X-Fault-Key: 65d11446-defd-4a14-88c2-60ef0877aca1
X-Fault: unavailable-once
X-Correlation-Id: qa-241908c1-a82a-4ee9-a4d1-9bf4ae802126
Content-Type: application/json

--- response: 503 in 43 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-241908c1-a82a-4ee9-a4d1-9bf4ae802126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-241908c1-a82a-4ee9-a4d1-9bf4ae802126"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6017604b-b7e4-4ed2-a8e7-82d963dce145

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6017604b-b7e4-4ed2-a8e7-82d963dce145
Content-Type: application/json

--- request body ---
{"handle":"qa-6b792ee7883d","password":"****"}

--- response: 200 in 32 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6017604b-b7e4-4ed2-a8e7-82d963dce145
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_622e540b-b1ef-47ed-9344-7e6add7b7457"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23e0a9b3-2195-4df6-a2aa-b8a32df9d5a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23e0a9b3-2195-4df6-a2aa-b8a32df9d5a2
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23e0a9b3-2195-4df6-a2aa-b8a32df9d5a2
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
correlation: qa-2e0c5593-cd2a-44b5-a449-95d2fc03f197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e0c5593-cd2a-44b5-a449-95d2fc03f197
Content-Type: application/json

--- request body ---
{"handle":"qa-6b792ee7883d","password":"****"}

--- response: 401 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e0c5593-cd2a-44b5-a449-95d2fc03f197
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2e0c5593-cd2a-44b5-a449-95d2fc03f197"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffbbce3a-5b8b-4150-8796-fce7934914ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffbbce3a-5b8b-4150-8796-fce7934914ad
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffbbce3a-5b8b-4150-8796-fce7934914ad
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
correlation: qa-3a57d6ef-929e-44bd-ba93-19d29976bd68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a57d6ef-929e-44bd-ba93-19d29976bd68
Content-Type: application/json

--- request body ---
{"handle":"qa-1e1ddc2634f5","password":"****"}

--- response: 401 in 24 ms ---
Date: Wed, 30 Dec 2026 09:31:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3a57d6ef-929e-44bd-ba93-19d29976bd68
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3a57d6ef-929e-44bd-ba93-19d29976bd68"}
```

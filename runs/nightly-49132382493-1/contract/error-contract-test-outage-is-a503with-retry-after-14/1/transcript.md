# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-6043b2b1-d98c-4407-8971-bc724770b7b7` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-19146f3a-aab0-476c-a578-c61a9226821e` |
| 3 | `POST /v1/auth/token` | 200 | 38 | `qa-ebfd39e3-724d-4e45-a49a-e0d0669c9202` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-e44616a1-3109-4099-92f5-3d956e13a959` |
| 5 | `GET /v1/credits/ledger` | 503 | 23 | `qa-fb09679a-be77-4548-989c-b38734fffdf5` |
| 6 | `POST /v1/auth/token` | 200 | 42 | `qa-a511de84-a642-47a4-8c95-70211134c699` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-5cd2cd40-37cd-46b2-8314-196837464b83` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-0f298dcc-afca-448d-94ce-b95fcf52dfd1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-8c70b525-65d4-4e09-ad7c-d0f147db3861` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-85cf0f20-fec0-42fd-bbfe-767ceabc77b3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6043b2b1-d98c-4407-8971-bc724770b7b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6043b2b1-d98c-4407-8971-bc724770b7b7
Content-Type: application/json

--- request body ---
{"handle":"qa-e9a77ed41791","displayName":"QA e9a77ed41791","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6043b2b1-d98c-4407-8971-bc724770b7b7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Location: /v1/accounts/qa-e9a77ed41791
X-Served-Region: eu
Content-Length: 181

{"id":"acc_58ec30c3-eb4f-459f-9ef1-dfd9e640c53e","handle":"qa-e9a77ed41791","displayName":"QA e9a77ed41791","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.461960077Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-19146f3a-aab0-476c-a578-c61a9226821e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19146f3a-aab0-476c-a578-c61a9226821e
Content-Type: application/json

--- request body ---
{"handle":"qa-0f2aa098cdd7","displayName":"QA 0f2aa098cdd7","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-19146f3a-aab0-476c-a578-c61a9226821e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Location: /v1/accounts/qa-0f2aa098cdd7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd0b4b47-f424-4d30-801b-4db8366d3487","handle":"qa-0f2aa098cdd7","displayName":"QA 0f2aa098cdd7","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.513993711Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ebfd39e3-724d-4e45-a49a-e0d0669c9202

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebfd39e3-724d-4e45-a49a-e0d0669c9202
Content-Type: application/json

--- request body ---
{"handle":"qa-e9a77ed41791","password":"****"}

--- response: 200 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebfd39e3-724d-4e45-a49a-e0d0669c9202
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_58ec30c3-eb4f-459f-9ef1-dfd9e640c53e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e44616a1-3109-4099-92f5-3d956e13a959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e44616a1-3109-4099-92f5-3d956e13a959
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0f2aa098cdd7","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e44616a1-3109-4099-92f5-3d956e13a959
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
Location: /v1/conversations/cnv_0912d776-d2c9-4ff0-a940-8041fce670c0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0912d776-d2c9-4ff0-a940-8041fce670c0","subject":"Error contract","status":"open","region":"eu","participants":["qa-e9a77ed41791","qa-0f2aa098cdd7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.621180216Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-fb09679a-be77-4548-989c-b38734fffdf5

--- request headers ---
Accept: application/json
X-Fault-Key: e98ce5d5-2efb-4943-94c7-f5ba05bb0a90
X-Fault: unavailable-once
X-Correlation-Id: qa-fb09679a-be77-4548-989c-b38734fffdf5
Content-Type: application/json

--- response: 503 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fb09679a-be77-4548-989c-b38734fffdf5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-fb09679a-be77-4548-989c-b38734fffdf5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a511de84-a642-47a4-8c95-70211134c699

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a511de84-a642-47a4-8c95-70211134c699
Content-Type: application/json

--- request body ---
{"handle":"qa-0f2aa098cdd7","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-a511de84-a642-47a4-8c95-70211134c699
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd0b4b47-f424-4d30-801b-4db8366d3487"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5cd2cd40-37cd-46b2-8314-196837464b83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cd2cd40-37cd-46b2-8314-196837464b83
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5cd2cd40-37cd-46b2-8314-196837464b83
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
correlation: qa-0f298dcc-afca-448d-94ce-b95fcf52dfd1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f298dcc-afca-448d-94ce-b95fcf52dfd1
Content-Type: application/json

--- request body ---
{"handle":"qa-0f2aa098cdd7","password":"****"}

--- response: 401 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f298dcc-afca-448d-94ce-b95fcf52dfd1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f298dcc-afca-448d-94ce-b95fcf52dfd1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8c70b525-65d4-4e09-ad7c-d0f147db3861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c70b525-65d4-4e09-ad7c-d0f147db3861
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8c70b525-65d4-4e09-ad7c-d0f147db3861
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
correlation: qa-85cf0f20-fec0-42fd-bbfe-767ceabc77b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85cf0f20-fec0-42fd-bbfe-767ceabc77b3
Content-Type: application/json

--- request body ---
{"handle":"qa-e9a77ed41791","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-85cf0f20-fec0-42fd-bbfe-767ceabc77b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-85cf0f20-fec0-42fd-bbfe-767ceabc77b3"}
```

# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-160cb4d7-a47b-4601-bbd5-0135c5841dd0` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-a44889bd-9c5c-48a5-b3c0-4a712048dbaf` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-2294356c-fa77-4b48-9307-bd60d4f65693` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-a7b1c839-78d5-4df0-988f-1c37ed4d2d0e` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 35 | `qa-0dbc41b7-aa76-48d1-ac3c-695b35860f36` |
| 6 | `POST /v1/auth/token` | 200 | 61 | `qa-0825e3ca-d9f6-42d1-ae55-fe6bd105925f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-a8696482-a32f-432e-9dae-15ecf6b30221` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-b5a33188-31f3-43fa-b6fd-2fd7821b8ab4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-83ef5945-f109-4f12-8198-058a8994dec6` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-80aa974c-ae6b-48e1-9257-c8c713c2b989` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-160cb4d7-a47b-4601-bbd5-0135c5841dd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-160cb4d7-a47b-4601-bbd5-0135c5841dd0
Content-Type: application/json

--- request body ---
{"handle":"qa-7379b81eae3e","displayName":"QA 7379b81eae3e","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-160cb4d7-a47b-4601-bbd5-0135c5841dd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 7
Location: /v1/accounts/qa-7379b81eae3e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ebb762df-86db-4198-9342-f8d2bc99b4a0","handle":"qa-7379b81eae3e","displayName":"QA 7379b81eae3e","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.927927172Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a44889bd-9c5c-48a5-b3c0-4a712048dbaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a44889bd-9c5c-48a5-b3c0-4a712048dbaf
Content-Type: application/json

--- request body ---
{"handle":"qa-f6c3d531b008","displayName":"QA f6c3d531b008","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a44889bd-9c5c-48a5-b3c0-4a712048dbaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 7
Location: /v1/accounts/qa-f6c3d531b008
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29ab5ac3-89aa-47a6-9f6e-8397b3e9c6fc","handle":"qa-f6c3d531b008","displayName":"QA f6c3d531b008","region":"eu","role":"user","createdAt":"2026-12-25T09:11:14.964086453Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2294356c-fa77-4b48-9307-bd60d4f65693

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2294356c-fa77-4b48-9307-bd60d4f65693
Content-Type: application/json

--- request body ---
{"handle":"qa-7379b81eae3e","password":"****"}

--- response: 200 in 33 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-2294356c-fa77-4b48-9307-bd60d4f65693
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebb762df-86db-4198-9342-f8d2bc99b4a0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a7b1c839-78d5-4df0-988f-1c37ed4d2d0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7b1c839-78d5-4df0-988f-1c37ed4d2d0e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f6c3d531b008","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7b1c839-78d5-4df0-988f-1c37ed4d2d0e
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
Location: /v1/conversations/cnv_ba30282a-099b-44b9-b8f1-a1455627c141
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ba30282a-099b-44b9-b8f1-a1455627c141","subject":"Error contract","status":"open","region":"eu","participants":["qa-7379b81eae3e","qa-f6c3d531b008"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:15.053328981Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_ba30282a-099b-44b9-b8f1-a1455627c141/close
correlation: qa-0dbc41b7-aa76-48d1-ac3c-695b35860f36

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 6598ed1a-732c-43db-b44f-e0caea8ab398
X-Correlation-Id: qa-0dbc41b7-aa76-48d1-ac3c-695b35860f36
Content-Type: application/json

--- response: 503 in 35 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0dbc41b7-aa76-48d1-ac3c-695b35860f36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_ba30282a-099b-44b9-b8f1-a1455627c141/close","correlationId":"qa-0dbc41b7-aa76-48d1-ac3c-695b35860f36"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0825e3ca-d9f6-42d1-ae55-fe6bd105925f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0825e3ca-d9f6-42d1-ae55-fe6bd105925f
Content-Type: application/json

--- request body ---
{"handle":"qa-f6c3d531b008","password":"****"}

--- response: 200 in 61 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0825e3ca-d9f6-42d1-ae55-fe6bd105925f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29ab5ac3-89aa-47a6-9f6e-8397b3e9c6fc"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a8696482-a32f-432e-9dae-15ecf6b30221

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8696482-a32f-432e-9dae-15ecf6b30221
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a8696482-a32f-432e-9dae-15ecf6b30221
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
correlation: qa-b5a33188-31f3-43fa-b6fd-2fd7821b8ab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5a33188-31f3-43fa-b6fd-2fd7821b8ab4
Content-Type: application/json

--- request body ---
{"handle":"qa-f6c3d531b008","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5a33188-31f3-43fa-b6fd-2fd7821b8ab4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5a33188-31f3-43fa-b6fd-2fd7821b8ab4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-83ef5945-f109-4f12-8198-058a8994dec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83ef5945-f109-4f12-8198-058a8994dec6
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-83ef5945-f109-4f12-8198-058a8994dec6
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
correlation: qa-80aa974c-ae6b-48e1-9257-c8c713c2b989

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80aa974c-ae6b-48e1-9257-c8c713c2b989
Content-Type: application/json

--- request body ---
{"handle":"qa-7379b81eae3e","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-80aa974c-ae6b-48e1-9257-c8c713c2b989
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-80aa974c-ae6b-48e1-9257-c8c713c2b989"}
```

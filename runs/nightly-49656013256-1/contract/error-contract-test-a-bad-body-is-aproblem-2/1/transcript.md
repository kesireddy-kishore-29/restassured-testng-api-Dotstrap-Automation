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
| 1 | `POST /v1/accounts` | 201 | 90 | `qa-2af4a245-1817-4bb1-ae43-758f2a2900f3` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-d2a695fa-7a52-408b-abbc-6650f526cf4c` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-7442572f-eb1a-463b-8154-50a7a707850d` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-c7c82bc7-bfdf-4cfa-97c9-a04299d4f911` |
| 5 | `POST /v1/auth/token` | 422 | 44 | `qa-a573529d-c6cb-43be-812c-5de7479dc4ee` |
| 6 | `POST /v1/auth/token` | 200 | 72 | `qa-19d06df0-93b6-447c-8826-ac6c1795b53d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-67abb8b6-1397-4088-be9d-5cad54c8139b` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-fa2e0595-72de-4bce-8519-7aaccb5c4298` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-f4c1caa7-3d5a-4a19-aa19-cc2bb40b8a09` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-ae9a02d9-532f-4b41-81be-eb50c8110281` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2af4a245-1817-4bb1-ae43-758f2a2900f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2af4a245-1817-4bb1-ae43-758f2a2900f3
Content-Type: application/json

--- request body ---
{"handle":"qa-5e941d205907","displayName":"QA 5e941d205907","password":"****","region":"eu"}

--- response: 201 in 90 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-2af4a245-1817-4bb1-ae43-758f2a2900f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-5e941d205907
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13950934-13e4-43f6-9342-5ddfc5027f4d","handle":"qa-5e941d205907","displayName":"QA 5e941d205907","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.850842723Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d2a695fa-7a52-408b-abbc-6650f526cf4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2a695fa-7a52-408b-abbc-6650f526cf4c
Content-Type: application/json

--- request body ---
{"handle":"qa-285d7fcd4e08","displayName":"QA 285d7fcd4e08","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2a695fa-7a52-408b-abbc-6650f526cf4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Location: /v1/accounts/qa-285d7fcd4e08
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b48b4e6e-4436-4abe-abeb-9d6266b1f724","handle":"qa-285d7fcd4e08","displayName":"QA 285d7fcd4e08","region":"eu","role":"user","createdAt":"2026-12-15T21:50:29.940762032Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7442572f-eb1a-463b-8154-50a7a707850d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7442572f-eb1a-463b-8154-50a7a707850d
Content-Type: application/json

--- request body ---
{"handle":"qa-5e941d205907","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-7442572f-eb1a-463b-8154-50a7a707850d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13950934-13e4-43f6-9342-5ddfc5027f4d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c7c82bc7-bfdf-4cfa-97c9-a04299d4f911

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7c82bc7-bfdf-4cfa-97c9-a04299d4f911
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-285d7fcd4e08","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7c82bc7-bfdf-4cfa-97c9-a04299d4f911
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
Location: /v1/conversations/cnv_b294609b-d0e5-4c0b-bc3e-d0cdd89e742b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b294609b-d0e5-4c0b-bc3e-d0cdd89e742b","subject":"Error contract","status":"open","region":"eu","participants":["qa-5e941d205907","qa-285d7fcd4e08"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:30.051683589Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a573529d-c6cb-43be-812c-5de7479dc4ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a573529d-c6cb-43be-812c-5de7479dc4ee
Content-Type: application/json

--- request body ---
{"handle":"qa-5e941d205907","password":"****","ttlSeconds":0}

--- response: 422 in 44 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a573529d-c6cb-43be-812c-5de7479dc4ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 531
RateLimit-Reset: 9
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-a573529d-c6cb-43be-812c-5de7479dc4ee","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-19d06df0-93b6-447c-8826-ac6c1795b53d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19d06df0-93b6-447c-8826-ac6c1795b53d
Content-Type: application/json

--- request body ---
{"handle":"qa-285d7fcd4e08","password":"****"}

--- response: 200 in 72 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-19d06df0-93b6-447c-8826-ac6c1795b53d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b48b4e6e-4436-4abe-abeb-9d6266b1f724"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-67abb8b6-1397-4088-be9d-5cad54c8139b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67abb8b6-1397-4088-be9d-5cad54c8139b
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-67abb8b6-1397-4088-be9d-5cad54c8139b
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
correlation: qa-fa2e0595-72de-4bce-8519-7aaccb5c4298

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa2e0595-72de-4bce-8519-7aaccb5c4298
Content-Type: application/json

--- request body ---
{"handle":"qa-285d7fcd4e08","password":"****"}

--- response: 401 in 40 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa2e0595-72de-4bce-8519-7aaccb5c4298
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa2e0595-72de-4bce-8519-7aaccb5c4298"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4c1caa7-3d5a-4a19-aa19-cc2bb40b8a09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4c1caa7-3d5a-4a19-aa19-cc2bb40b8a09
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4c1caa7-3d5a-4a19-aa19-cc2bb40b8a09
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
correlation: qa-ae9a02d9-532f-4b41-81be-eb50c8110281

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae9a02d9-532f-4b41-81be-eb50c8110281
Content-Type: application/json

--- request body ---
{"handle":"qa-5e941d205907","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae9a02d9-532f-4b41-81be-eb50c8110281
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ae9a02d9-532f-4b41-81be-eb50c8110281"}
```

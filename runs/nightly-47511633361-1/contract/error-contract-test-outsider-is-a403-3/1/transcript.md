# Transcript: Every conversation operation answers an outsider with a 403 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outsiderIsA403[3]` |
| Features | FEAT-AUTHZ-01, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-86e1e63b-5406-4aa6-a883-8f51bd16d70b` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-dd2b0c8d-6012-499f-a905-1426562ca57b` |
| 3 | `POST /v1/accounts` | 201 | 9 | `qa-595c6c36-6eeb-4b63-be52-d0ed59adcbb0` |
| 4 | `POST /v1/auth/token` | 200 | 14 | `qa-e6010210-5068-40a4-b402-29ca895cf351` |
| 5 | `POST /v1/conversations` | 201 | 24 | `qa-b1d6763e-9dd6-405f-85e1-ac522c9b097b` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-87e0097c-8669-4424-8c4b-a8f6e86aee63` |
| 7 | `POST /v1/conversations/{id}/read` | 403 | 7 | `qa-17c59281-abf3-4344-b201-88db1468a2fa` |
| 8 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-2db19393-41cf-4254-ab47-a7e1fa3a38b8` |
| 9 | `POST /v1/auth/token` | 401 | 40 | `qa-0e4ddcea-6fe2-46ba-a831-bb1c6c29bcc5` |
| 10 | `POST /v1/auth/token` | 200 | 39 | `qa-47487549-413e-4191-8ffc-6239dda2b8e8` |
| 11 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-7ba2522a-a7ff-43ae-8ad7-62fc7fdbb152` |
| 12 | `POST /v1/auth/token` | 401 | 21 | `qa-a07ba710-7b9c-46b7-afc0-078d0d9efebe` |
| 13 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-a3ddfb54-4ddf-40a4-a82c-c5676e2eccdc` |
| 14 | `POST /v1/auth/token` | 401 | 17 | `qa-500224ee-653c-480a-baad-0c099e057edf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-86e1e63b-5406-4aa6-a883-8f51bd16d70b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86e1e63b-5406-4aa6-a883-8f51bd16d70b
Content-Type: application/json

--- request body ---
{"handle":"qa-f84ff40dd54f","displayName":"QA f84ff40dd54f","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-86e1e63b-5406-4aa6-a883-8f51bd16d70b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Location: /v1/accounts/qa-f84ff40dd54f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_259727b3-f554-4684-babd-88c09e2749eb","handle":"qa-f84ff40dd54f","displayName":"QA f84ff40dd54f","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.460284855Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dd2b0c8d-6012-499f-a905-1426562ca57b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd2b0c8d-6012-499f-a905-1426562ca57b
Content-Type: application/json

--- request body ---
{"handle":"qa-320ee2d42c3a","displayName":"QA 320ee2d42c3a","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd2b0c8d-6012-499f-a905-1426562ca57b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 539
RateLimit-Reset: 9
Location: /v1/accounts/qa-320ee2d42c3a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f59869d2-7699-4498-b541-84d9909ae37d","handle":"qa-320ee2d42c3a","displayName":"QA 320ee2d42c3a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.494494887Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-595c6c36-6eeb-4b63-be52-d0ed59adcbb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-595c6c36-6eeb-4b63-be52-d0ed59adcbb0
Content-Type: application/json

--- request body ---
{"handle":"qa-2cc5af11de93","displayName":"QA 2cc5af11de93","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-595c6c36-6eeb-4b63-be52-d0ed59adcbb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 537
RateLimit-Reset: 9
Location: /v1/accounts/qa-2cc5af11de93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_67b3d325-b0f6-47fa-af10-aed6f30e5342","handle":"qa-2cc5af11de93","displayName":"QA 2cc5af11de93","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.509565829Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-e6010210-5068-40a4-b402-29ca895cf351

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6010210-5068-40a4-b402-29ca895cf351
Content-Type: application/json

--- request body ---
{"handle":"qa-f84ff40dd54f","password":"****"}

--- response: 200 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6010210-5068-40a4-b402-29ca895cf351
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_259727b3-f554-4684-babd-88c09e2749eb"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b1d6763e-9dd6-405f-85e1-ac522c9b097b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d6763e-9dd6-405f-85e1-ac522c9b097b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-320ee2d42c3a","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1d6763e-9dd6-405f-85e1-ac522c9b097b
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
Location: /v1/conversations/cnv_660d9ae3-fd82-45d9-a8f5-9bfd907e8a88
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_660d9ae3-fd82-45d9-a8f5-9bfd907e8a88","subject":"Error contract","status":"open","region":"eu","participants":["qa-f84ff40dd54f","qa-320ee2d42c3a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.568103360Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-87e0097c-8669-4424-8c4b-a8f6e86aee63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e0097c-8669-4424-8c4b-a8f6e86aee63
Content-Type: application/json

--- request body ---
{"handle":"qa-2cc5af11de93","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-87e0097c-8669-4424-8c4b-a8f6e86aee63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67b3d325-b0f6-47fa-af10-aed6f30e5342"}
```

## 7. POST /v1/conversations/{id}/read

```text
#7 POST http://localhost:7070/v1/conversations/cnv_660d9ae3-fd82-45d9-a8f5-9bfd907e8a88/read
correlation: qa-17c59281-abf3-4344-b201-88db1468a2fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17c59281-abf3-4344-b201-88db1468a2fa
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17c59281-abf3-4344-b201-88db1468a2fa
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
Content-Length: 290

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_660d9ae3-fd82-45d9-a8f5-9bfd907e8a88/read","correlationId":"qa-17c59281-abf3-4344-b201-88db1468a2fa"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2db19393-41cf-4254-ab47-a7e1fa3a38b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2db19393-41cf-4254-ab47-a7e1fa3a38b8
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2db19393-41cf-4254-ab47-a7e1fa3a38b8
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-0e4ddcea-6fe2-46ba-a831-bb1c6c29bcc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e4ddcea-6fe2-46ba-a831-bb1c6c29bcc5
Content-Type: application/json

--- request body ---
{"handle":"qa-2cc5af11de93","password":"****"}

--- response: 401 in 40 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e4ddcea-6fe2-46ba-a831-bb1c6c29bcc5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e4ddcea-6fe2-46ba-a831-bb1c6c29bcc5"}
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-47487549-413e-4191-8ffc-6239dda2b8e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47487549-413e-4191-8ffc-6239dda2b8e8
Content-Type: application/json

--- request body ---
{"handle":"qa-320ee2d42c3a","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-47487549-413e-4191-8ffc-6239dda2b8e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f59869d2-7699-4498-b541-84d9909ae37d"}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7ba2522a-a7ff-43ae-8ad7-62fc7fdbb152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ba2522a-a7ff-43ae-8ad7-62fc7fdbb152
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7ba2522a-a7ff-43ae-8ad7-62fc7fdbb152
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-a07ba710-7b9c-46b7-afc0-078d0d9efebe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a07ba710-7b9c-46b7-afc0-078d0d9efebe
Content-Type: application/json

--- request body ---
{"handle":"qa-320ee2d42c3a","password":"****"}

--- response: 401 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a07ba710-7b9c-46b7-afc0-078d0d9efebe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a07ba710-7b9c-46b7-afc0-078d0d9efebe"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a3ddfb54-4ddf-40a4-a82c-c5676e2eccdc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3ddfb54-4ddf-40a4-a82c-c5676e2eccdc
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a3ddfb54-4ddf-40a4-a82c-c5676e2eccdc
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

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-500224ee-653c-480a-baad-0c099e057edf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-500224ee-653c-480a-baad-0c099e057edf
Content-Type: application/json

--- request body ---
{"handle":"qa-f84ff40dd54f","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-500224ee-653c-480a-baad-0c099e057edf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 469
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-500224ee-653c-480a-baad-0c099e057edf"}
```

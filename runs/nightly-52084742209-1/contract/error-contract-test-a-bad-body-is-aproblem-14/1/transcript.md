# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-a3cb0050-18d4-40e4-b56a-d286ba95e8e9` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-9001d571-6b27-497e-a624-02702ef8bd94` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-8929f6f4-b401-4c49-93c7-f530d8aa7c8a` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-3f658dbc-9fab-47a9-820a-4872e82bbb8f` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 10 | `qa-e3e35c60-8001-4ed0-8e28-666055af7aed` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-991ba82c-7fdb-4cc8-9efe-4c1bc04f0780` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d4107535-4be8-4239-939b-9b3f11c70a7f` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-b234ce3d-907e-44a1-a3dc-e6c0ef6c6bcd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-05bd5cfb-8bf3-41a0-9e9f-c0537c7a249b` |
| 10 | `POST /v1/auth/token` | 401 | 37 | `qa-3b49ed57-c4d9-4147-8562-29cdf4027df7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a3cb0050-18d4-40e4-b56a-d286ba95e8e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3cb0050-18d4-40e4-b56a-d286ba95e8e9
Content-Type: application/json

--- request body ---
{"handle":"qa-d805afbd0124","displayName":"QA d805afbd0124","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3cb0050-18d4-40e4-b56a-d286ba95e8e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Location: /v1/accounts/qa-d805afbd0124
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cb1bfcf6-6df8-4455-b43a-b5540682b43f","handle":"qa-d805afbd0124","displayName":"QA d805afbd0124","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.301166623Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9001d571-6b27-497e-a624-02702ef8bd94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9001d571-6b27-497e-a624-02702ef8bd94
Content-Type: application/json

--- request body ---
{"handle":"qa-487e5eb4b3d7","displayName":"QA 487e5eb4b3d7","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9001d571-6b27-497e-a624-02702ef8bd94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 371
RateLimit-Reset: 8
Location: /v1/accounts/qa-487e5eb4b3d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ceed9174-7587-4981-bdbf-e331ca39695c","handle":"qa-487e5eb4b3d7","displayName":"QA 487e5eb4b3d7","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.336934617Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8929f6f4-b401-4c49-93c7-f530d8aa7c8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8929f6f4-b401-4c49-93c7-f530d8aa7c8a
Content-Type: application/json

--- request body ---
{"handle":"qa-d805afbd0124","password":"****"}

--- response: 200 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8929f6f4-b401-4c49-93c7-f530d8aa7c8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb1bfcf6-6df8-4455-b43a-b5540682b43f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3f658dbc-9fab-47a9-820a-4872e82bbb8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f658dbc-9fab-47a9-820a-4872e82bbb8f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-487e5eb4b3d7","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f658dbc-9fab-47a9-820a-4872e82bbb8f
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
Location: /v1/conversations/cnv_a7ec23aa-87eb-4f67-8423-a6f776d344ad
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a7ec23aa-87eb-4f67-8423-a6f776d344ad","subject":"Error contract","status":"open","region":"eu","participants":["qa-d805afbd0124","qa-487e5eb4b3d7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.408154945Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a7ec23aa-87eb-4f67-8423-a6f776d344ad/messages
correlation: qa-e3e35c60-8001-4ed0-8e28-666055af7aed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3e35c60-8001-4ed0-8e28-666055af7aed
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3e35c60-8001-4ed0-8e28-666055af7aed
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_a7ec23aa-87eb-4f67-8423-a6f776d344ad/messages","correlationId":"qa-e3e35c60-8001-4ed0-8e28-666055af7aed","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-991ba82c-7fdb-4cc8-9efe-4c1bc04f0780

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-991ba82c-7fdb-4cc8-9efe-4c1bc04f0780
Content-Type: application/json

--- request body ---
{"handle":"qa-487e5eb4b3d7","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-991ba82c-7fdb-4cc8-9efe-4c1bc04f0780
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 353
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ceed9174-7587-4981-bdbf-e331ca39695c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d4107535-4be8-4239-939b-9b3f11c70a7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4107535-4be8-4239-939b-9b3f11c70a7f
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d4107535-4be8-4239-939b-9b3f11c70a7f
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
correlation: qa-b234ce3d-907e-44a1-a3dc-e6c0ef6c6bcd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b234ce3d-907e-44a1-a3dc-e6c0ef6c6bcd
Content-Type: application/json

--- request body ---
{"handle":"qa-487e5eb4b3d7","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b234ce3d-907e-44a1-a3dc-e6c0ef6c6bcd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 345
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b234ce3d-907e-44a1-a3dc-e6c0ef6c6bcd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-05bd5cfb-8bf3-41a0-9e9f-c0537c7a249b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05bd5cfb-8bf3-41a0-9e9f-c0537c7a249b
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-05bd5cfb-8bf3-41a0-9e9f-c0537c7a249b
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
correlation: qa-3b49ed57-c4d9-4147-8562-29cdf4027df7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b49ed57-c4d9-4147-8562-29cdf4027df7
Content-Type: application/json

--- request body ---
{"handle":"qa-d805afbd0124","password":"****"}

--- response: 401 in 37 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b49ed57-c4d9-4147-8562-29cdf4027df7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b49ed57-c4d9-4147-8562-29cdf4027df7"}
```

# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-b5646d04-921d-461f-b20a-8f12ff31b429` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-44ddaaa4-a199-44f9-8884-16bdaac18fbd` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-72c93658-bd9c-46be-ad4f-205463e11ced` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-5a3e8e27-63b3-4fae-9d13-28a03b00e718` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 12 | `qa-0304b5ac-74a9-4194-b440-29e6018c684b` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-1d2ccbb9-a4ff-40de-81b5-c52cc6b7ab18` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c70fae22-9dd0-4e17-88ae-e4ec8f25f2ca` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-2d899ea5-f6cc-4a10-8e8e-5d3ea5cafb6f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-673d2b02-a913-48b9-8ff0-167a6b34b1ca` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-fbf9a3f7-87a4-4344-8db9-4628a470070c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b5646d04-921d-461f-b20a-8f12ff31b429

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5646d04-921d-461f-b20a-8f12ff31b429
Content-Type: application/json

--- request body ---
{"handle":"qa-50e04e2f6158","displayName":"QA 50e04e2f6158","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5646d04-921d-461f-b20a-8f12ff31b429
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 8
Location: /v1/accounts/qa-50e04e2f6158
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f4419b12-5aef-4010-a3c9-fc29e0f79086","handle":"qa-50e04e2f6158","displayName":"QA 50e04e2f6158","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.627250765Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-44ddaaa4-a199-44f9-8884-16bdaac18fbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44ddaaa4-a199-44f9-8884-16bdaac18fbd
Content-Type: application/json

--- request body ---
{"handle":"qa-54ab00551a7c","displayName":"QA 54ab00551a7c","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-44ddaaa4-a199-44f9-8884-16bdaac18fbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 8
Location: /v1/accounts/qa-54ab00551a7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3215933c-cfd0-433d-a489-15ff66e31e68","handle":"qa-54ab00551a7c","displayName":"QA 54ab00551a7c","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.662181090Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-72c93658-bd9c-46be-ad4f-205463e11ced

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72c93658-bd9c-46be-ad4f-205463e11ced
Content-Type: application/json

--- request body ---
{"handle":"qa-50e04e2f6158","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-72c93658-bd9c-46be-ad4f-205463e11ced
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f4419b12-5aef-4010-a3c9-fc29e0f79086"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5a3e8e27-63b3-4fae-9d13-28a03b00e718

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a3e8e27-63b3-4fae-9d13-28a03b00e718
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-54ab00551a7c","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a3e8e27-63b3-4fae-9d13-28a03b00e718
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
Location: /v1/conversations/cnv_8f29eff9-bdf5-4da4-a260-9464c42fe547
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8f29eff9-bdf5-4da4-a260-9464c42fe547","subject":"Error contract","status":"open","region":"eu","participants":["qa-50e04e2f6158","qa-54ab00551a7c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.715861436Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_8f29eff9-bdf5-4da4-a260-9464c42fe547/messages
correlation: qa-0304b5ac-74a9-4194-b440-29e6018c684b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0304b5ac-74a9-4194-b440-29e6018c684b
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0304b5ac-74a9-4194-b440-29e6018c684b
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_8f29eff9-bdf5-4da4-a260-9464c42fe547/messages","correlationId":"qa-0304b5ac-74a9-4194-b440-29e6018c684b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1d2ccbb9-a4ff-40de-81b5-c52cc6b7ab18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d2ccbb9-a4ff-40de-81b5-c52cc6b7ab18
Content-Type: application/json

--- request body ---
{"handle":"qa-54ab00551a7c","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d2ccbb9-a4ff-40de-81b5-c52cc6b7ab18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3215933c-cfd0-433d-a489-15ff66e31e68"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c70fae22-9dd0-4e17-88ae-e4ec8f25f2ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c70fae22-9dd0-4e17-88ae-e4ec8f25f2ca
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c70fae22-9dd0-4e17-88ae-e4ec8f25f2ca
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
correlation: qa-2d899ea5-f6cc-4a10-8e8e-5d3ea5cafb6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d899ea5-f6cc-4a10-8e8e-5d3ea5cafb6f
Content-Type: application/json

--- request body ---
{"handle":"qa-54ab00551a7c","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d899ea5-f6cc-4a10-8e8e-5d3ea5cafb6f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d899ea5-f6cc-4a10-8e8e-5d3ea5cafb6f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-673d2b02-a913-48b9-8ff0-167a6b34b1ca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-673d2b02-a913-48b9-8ff0-167a6b34b1ca
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-673d2b02-a913-48b9-8ff0-167a6b34b1ca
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
correlation: qa-fbf9a3f7-87a4-4344-8db9-4628a470070c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbf9a3f7-87a4-4344-8db9-4628a470070c
Content-Type: application/json

--- request body ---
{"handle":"qa-50e04e2f6158","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbf9a3f7-87a4-4344-8db9-4628a470070c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbf9a3f7-87a4-4344-8db9-4628a470070c"}
```

# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-7af35ed1-d0b1-4568-9c80-f540f88eb672` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-43b6c593-d140-4ee4-acbf-62174dedfac9` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-9d051401-cd8a-475f-bec3-7fc6be106133` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-d7aad778-2fc5-4ee0-9529-a038b96a3325` |
| 5 | `POST /v1/conversations` | 422 | 13 | `qa-4ea6b2fb-27ed-4a46-ac1d-35f89c50f892` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-6691d3d6-c528-4d04-a066-3d6bd1a2b0e0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-670a8e09-787c-478b-95a2-0e7e600155cb` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-ad50e7d9-805b-49b8-883b-5e6a295c0fea` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-6c247ffa-a662-41e6-8d7b-646562756ab4` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-28cf9ff7-c1f7-4c83-b592-e71ffb6fcb9d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7af35ed1-d0b1-4568-9c80-f540f88eb672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7af35ed1-d0b1-4568-9c80-f540f88eb672
Content-Type: application/json

--- request body ---
{"handle":"qa-626b3725a884","displayName":"QA 626b3725a884","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-7af35ed1-d0b1-4568-9c80-f540f88eb672
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 8
Location: /v1/accounts/qa-626b3725a884
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba5428be-db96-4662-b7aa-258d23b19ffc","handle":"qa-626b3725a884","displayName":"QA 626b3725a884","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.544490449Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-43b6c593-d140-4ee4-acbf-62174dedfac9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43b6c593-d140-4ee4-acbf-62174dedfac9
Content-Type: application/json

--- request body ---
{"handle":"qa-66d792a626ca","displayName":"QA 66d792a626ca","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-43b6c593-d140-4ee4-acbf-62174dedfac9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Location: /v1/accounts/qa-66d792a626ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_26f0e5da-6f79-4cb0-9190-3419514cf829","handle":"qa-66d792a626ca","displayName":"QA 66d792a626ca","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.570552781Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9d051401-cd8a-475f-bec3-7fc6be106133

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d051401-cd8a-475f-bec3-7fc6be106133
Content-Type: application/json

--- request body ---
{"handle":"qa-626b3725a884","password":"****"}

--- response: 200 in 44 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d051401-cd8a-475f-bec3-7fc6be106133
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba5428be-db96-4662-b7aa-258d23b19ffc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d7aad778-2fc5-4ee0-9529-a038b96a3325

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7aad778-2fc5-4ee0-9529-a038b96a3325
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-66d792a626ca","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7aad778-2fc5-4ee0-9529-a038b96a3325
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
Location: /v1/conversations/cnv_91fffda0-4d17-49f0-a015-695d5a690fa6
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_91fffda0-4d17-49f0-a015-695d5a690fa6","subject":"Error contract","status":"open","region":"eu","participants":["qa-626b3725a884","qa-66d792a626ca"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:55.669503928Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-4ea6b2fb-27ed-4a46-ac1d-35f89c50f892

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ea6b2fb-27ed-4a46-ac1d-35f89c50f892
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-66d792a626ca","subject":" ","message":"Hi"}

--- response: 422 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4ea6b2fb-27ed-4a46-ac1d-35f89c50f892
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-4ea6b2fb-27ed-4a46-ac1d-35f89c50f892","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6691d3d6-c528-4d04-a066-3d6bd1a2b0e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6691d3d6-c528-4d04-a066-3d6bd1a2b0e0
Content-Type: application/json

--- request body ---
{"handle":"qa-66d792a626ca","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-6691d3d6-c528-4d04-a066-3d6bd1a2b0e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_26f0e5da-6f79-4cb0-9190-3419514cf829"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-670a8e09-787c-478b-95a2-0e7e600155cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-670a8e09-787c-478b-95a2-0e7e600155cb
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-670a8e09-787c-478b-95a2-0e7e600155cb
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
correlation: qa-ad50e7d9-805b-49b8-883b-5e6a295c0fea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad50e7d9-805b-49b8-883b-5e6a295c0fea
Content-Type: application/json

--- request body ---
{"handle":"qa-66d792a626ca","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad50e7d9-805b-49b8-883b-5e6a295c0fea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad50e7d9-805b-49b8-883b-5e6a295c0fea"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6c247ffa-a662-41e6-8d7b-646562756ab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c247ffa-a662-41e6-8d7b-646562756ab4
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6c247ffa-a662-41e6-8d7b-646562756ab4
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
correlation: qa-28cf9ff7-c1f7-4c83-b592-e71ffb6fcb9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28cf9ff7-c1f7-4c83-b592-e71ffb6fcb9d
Content-Type: application/json

--- request body ---
{"handle":"qa-626b3725a884","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28cf9ff7-c1f7-4c83-b592-e71ffb6fcb9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28cf9ff7-c1f7-4c83-b592-e71ffb6fcb9d"}
```

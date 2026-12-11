# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-b84cf05b-686a-4845-89cf-5b64ea8c649b` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-26d8c5af-3bd0-41dd-aaa5-580c5e469033` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-bd6724ed-beab-4c50-9cca-29997a757169` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-a1943409-c4a9-4190-b7a9-76042a54dd22` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 67 | `qa-b1fbba9c-16f3-4328-a57f-3d02e8e4622f` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-cbedcc47-e853-48ac-8332-035ee34fd0bf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-d5a8e444-2e18-4a08-8061-542b94a6efc0` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-f963e767-0f09-4385-8978-36f0afe2a856` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-6fe688c7-c85b-4fc5-bf11-7c4b884fa858` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-a01ce7af-e23d-42a8-b677-33c06255df0d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b84cf05b-686a-4845-89cf-5b64ea8c649b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b84cf05b-686a-4845-89cf-5b64ea8c649b
Content-Type: application/json

--- request body ---
{"handle":"qa-61860bf4ad14","displayName":"QA 61860bf4ad14","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-b84cf05b-686a-4845-89cf-5b64ea8c649b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 8
Location: /v1/accounts/qa-61860bf4ad14
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a0ae4ed-0cc0-4d0f-8afc-7124be0914c4","handle":"qa-61860bf4ad14","displayName":"QA 61860bf4ad14","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.038250715Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-26d8c5af-3bd0-41dd-aaa5-580c5e469033

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d8c5af-3bd0-41dd-aaa5-580c5e469033
Content-Type: application/json

--- request body ---
{"handle":"qa-67ce8730352b","displayName":"QA 67ce8730352b","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-26d8c5af-3bd0-41dd-aaa5-580c5e469033
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 7
Location: /v1/accounts/qa-67ce8730352b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5ad4e7e9-c982-4c77-bdab-b4f0fc736d8b","handle":"qa-67ce8730352b","displayName":"QA 67ce8730352b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.117857586Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bd6724ed-beab-4c50-9cca-29997a757169

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd6724ed-beab-4c50-9cca-29997a757169
Content-Type: application/json

--- request body ---
{"handle":"qa-61860bf4ad14","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd6724ed-beab-4c50-9cca-29997a757169
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a0ae4ed-0cc0-4d0f-8afc-7124be0914c4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a1943409-c4a9-4190-b7a9-76042a54dd22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1943409-c4a9-4190-b7a9-76042a54dd22
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-67ce8730352b","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1943409-c4a9-4190-b7a9-76042a54dd22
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
Location: /v1/conversations/cnv_5107b8e5-053d-4873-bca2-e4563c8e7fd2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5107b8e5-053d-4873-bca2-e4563c8e7fd2","subject":"Error contract","status":"open","region":"eu","participants":["qa-61860bf4ad14","qa-67ce8730352b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.217851658Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-61860bf4ad14
correlation: qa-b1fbba9c-16f3-4328-a57f-3d02e8e4622f

--- request headers ---
Accept: application/json
X-Fault-Key: a0d6471c-b391-40d5-9cd9-61ec96b68914
X-Fault: unavailable-once
X-Correlation-Id: qa-b1fbba9c-16f3-4328-a57f-3d02e8e4622f
Content-Type: application/json

--- response: 503 in 67 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1fbba9c-16f3-4328-a57f-3d02e8e4622f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-61860bf4ad14","correlationId":"qa-b1fbba9c-16f3-4328-a57f-3d02e8e4622f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cbedcc47-e853-48ac-8332-035ee34fd0bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbedcc47-e853-48ac-8332-035ee34fd0bf
Content-Type: application/json

--- request body ---
{"handle":"qa-67ce8730352b","password":"****"}

--- response: 200 in 53 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbedcc47-e853-48ac-8332-035ee34fd0bf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5ad4e7e9-c982-4c77-bdab-b4f0fc736d8b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5a8e444-2e18-4a08-8061-542b94a6efc0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5a8e444-2e18-4a08-8061-542b94a6efc0
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5a8e444-2e18-4a08-8061-542b94a6efc0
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
correlation: qa-f963e767-0f09-4385-8978-36f0afe2a856

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f963e767-0f09-4385-8978-36f0afe2a856
Content-Type: application/json

--- request body ---
{"handle":"qa-67ce8730352b","password":"****"}

--- response: 401 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f963e767-0f09-4385-8978-36f0afe2a856
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f963e767-0f09-4385-8978-36f0afe2a856"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fe688c7-c85b-4fc5-bf11-7c4b884fa858

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe688c7-c85b-4fc5-bf11-7c4b884fa858
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fe688c7-c85b-4fc5-bf11-7c4b884fa858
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
correlation: qa-a01ce7af-e23d-42a8-b677-33c06255df0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a01ce7af-e23d-42a8-b677-33c06255df0d
Content-Type: application/json

--- request body ---
{"handle":"qa-61860bf4ad14","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a01ce7af-e23d-42a8-b677-33c06255df0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a01ce7af-e23d-42a8-b677-33c06255df0d"}
```

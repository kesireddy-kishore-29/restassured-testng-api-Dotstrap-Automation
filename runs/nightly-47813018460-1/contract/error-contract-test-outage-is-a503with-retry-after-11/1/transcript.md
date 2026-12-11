# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-99434ecb-b801-454a-8e99-d4517860de65` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-bf20a7f9-3a16-4c90-9e47-2b386a4821cd` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-642a74f7-b167-4dc0-a356-08fa463cc1bc` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-b570ed88-d1db-4171-8991-b2af09402d90` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 15 | `qa-2801acd4-3e60-4bf1-adff-f969b15a5504` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-5335949e-d6ea-45d5-9ac0-130f6a2afd1e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-3d391921-7470-4929-9cfa-e59b6841bc98` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-b3857643-92f8-42e9-8026-17f5c870d88e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-34630ae4-482b-4c00-b918-c0f5dd5263c0` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-8f67f52d-ae65-4bd4-800b-d97b48973d6e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-99434ecb-b801-454a-8e99-d4517860de65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99434ecb-b801-454a-8e99-d4517860de65
Content-Type: application/json

--- request body ---
{"handle":"qa-622b2fc37291","displayName":"QA 622b2fc37291","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-99434ecb-b801-454a-8e99-d4517860de65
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
Location: /v1/accounts/qa-622b2fc37291
X-Served-Region: eu
Content-Length: 181

{"id":"acc_283a7638-7db1-47d1-9a1b-b1b86d77ab9c","handle":"qa-622b2fc37291","displayName":"QA 622b2fc37291","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.885095333Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bf20a7f9-3a16-4c90-9e47-2b386a4821cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf20a7f9-3a16-4c90-9e47-2b386a4821cd
Content-Type: application/json

--- request body ---
{"handle":"qa-75b1f5bc0aa7","displayName":"QA 75b1f5bc0aa7","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf20a7f9-3a16-4c90-9e47-2b386a4821cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 7
Location: /v1/accounts/qa-75b1f5bc0aa7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_44bdd895-96d3-472f-ade5-216acb51a591","handle":"qa-75b1f5bc0aa7","displayName":"QA 75b1f5bc0aa7","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.947507651Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-642a74f7-b167-4dc0-a356-08fa463cc1bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-642a74f7-b167-4dc0-a356-08fa463cc1bc
Content-Type: application/json

--- request body ---
{"handle":"qa-622b2fc37291","password":"****"}

--- response: 200 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-642a74f7-b167-4dc0-a356-08fa463cc1bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_283a7638-7db1-47d1-9a1b-b1b86d77ab9c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b570ed88-d1db-4171-8991-b2af09402d90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b570ed88-d1db-4171-8991-b2af09402d90
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-75b1f5bc0aa7","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b570ed88-d1db-4171-8991-b2af09402d90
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
Location: /v1/conversations/cnv_20aef59a-ea2e-4f79-abf8-32b24af9dd52
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_20aef59a-ea2e-4f79-abf8-32b24af9dd52","subject":"Error contract","status":"open","region":"eu","participants":["qa-622b2fc37291","qa-75b1f5bc0aa7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.036152758Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_20aef59a-ea2e-4f79-abf8-32b24af9dd52/read
correlation: qa-2801acd4-3e60-4bf1-adff-f969b15a5504

--- request headers ---
Accept: application/json
X-Fault-Key: 97ccafcb-39ec-4a98-93bc-8d24304802ac
X-Fault: unavailable-once
X-Correlation-Id: qa-2801acd4-3e60-4bf1-adff-f969b15a5504
Content-Type: application/json

--- response: 503 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2801acd4-3e60-4bf1-adff-f969b15a5504
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_20aef59a-ea2e-4f79-abf8-32b24af9dd52/read","correlationId":"qa-2801acd4-3e60-4bf1-adff-f969b15a5504"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5335949e-d6ea-45d5-9ac0-130f6a2afd1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5335949e-d6ea-45d5-9ac0-130f6a2afd1e
Content-Type: application/json

--- request body ---
{"handle":"qa-75b1f5bc0aa7","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-5335949e-d6ea-45d5-9ac0-130f6a2afd1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_44bdd895-96d3-472f-ade5-216acb51a591"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d391921-7470-4929-9cfa-e59b6841bc98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d391921-7470-4929-9cfa-e59b6841bc98
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d391921-7470-4929-9cfa-e59b6841bc98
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
correlation: qa-b3857643-92f8-42e9-8026-17f5c870d88e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3857643-92f8-42e9-8026-17f5c870d88e
Content-Type: application/json

--- request body ---
{"handle":"qa-75b1f5bc0aa7","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3857643-92f8-42e9-8026-17f5c870d88e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3857643-92f8-42e9-8026-17f5c870d88e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-34630ae4-482b-4c00-b918-c0f5dd5263c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34630ae4-482b-4c00-b918-c0f5dd5263c0
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-34630ae4-482b-4c00-b918-c0f5dd5263c0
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
correlation: qa-8f67f52d-ae65-4bd4-800b-d97b48973d6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f67f52d-ae65-4bd4-800b-d97b48973d6e
Content-Type: application/json

--- request body ---
{"handle":"qa-622b2fc37291","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f67f52d-ae65-4bd4-800b-d97b48973d6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f67f52d-ae65-4bd4-800b-d97b48973d6e"}
```

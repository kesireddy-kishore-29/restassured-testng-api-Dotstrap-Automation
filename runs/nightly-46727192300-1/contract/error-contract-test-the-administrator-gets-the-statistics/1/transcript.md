# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-ac593b01-10b7-4841-b617-f2dc6cbc1e0c` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-d9d064b8-9c97-4fc3-90c6-ede293775220` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-e544c2c9-1484-4fe2-ad39-dcf2ab72dd45` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-262d1e8c-3094-4d4f-bd26-bfdd656353a7` |
| 5 | `POST /v1/auth/token` | 200 | 49 | `qa-1232f039-dc98-4605-af4b-100087c1076e` |
| 6 | `GET /v1/admin/stats` | 200 | 16 | `qa-f93f3dae-0526-4bdc-bac9-fa388df4773f` |
| 7 | `POST /v1/auth/token` | 200 | 26 | `qa-acfe6b7f-e465-4861-bb9c-dd3030e28584` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-9bd94fe7-2638-47b8-b31c-9d9980dae494` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-a18c93c8-82f6-4a71-9a5f-2b2e9a4f18d1` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-a0a6eaf2-2fc0-4541-b281-584332b0019b` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-357aa38f-94d9-4561-bb2b-65f6b284abc4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ac593b01-10b7-4841-b617-f2dc6cbc1e0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac593b01-10b7-4841-b617-f2dc6cbc1e0c
Content-Type: application/json

--- request body ---
{"handle":"qa-09fb718b4db4","displayName":"QA 09fb718b4db4","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac593b01-10b7-4841-b617-f2dc6cbc1e0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 5
Location: /v1/accounts/qa-09fb718b4db4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12b8d169-8546-42db-a7b3-39e0e19dd725","handle":"qa-09fb718b4db4","displayName":"QA 09fb718b4db4","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.876837568Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d9d064b8-9c97-4fc3-90c6-ede293775220

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9d064b8-9c97-4fc3-90c6-ede293775220
Content-Type: application/json

--- request body ---
{"handle":"qa-ead3ee7f06aa","displayName":"QA ead3ee7f06aa","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9d064b8-9c97-4fc3-90c6-ede293775220
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 5
Location: /v1/accounts/qa-ead3ee7f06aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54553c61-6473-4c7e-9606-fc84896213cd","handle":"qa-ead3ee7f06aa","displayName":"QA ead3ee7f06aa","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.908495417Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e544c2c9-1484-4fe2-ad39-dcf2ab72dd45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e544c2c9-1484-4fe2-ad39-dcf2ab72dd45
Content-Type: application/json

--- request body ---
{"handle":"qa-09fb718b4db4","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e544c2c9-1484-4fe2-ad39-dcf2ab72dd45
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12b8d169-8546-42db-a7b3-39e0e19dd725"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-262d1e8c-3094-4d4f-bd26-bfdd656353a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-262d1e8c-3094-4d4f-bd26-bfdd656353a7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ead3ee7f06aa","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-262d1e8c-3094-4d4f-bd26-bfdd656353a7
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
Location: /v1/conversations/cnv_3930b1b9-3613-4b05-ac5b-9050776eec00
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3930b1b9-3613-4b05-ac5b-9050776eec00","subject":"Error contract","status":"open","region":"eu","participants":["qa-09fb718b4db4","qa-ead3ee7f06aa"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.971554500Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-1232f039-dc98-4605-af4b-100087c1076e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1232f039-dc98-4605-af4b-100087c1076e
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-1232f039-dc98-4605-af4b-100087c1076e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d14befae-fb46-4b20-b734-04a6d52bdb4f"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-f93f3dae-0526-4bdc-bac9-fa388df4773f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f93f3dae-0526-4bdc-bac9-fa388df4773f
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f93f3dae-0526-4bdc-bac9-fa388df4773f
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
Content-Length: 46

{"accounts":9,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-acfe6b7f-e465-4861-bb9c-dd3030e28584

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acfe6b7f-e465-4861-bb9c-dd3030e28584
Content-Type: application/json

--- request body ---
{"handle":"qa-ead3ee7f06aa","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-acfe6b7f-e465-4861-bb9c-dd3030e28584
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54553c61-6473-4c7e-9606-fc84896213cd"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9bd94fe7-2638-47b8-b31c-9d9980dae494

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bd94fe7-2638-47b8-b31c-9d9980dae494
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9bd94fe7-2638-47b8-b31c-9d9980dae494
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a18c93c8-82f6-4a71-9a5f-2b2e9a4f18d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a18c93c8-82f6-4a71-9a5f-2b2e9a4f18d1
Content-Type: application/json

--- request body ---
{"handle":"qa-ead3ee7f06aa","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a18c93c8-82f6-4a71-9a5f-2b2e9a4f18d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a18c93c8-82f6-4a71-9a5f-2b2e9a4f18d1"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0a6eaf2-2fc0-4541-b281-584332b0019b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0a6eaf2-2fc0-4541-b281-584332b0019b
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0a6eaf2-2fc0-4541-b281-584332b0019b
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-357aa38f-94d9-4561-bb2b-65f6b284abc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-357aa38f-94d9-4561-bb2b-65f6b284abc4
Content-Type: application/json

--- request body ---
{"handle":"qa-09fb718b4db4","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-357aa38f-94d9-4561-bb2b-65f6b284abc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-357aa38f-94d9-4561-bb2b-65f6b284abc4"}
```

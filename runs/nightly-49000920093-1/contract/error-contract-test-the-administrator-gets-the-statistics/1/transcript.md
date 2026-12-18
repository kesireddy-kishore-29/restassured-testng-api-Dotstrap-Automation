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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-2c1612b7-1fd7-4171-b0d9-8fa38baee9df` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-a4897509-4193-473c-be3c-a38acfa8ee35` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-09cab0a9-e64f-4a7f-a6b0-5be9d5e542a6` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-9c1002c0-cade-4b24-b225-0d9bdfa789e7` |
| 5 | `POST /v1/auth/token` | 200 | 8 | `qa-2ed6bb5f-6fb7-49d1-8fd2-8ce0c7d06379` |
| 6 | `GET /v1/admin/stats` | 200 | 5 | `qa-e115c6b5-eef4-4aef-8fe7-95647c1b0a64` |
| 7 | `POST /v1/auth/token` | 200 | 9 | `qa-1c3dc007-f5c3-4454-a8af-7bfd6d5540a4` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2ec6d8e8-7f1d-4a96-adc2-2d78f9990ce6` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-e33a7c04-859d-4ab7-84a7-239002dee581` |
| 10 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-4633e07d-7ffe-4699-8196-43366948d68d` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-69186143-c2af-42e2-ace7-98ee21df59db` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2c1612b7-1fd7-4171-b0d9-8fa38baee9df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c1612b7-1fd7-4171-b0d9-8fa38baee9df
Content-Type: application/json

--- request body ---
{"handle":"qa-ed709b422da1","displayName":"QA ed709b422da1","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c1612b7-1fd7-4171-b0d9-8fa38baee9df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Location: /v1/accounts/qa-ed709b422da1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6653419b-4968-4c4d-b124-b1e884996852","handle":"qa-ed709b422da1","displayName":"QA ed709b422da1","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.366605524Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a4897509-4193-473c-be3c-a38acfa8ee35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4897509-4193-473c-be3c-a38acfa8ee35
Content-Type: application/json

--- request body ---
{"handle":"qa-9d4f6162cc52","displayName":"QA 9d4f6162cc52","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4897509-4193-473c-be3c-a38acfa8ee35
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Location: /v1/accounts/qa-9d4f6162cc52
X-Served-Region: eu
Content-Length: 181

{"id":"acc_363ba1b5-c4b9-4310-b6f5-4da6a653ed31","handle":"qa-9d4f6162cc52","displayName":"QA 9d4f6162cc52","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.395339712Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-09cab0a9-e64f-4a7f-a6b0-5be9d5e542a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09cab0a9-e64f-4a7f-a6b0-5be9d5e542a6
Content-Type: application/json

--- request body ---
{"handle":"qa-ed709b422da1","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-09cab0a9-e64f-4a7f-a6b0-5be9d5e542a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6653419b-4968-4c4d-b124-b1e884996852"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9c1002c0-cade-4b24-b225-0d9bdfa789e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c1002c0-cade-4b24-b225-0d9bdfa789e7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9d4f6162cc52","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c1002c0-cade-4b24-b225-0d9bdfa789e7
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
Location: /v1/conversations/cnv_23f86619-bf3f-4ccb-8374-5e55a62125c0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_23f86619-bf3f-4ccb-8374-5e55a62125c0","subject":"Error contract","status":"open","region":"eu","participants":["qa-ed709b422da1","qa-9d4f6162cc52"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:11.434211392Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2ed6bb5f-6fb7-49d1-8fd2-8ce0c7d06379

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ed6bb5f-6fb7-49d1-8fd2-8ce0c7d06379
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ed6bb5f-6fb7-49d1-8fd2-8ce0c7d06379
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1618ac33-b3f5-44c8-bc89-f18742bbb72c"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-e115c6b5-eef4-4aef-8fe7-95647c1b0a64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e115c6b5-eef4-4aef-8fe7-95647c1b0a64
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e115c6b5-eef4-4aef-8fe7-95647c1b0a64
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
correlation: qa-1c3dc007-f5c3-4454-a8af-7bfd6d5540a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c3dc007-f5c3-4454-a8af-7bfd6d5540a4
Content-Type: application/json

--- request body ---
{"handle":"qa-9d4f6162cc52","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c3dc007-f5c3-4454-a8af-7bfd6d5540a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_363ba1b5-c4b9-4310-b6f5-4da6a653ed31"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2ec6d8e8-7f1d-4a96-adc2-2d78f9990ce6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ec6d8e8-7f1d-4a96-adc2-2d78f9990ce6
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2ec6d8e8-7f1d-4a96-adc2-2d78f9990ce6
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
correlation: qa-e33a7c04-859d-4ab7-84a7-239002dee581

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e33a7c04-859d-4ab7-84a7-239002dee581
Content-Type: application/json

--- request body ---
{"handle":"qa-9d4f6162cc52","password":"****"}

--- response: 401 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e33a7c04-859d-4ab7-84a7-239002dee581
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e33a7c04-859d-4ab7-84a7-239002dee581"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4633e07d-7ffe-4699-8196-43366948d68d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4633e07d-7ffe-4699-8196-43366948d68d
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4633e07d-7ffe-4699-8196-43366948d68d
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
correlation: qa-69186143-c2af-42e2-ace7-98ee21df59db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69186143-c2af-42e2-ace7-98ee21df59db
Content-Type: application/json

--- request body ---
{"handle":"qa-ed709b422da1","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69186143-c2af-42e2-ace7-98ee21df59db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69186143-c2af-42e2-ace7-98ee21df59db"}
```

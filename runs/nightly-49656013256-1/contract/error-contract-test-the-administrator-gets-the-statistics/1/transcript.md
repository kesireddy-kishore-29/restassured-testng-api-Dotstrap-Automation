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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-50cfc109-283c-43f7-8312-7552a602e73c` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-584d25ae-bb28-4086-b87c-f99fee0a51ac` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-6be25ab4-1932-47bf-8370-22e047444235` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-2cd0f17a-ddf4-44b8-8427-44da2e18b2c5` |
| 5 | `POST /v1/auth/token` | 200 | 34 | `qa-8b91980d-185e-4f38-ae34-a5d286f1db70` |
| 6 | `GET /v1/admin/stats` | 200 | 21 | `qa-4395cf98-2e78-47a9-8aa9-1336ca50c78e` |
| 7 | `POST /v1/auth/token` | 200 | 14 | `qa-f00ddc30-7787-4cc0-a833-8de634e9ff85` |
| 8 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-d8280bfa-17be-413f-abe2-ce0fb34d29b6` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-a281840c-8b3c-4bd3-a0ad-a9514150527f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f26435b5-336b-4d27-b017-99fe04934f61` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-24502dd2-22e1-499c-aef1-9cefb1e156f2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-50cfc109-283c-43f7-8312-7552a602e73c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50cfc109-283c-43f7-8312-7552a602e73c
Content-Type: application/json

--- request body ---
{"handle":"qa-bab3a04ada92","displayName":"QA bab3a04ada92","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-50cfc109-283c-43f7-8312-7552a602e73c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Location: /v1/accounts/qa-bab3a04ada92
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12e88909-434c-4e54-a7d6-118a7a228c03","handle":"qa-bab3a04ada92","displayName":"QA bab3a04ada92","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.393100771Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-584d25ae-bb28-4086-b87c-f99fee0a51ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-584d25ae-bb28-4086-b87c-f99fee0a51ac
Content-Type: application/json

--- request body ---
{"handle":"qa-8bd12ab3697f","displayName":"QA 8bd12ab3697f","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-584d25ae-bb28-4086-b87c-f99fee0a51ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Location: /v1/accounts/qa-8bd12ab3697f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c1086dfe-c0bb-45d9-9deb-781ece0d65a6","handle":"qa-8bd12ab3697f","displayName":"QA 8bd12ab3697f","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.422436165Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6be25ab4-1932-47bf-8370-22e047444235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6be25ab4-1932-47bf-8370-22e047444235
Content-Type: application/json

--- request body ---
{"handle":"qa-bab3a04ada92","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-6be25ab4-1932-47bf-8370-22e047444235
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12e88909-434c-4e54-a7d6-118a7a228c03"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2cd0f17a-ddf4-44b8-8427-44da2e18b2c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd0f17a-ddf4-44b8-8427-44da2e18b2c5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8bd12ab3697f","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cd0f17a-ddf4-44b8-8427-44da2e18b2c5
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
Location: /v1/conversations/cnv_f1cc273f-369c-4290-9b51-f5f2bc1f9708
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f1cc273f-369c-4290-9b51-f5f2bc1f9708","subject":"Error contract","status":"open","region":"eu","participants":["qa-bab3a04ada92","qa-8bd12ab3697f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:33.482836012Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-8b91980d-185e-4f38-ae34-a5d286f1db70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b91980d-185e-4f38-ae34-a5d286f1db70
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b91980d-185e-4f38-ae34-a5d286f1db70
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f932a750-2411-4e81-ad0d-0ee1381b1f10"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-4395cf98-2e78-47a9-8aa9-1336ca50c78e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4395cf98-2e78-47a9-8aa9-1336ca50c78e
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4395cf98-2e78-47a9-8aa9-1336ca50c78e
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
correlation: qa-f00ddc30-7787-4cc0-a833-8de634e9ff85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f00ddc30-7787-4cc0-a833-8de634e9ff85
Content-Type: application/json

--- request body ---
{"handle":"qa-8bd12ab3697f","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f00ddc30-7787-4cc0-a833-8de634e9ff85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1086dfe-c0bb-45d9-9deb-781ece0d65a6"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d8280bfa-17be-413f-abe2-ce0fb34d29b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8280bfa-17be-413f-abe2-ce0fb34d29b6
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d8280bfa-17be-413f-abe2-ce0fb34d29b6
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
correlation: qa-a281840c-8b3c-4bd3-a0ad-a9514150527f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a281840c-8b3c-4bd3-a0ad-a9514150527f
Content-Type: application/json

--- request body ---
{"handle":"qa-8bd12ab3697f","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a281840c-8b3c-4bd3-a0ad-a9514150527f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a281840c-8b3c-4bd3-a0ad-a9514150527f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f26435b5-336b-4d27-b017-99fe04934f61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f26435b5-336b-4d27-b017-99fe04934f61
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f26435b5-336b-4d27-b017-99fe04934f61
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
correlation: qa-24502dd2-22e1-499c-aef1-9cefb1e156f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24502dd2-22e1-499c-aef1-9cefb1e156f2
Content-Type: application/json

--- request body ---
{"handle":"qa-bab3a04ada92","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-24502dd2-22e1-499c-aef1-9cefb1e156f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-24502dd2-22e1-499c-aef1-9cefb1e156f2"}
```

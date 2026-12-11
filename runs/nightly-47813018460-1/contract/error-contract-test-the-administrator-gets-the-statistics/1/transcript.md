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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-97988e60-9c0c-42f7-a598-deacc7378950` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-87423235-9b08-44a6-b4e8-23ba522463cb` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-a58d7b48-64c1-4819-96c1-91a56eae70cf` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-980350c9-41e6-4496-b264-c3e2b0604b10` |
| 5 | `POST /v1/auth/token` | 200 | 17 | `qa-b5cc0d0b-d020-48e4-8560-daa9c852abf3` |
| 6 | `GET /v1/admin/stats` | 200 | 10 | `qa-d8bce9a0-f5ab-431d-a783-1fff99df13d9` |
| 7 | `POST /v1/auth/token` | 200 | 18 | `qa-430f5300-83d8-406b-9d2c-1ead895e6299` |
| 8 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-c5b881ba-ad23-479a-85cf-7cb2ecf0f33f` |
| 9 | `POST /v1/auth/token` | 401 | 13 | `qa-ecc96018-2ef1-4e7e-8774-3f291e26b065` |
| 10 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-bd5dcb87-c2ae-40cc-ae6b-1b61252b9290` |
| 11 | `POST /v1/auth/token` | 401 | 25 | `qa-c4d045b0-3f23-4828-9d52-0572fb25e8a6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-97988e60-9c0c-42f7-a598-deacc7378950

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97988e60-9c0c-42f7-a598-deacc7378950
Content-Type: application/json

--- request body ---
{"handle":"qa-95a6524a2909","displayName":"QA 95a6524a2909","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-97988e60-9c0c-42f7-a598-deacc7378950
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 6
Location: /v1/accounts/qa-95a6524a2909
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0fa79f3d-e5b7-4e76-8e81-2fffe7da011a","handle":"qa-95a6524a2909","displayName":"QA 95a6524a2909","region":"eu","role":"user","createdAt":"2026-12-07T11:44:53.019736788Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-87423235-9b08-44a6-b4e8-23ba522463cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87423235-9b08-44a6-b4e8-23ba522463cb
Content-Type: application/json

--- request body ---
{"handle":"qa-52b976e80fe8","displayName":"QA 52b976e80fe8","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-87423235-9b08-44a6-b4e8-23ba522463cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 6
Location: /v1/accounts/qa-52b976e80fe8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee56a00c-a93f-4574-adc9-36e63205e2e6","handle":"qa-52b976e80fe8","displayName":"QA 52b976e80fe8","region":"eu","role":"user","createdAt":"2026-12-07T11:44:53.040772817Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a58d7b48-64c1-4819-96c1-91a56eae70cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a58d7b48-64c1-4819-96c1-91a56eae70cf
Content-Type: application/json

--- request body ---
{"handle":"qa-95a6524a2909","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a58d7b48-64c1-4819-96c1-91a56eae70cf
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0fa79f3d-e5b7-4e76-8e81-2fffe7da011a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-980350c9-41e6-4496-b264-c3e2b0604b10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-980350c9-41e6-4496-b264-c3e2b0604b10
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-52b976e80fe8","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-980350c9-41e6-4496-b264-c3e2b0604b10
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
Location: /v1/conversations/cnv_4ade6e0f-3491-477d-ba6b-284d44805f3d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4ade6e0f-3491-477d-ba6b-284d44805f3d","subject":"Error contract","status":"open","region":"eu","participants":["qa-95a6524a2909","qa-52b976e80fe8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:53.101876463Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b5cc0d0b-d020-48e4-8560-daa9c852abf3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5cc0d0b-d020-48e4-8560-daa9c852abf3
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5cc0d0b-d020-48e4-8560-daa9c852abf3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f53dc4b-bc7c-4b21-9791-188e723f86e3"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-d8bce9a0-f5ab-431d-a783-1fff99df13d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8bce9a0-f5ab-431d-a783-1fff99df13d9
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8bce9a0-f5ab-431d-a783-1fff99df13d9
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

{"accounts":5,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-430f5300-83d8-406b-9d2c-1ead895e6299

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-430f5300-83d8-406b-9d2c-1ead895e6299
Content-Type: application/json

--- request body ---
{"handle":"qa-52b976e80fe8","password":"****"}

--- response: 200 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-430f5300-83d8-406b-9d2c-1ead895e6299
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee56a00c-a93f-4574-adc9-36e63205e2e6"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c5b881ba-ad23-479a-85cf-7cb2ecf0f33f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5b881ba-ad23-479a-85cf-7cb2ecf0f33f
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c5b881ba-ad23-479a-85cf-7cb2ecf0f33f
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
correlation: qa-ecc96018-2ef1-4e7e-8774-3f291e26b065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc96018-2ef1-4e7e-8774-3f291e26b065
Content-Type: application/json

--- request body ---
{"handle":"qa-52b976e80fe8","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecc96018-2ef1-4e7e-8774-3f291e26b065
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ecc96018-2ef1-4e7e-8774-3f291e26b065"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd5dcb87-c2ae-40cc-ae6b-1b61252b9290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd5dcb87-c2ae-40cc-ae6b-1b61252b9290
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bd5dcb87-c2ae-40cc-ae6b-1b61252b9290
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
correlation: qa-c4d045b0-3f23-4828-9d52-0572fb25e8a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4d045b0-3f23-4828-9d52-0572fb25e8a6
Content-Type: application/json

--- request body ---
{"handle":"qa-95a6524a2909","password":"****"}

--- response: 401 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4d045b0-3f23-4828-9d52-0572fb25e8a6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c4d045b0-3f23-4828-9d52-0572fb25e8a6"}
```

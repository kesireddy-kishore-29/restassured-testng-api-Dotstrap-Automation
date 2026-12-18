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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-c56884db-1de4-4dba-8020-4e8aaaf53b76` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-0f7d2cd4-70a2-4b1b-95d1-8ff53033d440` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-3bf4cedf-27a6-441e-8206-8674ddfd8e31` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-0ad45695-4d47-4235-a86c-41d89380b2cf` |
| 5 | `POST /v1/auth/token` | 200 | 14 | `qa-3bd4f2e2-9c9c-4948-9335-10e2facb98c4` |
| 6 | `GET /v1/admin/stats` | 200 | 14 | `qa-4c722fd5-684e-4094-8317-17ce9ebfd1b6` |
| 7 | `POST /v1/auth/token` | 200 | 34 | `qa-40dc84dd-fa79-48ba-a789-ee8178e4beff` |
| 8 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-a57fafb9-de03-4bf6-8277-8a7d84da6479` |
| 9 | `POST /v1/auth/token` | 401 | 26 | `qa-75978752-bb58-4e39-910b-05eb55142290` |
| 10 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-bddfea3e-f641-47c3-9bc9-ddaa6478a761` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-527f7cd8-5557-4cb7-93f4-82cef0754a23` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c56884db-1de4-4dba-8020-4e8aaaf53b76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c56884db-1de4-4dba-8020-4e8aaaf53b76
Content-Type: application/json

--- request body ---
{"handle":"qa-594cd213339e","displayName":"QA 594cd213339e","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c56884db-1de4-4dba-8020-4e8aaaf53b76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Location: /v1/accounts/qa-594cd213339e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b385c259-b701-4001-8668-b61a9d92d517","handle":"qa-594cd213339e","displayName":"QA 594cd213339e","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.685483256Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0f7d2cd4-70a2-4b1b-95d1-8ff53033d440

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f7d2cd4-70a2-4b1b-95d1-8ff53033d440
Content-Type: application/json

--- request body ---
{"handle":"qa-ba7ef3513d6c","displayName":"QA ba7ef3513d6c","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f7d2cd4-70a2-4b1b-95d1-8ff53033d440
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Location: /v1/accounts/qa-ba7ef3513d6c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_633721ba-a328-4de1-8055-3fe00ad96c53","handle":"qa-ba7ef3513d6c","displayName":"QA ba7ef3513d6c","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.718980577Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3bf4cedf-27a6-441e-8206-8674ddfd8e31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bf4cedf-27a6-441e-8206-8674ddfd8e31
Content-Type: application/json

--- request body ---
{"handle":"qa-594cd213339e","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bf4cedf-27a6-441e-8206-8674ddfd8e31
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b385c259-b701-4001-8668-b61a9d92d517"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0ad45695-4d47-4235-a86c-41d89380b2cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ad45695-4d47-4235-a86c-41d89380b2cf
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ba7ef3513d6c","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ad45695-4d47-4235-a86c-41d89380b2cf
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
Location: /v1/conversations/cnv_30daa126-8fe4-42ab-b7eb-c35a3102821e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_30daa126-8fe4-42ab-b7eb-c35a3102821e","subject":"Error contract","status":"open","region":"eu","participants":["qa-594cd213339e","qa-ba7ef3513d6c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.768254239Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-3bd4f2e2-9c9c-4948-9335-10e2facb98c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bd4f2e2-9c9c-4948-9335-10e2facb98c4
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bd4f2e2-9c9c-4948-9335-10e2facb98c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_acc73163-7dcd-4ec6-975b-865a82b82477"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-4c722fd5-684e-4094-8317-17ce9ebfd1b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c722fd5-684e-4094-8317-17ce9ebfd1b6
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c722fd5-684e-4094-8317-17ce9ebfd1b6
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

{"accounts":7,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-40dc84dd-fa79-48ba-a789-ee8178e4beff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40dc84dd-fa79-48ba-a789-ee8178e4beff
Content-Type: application/json

--- request body ---
{"handle":"qa-ba7ef3513d6c","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-40dc84dd-fa79-48ba-a789-ee8178e4beff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_633721ba-a328-4de1-8055-3fe00ad96c53"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a57fafb9-de03-4bf6-8277-8a7d84da6479

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a57fafb9-de03-4bf6-8277-8a7d84da6479
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a57fafb9-de03-4bf6-8277-8a7d84da6479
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
correlation: qa-75978752-bb58-4e39-910b-05eb55142290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75978752-bb58-4e39-910b-05eb55142290
Content-Type: application/json

--- request body ---
{"handle":"qa-ba7ef3513d6c","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-75978752-bb58-4e39-910b-05eb55142290
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-75978752-bb58-4e39-910b-05eb55142290"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bddfea3e-f641-47c3-9bc9-ddaa6478a761

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bddfea3e-f641-47c3-9bc9-ddaa6478a761
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bddfea3e-f641-47c3-9bc9-ddaa6478a761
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
correlation: qa-527f7cd8-5557-4cb7-93f4-82cef0754a23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-527f7cd8-5557-4cb7-93f4-82cef0754a23
Content-Type: application/json

--- request body ---
{"handle":"qa-594cd213339e","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-527f7cd8-5557-4cb7-93f4-82cef0754a23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-527f7cd8-5557-4cb7-93f4-82cef0754a23"}
```

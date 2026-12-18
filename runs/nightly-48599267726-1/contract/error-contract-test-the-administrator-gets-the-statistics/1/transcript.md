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
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-f6c8febb-74a1-4960-a32c-8ce73f8273f7` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-8ab33873-3e29-4203-bd7a-ee97b49b0467` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-64587ae3-91f1-44ab-95b6-f191548a4bdd` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-a7ffcff5-4274-4473-b5c5-3a75a8d2e86d` |
| 5 | `POST /v1/auth/token` | 200 | 22 | `qa-9fe710ae-27eb-43aa-8128-33985e613f4f` |
| 6 | `GET /v1/admin/stats` | 200 | 17 | `qa-25eaf4a5-8735-4018-99fe-daad8d9ae100` |
| 7 | `POST /v1/auth/token` | 200 | 27 | `qa-d7641724-f822-41dd-8959-038c5de758ba` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-eb7aa2c3-2f66-48e6-b56e-80e8ad2a7430` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-1beeb504-b7b2-4b77-9753-c5b57c5053b7` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a857f953-3b79-4fdd-9eac-04ffb8ee84f8` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-f7a65bd5-4ca3-4900-b64e-1b180a59f471` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f6c8febb-74a1-4960-a32c-8ce73f8273f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6c8febb-74a1-4960-a32c-8ce73f8273f7
Content-Type: application/json

--- request body ---
{"handle":"qa-d863a1466168","displayName":"QA d863a1466168","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6c8febb-74a1-4960-a32c-8ce73f8273f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Location: /v1/accounts/qa-d863a1466168
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8c02182a-33f1-4bcd-a49b-e8712461ba2e","handle":"qa-d863a1466168","displayName":"QA d863a1466168","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.289844646Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8ab33873-3e29-4203-bd7a-ee97b49b0467

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ab33873-3e29-4203-bd7a-ee97b49b0467
Content-Type: application/json

--- request body ---
{"handle":"qa-c8612b6a9ca0","displayName":"QA c8612b6a9ca0","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ab33873-3e29-4203-bd7a-ee97b49b0467
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Location: /v1/accounts/qa-c8612b6a9ca0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bcaafc1c-2fe1-4393-bbaa-4e57b8f455f6","handle":"qa-c8612b6a9ca0","displayName":"QA c8612b6a9ca0","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.312201273Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-64587ae3-91f1-44ab-95b6-f191548a4bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64587ae3-91f1-44ab-95b6-f191548a4bdd
Content-Type: application/json

--- request body ---
{"handle":"qa-d863a1466168","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-64587ae3-91f1-44ab-95b6-f191548a4bdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8c02182a-33f1-4bcd-a49b-e8712461ba2e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a7ffcff5-4274-4473-b5c5-3a75a8d2e86d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7ffcff5-4274-4473-b5c5-3a75a8d2e86d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c8612b6a9ca0","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7ffcff5-4274-4473-b5c5-3a75a8d2e86d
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
Location: /v1/conversations/cnv_6b668429-556a-48c0-9b49-6979d078e1b3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6b668429-556a-48c0-9b49-6979d078e1b3","subject":"Error contract","status":"open","region":"eu","participants":["qa-d863a1466168","qa-c8612b6a9ca0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:23.394731824Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9fe710ae-27eb-43aa-8128-33985e613f4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fe710ae-27eb-43aa-8128-33985e613f4f
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-9fe710ae-27eb-43aa-8128-33985e613f4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_11d4419b-3c39-453f-94d1-67e2acdd8189"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-25eaf4a5-8735-4018-99fe-daad8d9ae100

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25eaf4a5-8735-4018-99fe-daad8d9ae100
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-25eaf4a5-8735-4018-99fe-daad8d9ae100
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
correlation: qa-d7641724-f822-41dd-8959-038c5de758ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7641724-f822-41dd-8959-038c5de758ba
Content-Type: application/json

--- request body ---
{"handle":"qa-c8612b6a9ca0","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7641724-f822-41dd-8959-038c5de758ba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bcaafc1c-2fe1-4393-bbaa-4e57b8f455f6"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb7aa2c3-2f66-48e6-b56e-80e8ad2a7430

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb7aa2c3-2f66-48e6-b56e-80e8ad2a7430
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb7aa2c3-2f66-48e6-b56e-80e8ad2a7430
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
correlation: qa-1beeb504-b7b2-4b77-9753-c5b57c5053b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1beeb504-b7b2-4b77-9753-c5b57c5053b7
Content-Type: application/json

--- request body ---
{"handle":"qa-c8612b6a9ca0","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1beeb504-b7b2-4b77-9753-c5b57c5053b7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1beeb504-b7b2-4b77-9753-c5b57c5053b7"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a857f953-3b79-4fdd-9eac-04ffb8ee84f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a857f953-3b79-4fdd-9eac-04ffb8ee84f8
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a857f953-3b79-4fdd-9eac-04ffb8ee84f8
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
correlation: qa-f7a65bd5-4ca3-4900-b64e-1b180a59f471

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7a65bd5-4ca3-4900-b64e-1b180a59f471
Content-Type: application/json

--- request body ---
{"handle":"qa-d863a1466168","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f7a65bd5-4ca3-4900-b64e-1b180a59f471
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f7a65bd5-4ca3-4900-b64e-1b180a59f471"}
```

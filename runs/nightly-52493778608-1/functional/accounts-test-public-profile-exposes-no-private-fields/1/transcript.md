# Transcript: Anyone signed in sees a public profile with no private fields

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#publicProfileExposesNoPrivateFields` |
| Features | FEAT-ACCT-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 319 | `qa-de695d0c-1d59-43b7-a638-b6f098e90824` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-17f36d9c-f84e-4a26-8880-255cea8c3d04` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-afe6fc4e-235f-45e3-bf78-fd8672a85a85` |
| 4 | `GET /v1/accounts/{handle}` | 200 | 35 | `qa-435b23a2-c8dc-4dd7-9300-893afded2e72` |
| 5 | `GET /v1/accounts/{handle}` | 200 | 15 | `qa-80ffe902-0f67-4d2d-ae6c-bc36291b5e7a` |
| 6 | `GET /v1/accounts/{handle}` | 200 | 14 | `qa-296a8b8d-efdd-417f-af5c-6fc638302b3c` |
| 7 | `POST /v1/auth/token` | 200 | 16 | `qa-fb1866de-92c3-48a4-9e04-51c638e1082b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ccee5e0c-3733-405d-ae51-87a2eaf1c4a7` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-8ef4010e-9bfa-4463-a92c-1955ed922aac` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-aaf2a01a-0081-4386-81de-d750c76d424b` |
| 11 | `POST /v1/auth/token` | 401 | 12 | `qa-e11ea05f-7b33-4e02-8164-0110dd000e04` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-de695d0c-1d59-43b7-a638-b6f098e90824

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de695d0c-1d59-43b7-a638-b6f098e90824
Content-Type: application/json

--- request body ---
{"handle":"qa-fffaa8358154","displayName":"QA fffaa8358154","password":"****","region":"eu"}

--- response: 201 in 319 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-de695d0c-1d59-43b7-a638-b6f098e90824
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-fffaa8358154
X-Served-Region: eu
Content-Length: 181

{"id":"acc_679ed8c6-38fa-4f45-9900-2b9680851e5d","handle":"qa-fffaa8358154","displayName":"QA fffaa8358154","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.325222930Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-17f36d9c-f84e-4a26-8880-255cea8c3d04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17f36d9c-f84e-4a26-8880-255cea8c3d04
Content-Type: application/json

--- request body ---
{"handle":"qa-eb4146cb08c9","displayName":"QA eb4146cb08c9","password":"****","region":"us"}

--- response: 201 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-17f36d9c-f84e-4a26-8880-255cea8c3d04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-eb4146cb08c9
X-Served-Region: us
Content-Length: 181

{"id":"acc_bef47097-8ce4-4862-9ff4-7d19d7fc9b97","handle":"qa-eb4146cb08c9","displayName":"QA eb4146cb08c9","region":"us","role":"user","createdAt":"2026-12-29T09:44:24.719259282Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-afe6fc4e-235f-45e3-bf78-fd8672a85a85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afe6fc4e-235f-45e3-bf78-fd8672a85a85
Content-Type: application/json

--- request body ---
{"handle":"qa-fffaa8358154","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-afe6fc4e-235f-45e3-bf78-fd8672a85a85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_679ed8c6-38fa-4f45-9900-2b9680851e5d"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-eb4146cb08c9
correlation: qa-435b23a2-c8dc-4dd7-9300-893afded2e72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-435b23a2-c8dc-4dd7-9300-893afded2e72
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-435b23a2-c8dc-4dd7-9300-893afded2e72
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
Content-Length: 74

{"handle":"qa-eb4146cb08c9","displayName":"QA eb4146cb08c9","region":"us"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-eb4146cb08c9
correlation: qa-80ffe902-0f67-4d2d-ae6c-bc36291b5e7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80ffe902-0f67-4d2d-ae6c-bc36291b5e7a
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-80ffe902-0f67-4d2d-ae6c-bc36291b5e7a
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
Content-Length: 74

{"handle":"qa-eb4146cb08c9","displayName":"QA eb4146cb08c9","region":"us"}
```

## 6. GET /v1/accounts/{handle}

```text
#6 GET http://localhost:7070/v1/accounts/qa-eb4146cb08c9
correlation: qa-296a8b8d-efdd-417f-af5c-6fc638302b3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-296a8b8d-efdd-417f-af5c-6fc638302b3c
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-296a8b8d-efdd-417f-af5c-6fc638302b3c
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
Content-Length: 74

{"handle":"qa-eb4146cb08c9","displayName":"QA eb4146cb08c9","region":"us"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-fb1866de-92c3-48a4-9e04-51c638e1082b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb1866de-92c3-48a4-9e04-51c638e1082b
Content-Type: application/json

--- request body ---
{"handle":"qa-eb4146cb08c9","password":"****"}

--- response: 200 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb1866de-92c3-48a4-9e04-51c638e1082b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bef47097-8ce4-4862-9ff4-7d19d7fc9b97"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ccee5e0c-3733-405d-ae51-87a2eaf1c4a7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccee5e0c-3733-405d-ae51-87a2eaf1c4a7
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ccee5e0c-3733-405d-ae51-87a2eaf1c4a7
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
X-Served-Region: us
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8ef4010e-9bfa-4463-a92c-1955ed922aac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ef4010e-9bfa-4463-a92c-1955ed922aac
Content-Type: application/json

--- request body ---
{"handle":"qa-eb4146cb08c9","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ef4010e-9bfa-4463-a92c-1955ed922aac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ef4010e-9bfa-4463-a92c-1955ed922aac"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aaf2a01a-0081-4386-81de-d750c76d424b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaf2a01a-0081-4386-81de-d750c76d424b
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aaf2a01a-0081-4386-81de-d750c76d424b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-e11ea05f-7b33-4e02-8164-0110dd000e04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e11ea05f-7b33-4e02-8164-0110dd000e04
Content-Type: application/json

--- request body ---
{"handle":"qa-fffaa8358154","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e11ea05f-7b33-4e02-8164-0110dd000e04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e11ea05f-7b33-4e02-8164-0110dd000e04"}
```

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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-0591f62a-12c5-4fbc-822c-988bb4e5310e` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-7af089fc-9667-435c-a50a-1d134caf2098` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-aa316165-de6b-4d82-bae3-37cfe353a538` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-39ed3a5d-765b-4d7e-9d38-6a3ce4ea2c12` |
| 5 | `POST /v1/auth/token` | 200 | 7 | `qa-2f58abe8-269b-40a3-8248-21bb5c195bfc` |
| 6 | `GET /v1/admin/stats` | 200 | 6 | `qa-624dd7b9-c91d-4fd3-8b0b-c51669356f0b` |
| 7 | `POST /v1/auth/token` | 200 | 19 | `qa-4d1c0351-1fdf-4254-ace4-9fb8de72ce38` |
| 8 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-ebe2deb1-5c7d-426a-8176-ad55dc92bea5` |
| 9 | `POST /v1/auth/token` | 401 | 7 | `qa-9df2747e-da5e-4a9f-a399-9e18c412dd9c` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-477346b4-ce79-45b8-b50f-539f74b8e99e` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-27a3d657-c68d-48b7-8a72-227a5e890568` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0591f62a-12c5-4fbc-822c-988bb4e5310e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0591f62a-12c5-4fbc-822c-988bb4e5310e
Content-Type: application/json

--- request body ---
{"handle":"qa-934d8bd3e3fc","displayName":"QA 934d8bd3e3fc","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0591f62a-12c5-4fbc-822c-988bb4e5310e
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
Location: /v1/accounts/qa-934d8bd3e3fc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3b8461db-4afa-4729-b035-e861772a283c","handle":"qa-934d8bd3e3fc","displayName":"QA 934d8bd3e3fc","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.249254966Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7af089fc-9667-435c-a50a-1d134caf2098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7af089fc-9667-435c-a50a-1d134caf2098
Content-Type: application/json

--- request body ---
{"handle":"qa-0a4cece8f1c4","displayName":"QA 0a4cece8f1c4","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7af089fc-9667-435c-a50a-1d134caf2098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Location: /v1/accounts/qa-0a4cece8f1c4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6cf14e6c-6d7f-49c2-a235-062d51967274","handle":"qa-0a4cece8f1c4","displayName":"QA 0a4cece8f1c4","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.268766092Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-aa316165-de6b-4d82-bae3-37cfe353a538

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa316165-de6b-4d82-bae3-37cfe353a538
Content-Type: application/json

--- request body ---
{"handle":"qa-934d8bd3e3fc","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa316165-de6b-4d82-bae3-37cfe353a538
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3b8461db-4afa-4729-b035-e861772a283c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-39ed3a5d-765b-4d7e-9d38-6a3ce4ea2c12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39ed3a5d-765b-4d7e-9d38-6a3ce4ea2c12
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0a4cece8f1c4","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-39ed3a5d-765b-4d7e-9d38-6a3ce4ea2c12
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
Location: /v1/conversations/cnv_19aa6f74-1760-4d4d-9102-006d3eacb986
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_19aa6f74-1760-4d4d-9102-006d3eacb986","subject":"Error contract","status":"open","region":"eu","participants":["qa-934d8bd3e3fc","qa-0a4cece8f1c4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:25.327641057Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2f58abe8-269b-40a3-8248-21bb5c195bfc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f58abe8-269b-40a3-8248-21bb5c195bfc
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f58abe8-269b-40a3-8248-21bb5c195bfc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_976b4d18-df17-4e17-bd29-a539c8220c91"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-624dd7b9-c91d-4fd3-8b0b-c51669356f0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-624dd7b9-c91d-4fd3-8b0b-c51669356f0b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-624dd7b9-c91d-4fd3-8b0b-c51669356f0b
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
correlation: qa-4d1c0351-1fdf-4254-ace4-9fb8de72ce38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d1c0351-1fdf-4254-ace4-9fb8de72ce38
Content-Type: application/json

--- request body ---
{"handle":"qa-0a4cece8f1c4","password":"****"}

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d1c0351-1fdf-4254-ace4-9fb8de72ce38
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6cf14e6c-6d7f-49c2-a235-062d51967274"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ebe2deb1-5c7d-426a-8176-ad55dc92bea5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebe2deb1-5c7d-426a-8176-ad55dc92bea5
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ebe2deb1-5c7d-426a-8176-ad55dc92bea5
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
correlation: qa-9df2747e-da5e-4a9f-a399-9e18c412dd9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9df2747e-da5e-4a9f-a399-9e18c412dd9c
Content-Type: application/json

--- request body ---
{"handle":"qa-0a4cece8f1c4","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9df2747e-da5e-4a9f-a399-9e18c412dd9c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9df2747e-da5e-4a9f-a399-9e18c412dd9c"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-477346b4-ce79-45b8-b50f-539f74b8e99e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-477346b4-ce79-45b8-b50f-539f74b8e99e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-477346b4-ce79-45b8-b50f-539f74b8e99e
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
correlation: qa-27a3d657-c68d-48b7-8a72-227a5e890568

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a3d657-c68d-48b7-8a72-227a5e890568
Content-Type: application/json

--- request body ---
{"handle":"qa-934d8bd3e3fc","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27a3d657-c68d-48b7-8a72-227a5e890568
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-27a3d657-c68d-48b7-8a72-227a5e890568"}
```

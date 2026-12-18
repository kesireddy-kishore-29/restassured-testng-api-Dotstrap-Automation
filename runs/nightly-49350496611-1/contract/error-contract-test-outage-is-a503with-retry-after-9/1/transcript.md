# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-726c187b-7c44-467e-b34e-9d292dcc318d` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-5ac685ac-6e86-45f1-8ce7-65564d1f0cc7` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-11ef93c7-89eb-4663-97df-3d18af829379` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-3baecb1f-9bf5-44cf-828f-533812db45fb` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 9 | `qa-5dd823c6-c9fa-4982-865a-14110cdbbe2b` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-d67f7aad-ece9-4eff-98db-75bcf20d987c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-c0e00962-f86d-4a7a-9363-9e03606bc914` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-df9704f6-18dc-4c71-880f-8cdfc3da8b2e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-775c8503-226c-4b98-b59f-a3e622e552c0` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-1349eaf6-f012-4dff-9cba-5282c2901955` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-726c187b-7c44-467e-b34e-9d292dcc318d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-726c187b-7c44-467e-b34e-9d292dcc318d
Content-Type: application/json

--- request body ---
{"handle":"qa-29bdf4cd3f55","displayName":"QA 29bdf4cd3f55","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-726c187b-7c44-467e-b34e-9d292dcc318d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Location: /v1/accounts/qa-29bdf4cd3f55
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c54c6a23-7dee-4691-b040-191735671590","handle":"qa-29bdf4cd3f55","displayName":"QA 29bdf4cd3f55","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.385577072Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5ac685ac-6e86-45f1-8ce7-65564d1f0cc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ac685ac-6e86-45f1-8ce7-65564d1f0cc7
Content-Type: application/json

--- request body ---
{"handle":"qa-d2ad7d749d85","displayName":"QA d2ad7d749d85","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ac685ac-6e86-45f1-8ce7-65564d1f0cc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Location: /v1/accounts/qa-d2ad7d749d85
X-Served-Region: eu
Content-Length: 181

{"id":"acc_175f8b85-8eef-4db5-87fb-4ba3521704ce","handle":"qa-d2ad7d749d85","displayName":"QA d2ad7d749d85","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.424161229Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-11ef93c7-89eb-4663-97df-3d18af829379

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11ef93c7-89eb-4663-97df-3d18af829379
Content-Type: application/json

--- request body ---
{"handle":"qa-29bdf4cd3f55","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-11ef93c7-89eb-4663-97df-3d18af829379
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c54c6a23-7dee-4691-b040-191735671590"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3baecb1f-9bf5-44cf-828f-533812db45fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3baecb1f-9bf5-44cf-828f-533812db45fb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d2ad7d749d85","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3baecb1f-9bf5-44cf-828f-533812db45fb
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
Location: /v1/conversations/cnv_591e4c03-d497-445a-9655-9eafd2894b2b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_591e4c03-d497-445a-9655-9eafd2894b2b","subject":"Error contract","status":"open","region":"eu","participants":["qa-29bdf4cd3f55","qa-d2ad7d749d85"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.498951747Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_591e4c03-d497-445a-9655-9eafd2894b2b/messages
correlation: qa-5dd823c6-c9fa-4982-865a-14110cdbbe2b

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 5c2787a2-db99-4c29-b749-1d937a85ab4d
X-Correlation-Id: qa-5dd823c6-c9fa-4982-865a-14110cdbbe2b
Content-Type: application/json

--- response: 503 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5dd823c6-c9fa-4982-865a-14110cdbbe2b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_591e4c03-d497-445a-9655-9eafd2894b2b/messages","correlationId":"qa-5dd823c6-c9fa-4982-865a-14110cdbbe2b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d67f7aad-ece9-4eff-98db-75bcf20d987c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d67f7aad-ece9-4eff-98db-75bcf20d987c
Content-Type: application/json

--- request body ---
{"handle":"qa-d2ad7d749d85","password":"****"}

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d67f7aad-ece9-4eff-98db-75bcf20d987c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_175f8b85-8eef-4db5-87fb-4ba3521704ce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c0e00962-f86d-4a7a-9363-9e03606bc914

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0e00962-f86d-4a7a-9363-9e03606bc914
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c0e00962-f86d-4a7a-9363-9e03606bc914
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
correlation: qa-df9704f6-18dc-4c71-880f-8cdfc3da8b2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df9704f6-18dc-4c71-880f-8cdfc3da8b2e
Content-Type: application/json

--- request body ---
{"handle":"qa-d2ad7d749d85","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df9704f6-18dc-4c71-880f-8cdfc3da8b2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df9704f6-18dc-4c71-880f-8cdfc3da8b2e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-775c8503-226c-4b98-b59f-a3e622e552c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-775c8503-226c-4b98-b59f-a3e622e552c0
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-775c8503-226c-4b98-b59f-a3e622e552c0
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
correlation: qa-1349eaf6-f012-4dff-9cba-5282c2901955

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1349eaf6-f012-4dff-9cba-5282c2901955
Content-Type: application/json

--- request body ---
{"handle":"qa-29bdf4cd3f55","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1349eaf6-f012-4dff-9cba-5282c2901955
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1349eaf6-f012-4dff-9cba-5282c2901955"}
```

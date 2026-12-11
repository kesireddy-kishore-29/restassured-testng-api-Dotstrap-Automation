# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 45 | `qa-18eb5eff-9cc2-4523-8f14-917ed9be03ea` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-f12f8fc7-5345-461d-a3ee-ccd8115bd992` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-5bd6332f-0871-4127-80b8-2cfa51624173` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-bab3c3e3-8000-4f58-8dbe-14228a00d7a4` |
| 5 | `POST /v1/accounts` | 503 | 18 | `qa-d75756c5-19b6-46fd-8a65-b9d23bba13aa` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-ee4d44ea-baa3-4eaa-8017-b93e08e4c5c0` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-690b8d28-32c9-455f-99fa-75d56ef18c57` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-a2a95893-807f-476f-981b-c5302e481bcf` |
| 9 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-21875fb7-d6ba-4862-8794-4722e41dc87e` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-93910e9d-0551-466c-80d4-d98ee376f2ff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-18eb5eff-9cc2-4523-8f14-917ed9be03ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18eb5eff-9cc2-4523-8f14-917ed9be03ea
Content-Type: application/json

--- request body ---
{"handle":"qa-b80fc37272bd","displayName":"QA b80fc37272bd","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-18eb5eff-9cc2-4523-8f14-917ed9be03ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-b80fc37272bd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a81f5749-3e0f-46d3-b4c8-0418bd73faf6","handle":"qa-b80fc37272bd","displayName":"QA b80fc37272bd","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.324975480Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f12f8fc7-5345-461d-a3ee-ccd8115bd992

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f12f8fc7-5345-461d-a3ee-ccd8115bd992
Content-Type: application/json

--- request body ---
{"handle":"qa-8b43ede3e2fe","displayName":"QA 8b43ede3e2fe","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-f12f8fc7-5345-461d-a3ee-ccd8115bd992
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Location: /v1/accounts/qa-8b43ede3e2fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a592f6f-d3d7-4b62-9f4b-86d06c4c8061","handle":"qa-8b43ede3e2fe","displayName":"QA 8b43ede3e2fe","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.409121075Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5bd6332f-0871-4127-80b8-2cfa51624173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bd6332f-0871-4127-80b8-2cfa51624173
Content-Type: application/json

--- request body ---
{"handle":"qa-b80fc37272bd","password":"****"}

--- response: 200 in 56 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bd6332f-0871-4127-80b8-2cfa51624173
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a81f5749-3e0f-46d3-b4c8-0418bd73faf6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bab3c3e3-8000-4f58-8dbe-14228a00d7a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bab3c3e3-8000-4f58-8dbe-14228a00d7a4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8b43ede3e2fe","subject":"Error contract","message":"Hi"}

--- response: 201 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-bab3c3e3-8000-4f58-8dbe-14228a00d7a4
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
Location: /v1/conversations/cnv_80073df5-6409-4e0f-8cfa-73a78250b4dd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_80073df5-6409-4e0f-8cfa-73a78250b4dd","subject":"Error contract","status":"open","region":"eu","participants":["qa-b80fc37272bd","qa-8b43ede3e2fe"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.554157048Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-d75756c5-19b6-46fd-8a65-b9d23bba13aa

--- request headers ---
Accept: application/json
X-Fault-Key: 626a13be-f643-445b-97fa-e2661267af7a
X-Fault: unavailable-once
X-Correlation-Id: qa-d75756c5-19b6-46fd-8a65-b9d23bba13aa
Content-Type: application/json

--- request body ---
{"handle":"qa-9b5c69b657ad","displayName":"QA 9b5c69b657ad","password":"****","region":"eu"}

--- response: 503 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d75756c5-19b6-46fd-8a65-b9d23bba13aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-d75756c5-19b6-46fd-8a65-b9d23bba13aa"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ee4d44ea-baa3-4eaa-8017-b93e08e4c5c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee4d44ea-baa3-4eaa-8017-b93e08e4c5c0
Content-Type: application/json

--- request body ---
{"handle":"qa-8b43ede3e2fe","password":"****"}

--- response: 200 in 50 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee4d44ea-baa3-4eaa-8017-b93e08e4c5c0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a592f6f-d3d7-4b62-9f4b-86d06c4c8061"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-690b8d28-32c9-455f-99fa-75d56ef18c57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-690b8d28-32c9-455f-99fa-75d56ef18c57
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-690b8d28-32c9-455f-99fa-75d56ef18c57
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
correlation: qa-a2a95893-807f-476f-981b-c5302e481bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2a95893-807f-476f-981b-c5302e481bcf
Content-Type: application/json

--- request body ---
{"handle":"qa-8b43ede3e2fe","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a2a95893-807f-476f-981b-c5302e481bcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 512
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a2a95893-807f-476f-981b-c5302e481bcf"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21875fb7-d6ba-4862-8794-4722e41dc87e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21875fb7-d6ba-4862-8794-4722e41dc87e
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21875fb7-d6ba-4862-8794-4722e41dc87e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-93910e9d-0551-466c-80d4-d98ee376f2ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93910e9d-0551-466c-80d4-d98ee376f2ff
Content-Type: application/json

--- request body ---
{"handle":"qa-b80fc37272bd","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93910e9d-0551-466c-80d4-d98ee376f2ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-93910e9d-0551-466c-80d4-d98ee376f2ff"}
```

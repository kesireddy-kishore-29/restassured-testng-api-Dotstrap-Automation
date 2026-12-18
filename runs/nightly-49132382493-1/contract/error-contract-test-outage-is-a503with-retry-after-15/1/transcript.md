# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-519ace6a-e922-4590-a8fd-1e10b521b2d4` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-547bdaa9-22a4-48cb-94b4-4a067dda3fe1` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-979e7fac-041e-4188-aba5-70489cc4d273` |
| 4 | `POST /v1/conversations` | 201 | 37 | `qa-98d54f89-437c-45d1-aa60-c0238d4b82c3` |
| 5 | `POST /v1/credits/purchases` | 503 | 20 | `qa-0a88665e-7fac-4897-979c-36278a6b8bb0` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-47139a35-b4a5-4cbe-95c2-d122bc837f76` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-29bb040d-f94a-4ef9-9893-a06925201f0e` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-e42fddf2-e86f-46b2-ae19-16d213972b71` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-aa56e685-7091-4200-b197-824c764960c9` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-55cfb24f-c378-4122-8f6b-a5e421a5bb43` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-519ace6a-e922-4590-a8fd-1e10b521b2d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-519ace6a-e922-4590-a8fd-1e10b521b2d4
Content-Type: application/json

--- request body ---
{"handle":"qa-4a24c6e70f9a","displayName":"QA 4a24c6e70f9a","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-519ace6a-e922-4590-a8fd-1e10b521b2d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Location: /v1/accounts/qa-4a24c6e70f9a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_27826be0-5229-4924-91ec-22bfecfd0d7e","handle":"qa-4a24c6e70f9a","displayName":"QA 4a24c6e70f9a","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.501618880Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-547bdaa9-22a4-48cb-94b4-4a067dda3fe1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-547bdaa9-22a4-48cb-94b4-4a067dda3fe1
Content-Type: application/json

--- request body ---
{"handle":"qa-7b7750dacd11","displayName":"QA 7b7750dacd11","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-547bdaa9-22a4-48cb-94b4-4a067dda3fe1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Location: /v1/accounts/qa-7b7750dacd11
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0488a77-2ebf-4e5a-b3e3-a1390a5fdf07","handle":"qa-7b7750dacd11","displayName":"QA 7b7750dacd11","region":"eu","role":"user","createdAt":"2026-12-13T16:11:41.561513331Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-979e7fac-041e-4188-aba5-70489cc4d273

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-979e7fac-041e-4188-aba5-70489cc4d273
Content-Type: application/json

--- request body ---
{"handle":"qa-4a24c6e70f9a","password":"****"}

--- response: 200 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-979e7fac-041e-4188-aba5-70489cc4d273
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_27826be0-5229-4924-91ec-22bfecfd0d7e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-98d54f89-437c-45d1-aa60-c0238d4b82c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98d54f89-437c-45d1-aa60-c0238d4b82c3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7b7750dacd11","subject":"Error contract","message":"Hi"}

--- response: 201 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-98d54f89-437c-45d1-aa60-c0238d4b82c3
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
Location: /v1/conversations/cnv_ee56b045-29a1-443e-a3da-c625b663bb32
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ee56b045-29a1-443e-a3da-c625b663bb32","subject":"Error contract","status":"open","region":"eu","participants":["qa-4a24c6e70f9a","qa-7b7750dacd11"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.668285777Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0a88665e-7fac-4897-979c-36278a6b8bb0

--- request headers ---
Accept: application/json
X-Fault-Key: f22e79a1-0006-4886-adb2-e662e9f4f6f5
X-Fault: unavailable-once
Idempotency-Key: qa-4ab52be1050b42268cd865e8e0698e20
X-Correlation-Id: qa-0a88665e-7fac-4897-979c-36278a6b8bb0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a88665e-7fac-4897-979c-36278a6b8bb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-0a88665e-7fac-4897-979c-36278a6b8bb0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-47139a35-b4a5-4cbe-95c2-d122bc837f76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47139a35-b4a5-4cbe-95c2-d122bc837f76
Content-Type: application/json

--- request body ---
{"handle":"qa-7b7750dacd11","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-47139a35-b4a5-4cbe-95c2-d122bc837f76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0488a77-2ebf-4e5a-b3e3-a1390a5fdf07"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-29bb040d-f94a-4ef9-9893-a06925201f0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29bb040d-f94a-4ef9-9893-a06925201f0e
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-29bb040d-f94a-4ef9-9893-a06925201f0e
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
correlation: qa-e42fddf2-e86f-46b2-ae19-16d213972b71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e42fddf2-e86f-46b2-ae19-16d213972b71
Content-Type: application/json

--- request body ---
{"handle":"qa-7b7750dacd11","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e42fddf2-e86f-46b2-ae19-16d213972b71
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e42fddf2-e86f-46b2-ae19-16d213972b71"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-aa56e685-7091-4200-b197-824c764960c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa56e685-7091-4200-b197-824c764960c9
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-aa56e685-7091-4200-b197-824c764960c9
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
correlation: qa-55cfb24f-c378-4122-8f6b-a5e421a5bb43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55cfb24f-c378-4122-8f6b-a5e421a5bb43
Content-Type: application/json

--- request body ---
{"handle":"qa-4a24c6e70f9a","password":"****"}

--- response: 401 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55cfb24f-c378-4122-8f6b-a5e421a5bb43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-55cfb24f-c378-4122-8f6b-a5e421a5bb43"}
```

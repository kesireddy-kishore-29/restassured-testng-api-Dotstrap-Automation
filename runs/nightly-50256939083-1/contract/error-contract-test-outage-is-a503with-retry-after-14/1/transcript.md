# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-b445a0e6-9263-4445-8639-f9d330d0fa4e` |
| 2 | `POST /v1/accounts` | 201 | 64 | `qa-aaadae02-111c-414a-b807-43593088672c` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-79e43a43-8fd0-459f-bc15-2f1ecbc0a403` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-633c08ee-85a7-4450-af79-b804803d6f5d` |
| 5 | `GET /v1/credits/ledger` | 503 | 16 | `qa-c9fbfe69-f477-4ccf-a2f9-4ad08a268f8e` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-b5662f82-5b2b-4988-beab-1305b7418e56` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f2d4d7a0-55a3-4c95-bd31-e20816dbb955` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-cf71bcb9-a8dd-4875-bb7c-f1d267755a68` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-ae396781-bf06-4aa5-8bc2-56a9ab8c1edc` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-8622dd5e-979b-45bb-91d1-ec41d7e04663` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b445a0e6-9263-4445-8639-f9d330d0fa4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b445a0e6-9263-4445-8639-f9d330d0fa4e
Content-Type: application/json

--- request body ---
{"handle":"qa-d6df343aa05a","displayName":"QA d6df343aa05a","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b445a0e6-9263-4445-8639-f9d330d0fa4e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Location: /v1/accounts/qa-d6df343aa05a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4cc3ec86-28c0-43bf-9b55-b0d6751dd9a4","handle":"qa-d6df343aa05a","displayName":"QA d6df343aa05a","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.586845052Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-aaadae02-111c-414a-b807-43593088672c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aaadae02-111c-414a-b807-43593088672c
Content-Type: application/json

--- request body ---
{"handle":"qa-66ba944d089c","displayName":"QA 66ba944d089c","password":"****","region":"eu"}

--- response: 201 in 64 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-aaadae02-111c-414a-b807-43593088672c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Location: /v1/accounts/qa-66ba944d089c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ccf00221-60e1-4ad4-8b66-d670ff9fc248","handle":"qa-66ba944d089c","displayName":"QA 66ba944d089c","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.619423072Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-79e43a43-8fd0-459f-bc15-2f1ecbc0a403

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79e43a43-8fd0-459f-bc15-2f1ecbc0a403
Content-Type: application/json

--- request body ---
{"handle":"qa-d6df343aa05a","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-79e43a43-8fd0-459f-bc15-2f1ecbc0a403
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4cc3ec86-28c0-43bf-9b55-b0d6751dd9a4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-633c08ee-85a7-4450-af79-b804803d6f5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-633c08ee-85a7-4450-af79-b804803d6f5d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-66ba944d089c","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-633c08ee-85a7-4450-af79-b804803d6f5d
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
Location: /v1/conversations/cnv_a23b2bc8-03f5-49ba-993c-27d591739762
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a23b2bc8-03f5-49ba-993c-27d591739762","subject":"Error contract","status":"open","region":"eu","participants":["qa-d6df343aa05a","qa-66ba944d089c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.734887990Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-c9fbfe69-f477-4ccf-a2f9-4ad08a268f8e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: bb67674c-18b5-4949-82b4-1919b874b163
X-Correlation-Id: qa-c9fbfe69-f477-4ccf-a2f9-4ad08a268f8e
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9fbfe69-f477-4ccf-a2f9-4ad08a268f8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-c9fbfe69-f477-4ccf-a2f9-4ad08a268f8e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b5662f82-5b2b-4988-beab-1305b7418e56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5662f82-5b2b-4988-beab-1305b7418e56
Content-Type: application/json

--- request body ---
{"handle":"qa-66ba944d089c","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5662f82-5b2b-4988-beab-1305b7418e56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ccf00221-60e1-4ad4-8b66-d670ff9fc248"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2d4d7a0-55a3-4c95-bd31-e20816dbb955

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2d4d7a0-55a3-4c95-bd31-e20816dbb955
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2d4d7a0-55a3-4c95-bd31-e20816dbb955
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
correlation: qa-cf71bcb9-a8dd-4875-bb7c-f1d267755a68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf71bcb9-a8dd-4875-bb7c-f1d267755a68
Content-Type: application/json

--- request body ---
{"handle":"qa-66ba944d089c","password":"****"}

--- response: 401 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf71bcb9-a8dd-4875-bb7c-f1d267755a68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cf71bcb9-a8dd-4875-bb7c-f1d267755a68"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ae396781-bf06-4aa5-8bc2-56a9ab8c1edc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae396781-bf06-4aa5-8bc2-56a9ab8c1edc
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ae396781-bf06-4aa5-8bc2-56a9ab8c1edc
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
correlation: qa-8622dd5e-979b-45bb-91d1-ec41d7e04663

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8622dd5e-979b-45bb-91d1-ec41d7e04663
Content-Type: application/json

--- request body ---
{"handle":"qa-d6df343aa05a","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8622dd5e-979b-45bb-91d1-ec41d7e04663
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 335
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8622dd5e-979b-45bb-91d1-ec41d7e04663"}
```

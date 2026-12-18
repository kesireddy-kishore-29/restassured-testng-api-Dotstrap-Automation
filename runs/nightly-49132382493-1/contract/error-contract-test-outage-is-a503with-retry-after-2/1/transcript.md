# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 54 | `qa-b14d4f44-6fa6-4c0c-a979-5b13326558f2` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-43e04d8d-7931-4a8f-a4f7-70e192f119cd` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-b270fe3a-e491-47d5-bfd7-e801873b7a53` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-10613255-ae78-49a6-8ff6-ff6696b438c9` |
| 5 | `GET /v1/accounts/me` | 503 | 34 | `qa-0b6deca4-f0b5-400f-8b16-fcbb17e3283b` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-97a7e333-51d8-4814-b191-fc4ce9d4adb1` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-1c0b795b-0c0a-4e51-927d-f8013afdab9a` |
| 8 | `POST /v1/auth/token` | 401 | 42 | `qa-5f7c1331-de5d-41f6-9374-f0cdbe1af231` |
| 9 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-4d392d9e-8eac-4148-8461-fe781605cb22` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-be1515d5-f212-4a98-9c68-684a3c4536c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b14d4f44-6fa6-4c0c-a979-5b13326558f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b14d4f44-6fa6-4c0c-a979-5b13326558f2
Content-Type: application/json

--- request body ---
{"handle":"qa-7efe4c446234","displayName":"QA 7efe4c446234","password":"****","region":"eu"}

--- response: 201 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-b14d4f44-6fa6-4c0c-a979-5b13326558f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Location: /v1/accounts/qa-7efe4c446234
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6155cc38-6f7d-4632-b115-198971161ae1","handle":"qa-7efe4c446234","displayName":"QA 7efe4c446234","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.306933475Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-43e04d8d-7931-4a8f-a4f7-70e192f119cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43e04d8d-7931-4a8f-a4f7-70e192f119cd
Content-Type: application/json

--- request body ---
{"handle":"qa-36b128db98c2","displayName":"QA 36b128db98c2","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-43e04d8d-7931-4a8f-a4f7-70e192f119cd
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
Location: /v1/accounts/qa-36b128db98c2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a2ca656f-2ff7-4133-9537-6dc7276e908e","handle":"qa-36b128db98c2","displayName":"QA 36b128db98c2","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.378780528Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b270fe3a-e491-47d5-bfd7-e801873b7a53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b270fe3a-e491-47d5-bfd7-e801873b7a53
Content-Type: application/json

--- request body ---
{"handle":"qa-7efe4c446234","password":"****"}

--- response: 200 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-b270fe3a-e491-47d5-bfd7-e801873b7a53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6155cc38-6f7d-4632-b115-198971161ae1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-10613255-ae78-49a6-8ff6-ff6696b438c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10613255-ae78-49a6-8ff6-ff6696b438c9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-36b128db98c2","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-10613255-ae78-49a6-8ff6-ff6696b438c9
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
Location: /v1/conversations/cnv_4f4b3447-6b74-447e-9120-ef7fbbf26826
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4f4b3447-6b74-447e-9120-ef7fbbf26826","subject":"Error contract","status":"open","region":"eu","participants":["qa-7efe4c446234","qa-36b128db98c2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.481332903Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-0b6deca4-f0b5-400f-8b16-fcbb17e3283b

--- request headers ---
Accept: application/json
X-Fault-Key: da79950c-9b77-49fd-92fd-863e8a0946a1
X-Fault: unavailable-once
X-Correlation-Id: qa-0b6deca4-f0b5-400f-8b16-fcbb17e3283b
Content-Type: application/json

--- response: 503 in 34 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0b6deca4-f0b5-400f-8b16-fcbb17e3283b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-0b6deca4-f0b5-400f-8b16-fcbb17e3283b"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-97a7e333-51d8-4814-b191-fc4ce9d4adb1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97a7e333-51d8-4814-b191-fc4ce9d4adb1
Content-Type: application/json

--- request body ---
{"handle":"qa-36b128db98c2","password":"****"}

--- response: 200 in 52 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-97a7e333-51d8-4814-b191-fc4ce9d4adb1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2ca656f-2ff7-4133-9537-6dc7276e908e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c0b795b-0c0a-4e51-927d-f8013afdab9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c0b795b-0c0a-4e51-927d-f8013afdab9a
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c0b795b-0c0a-4e51-927d-f8013afdab9a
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
correlation: qa-5f7c1331-de5d-41f6-9374-f0cdbe1af231

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f7c1331-de5d-41f6-9374-f0cdbe1af231
Content-Type: application/json

--- request body ---
{"handle":"qa-36b128db98c2","password":"****"}

--- response: 401 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5f7c1331-de5d-41f6-9374-f0cdbe1af231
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5f7c1331-de5d-41f6-9374-f0cdbe1af231"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d392d9e-8eac-4148-8461-fe781605cb22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d392d9e-8eac-4148-8461-fe781605cb22
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d392d9e-8eac-4148-8461-fe781605cb22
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
correlation: qa-be1515d5-f212-4a98-9c68-684a3c4536c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be1515d5-f212-4a98-9c68-684a3c4536c4
Content-Type: application/json

--- request body ---
{"handle":"qa-7efe4c446234","password":"****"}

--- response: 401 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be1515d5-f212-4a98-9c68-684a3c4536c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be1515d5-f212-4a98-9c68-684a3c4536c4"}
```

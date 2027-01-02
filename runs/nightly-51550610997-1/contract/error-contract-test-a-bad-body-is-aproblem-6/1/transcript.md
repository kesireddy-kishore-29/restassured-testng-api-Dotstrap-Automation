# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 53 | `qa-89fb85f2-a195-41ff-aae0-68c9301d2fbe` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-0b8d8848-bdaa-4661-9eab-34756c4c907e` |
| 3 | `POST /v1/auth/token` | 200 | 48 | `qa-eeaf8bd6-644a-418e-8d53-f5000295f71c` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-3d125200-66ca-4166-8b66-7163acb8670a` |
| 5 | `PATCH /v1/accounts/me` | 400 | 38 | `qa-4779f1fc-5fb3-4798-9545-5e701c501c38` |
| 6 | `POST /v1/auth/token` | 200 | 39 | `qa-d70b7013-dd46-42cb-ab4f-4e9e5c22a896` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-0a72ec07-44cd-4f4f-b5bb-763cafdbf0ea` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-050a0512-ea4b-4eab-947a-0180ea093336` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-df75330c-be78-4529-98cd-4c295f3aead9` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-8794d21e-d243-4300-9e5f-ee0e15acabc6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-89fb85f2-a195-41ff-aae0-68c9301d2fbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89fb85f2-a195-41ff-aae0-68c9301d2fbe
Content-Type: application/json

--- request body ---
{"handle":"qa-31545a89ab48","displayName":"QA 31545a89ab48","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-89fb85f2-a195-41ff-aae0-68c9301d2fbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Location: /v1/accounts/qa-31545a89ab48
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a48a8c90-c762-4f78-aeed-d0ecaeddc917","handle":"qa-31545a89ab48","displayName":"QA 31545a89ab48","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.594583749Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0b8d8848-bdaa-4661-9eab-34756c4c907e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b8d8848-bdaa-4661-9eab-34756c4c907e
Content-Type: application/json

--- request body ---
{"handle":"qa-a855330cc7c9","displayName":"QA a855330cc7c9","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b8d8848-bdaa-4661-9eab-34756c4c907e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Location: /v1/accounts/qa-a855330cc7c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ebc0b95a-1e95-4a4d-880a-6c4b5310d0bf","handle":"qa-a855330cc7c9","displayName":"QA a855330cc7c9","region":"eu","role":"user","createdAt":"2026-12-24T08:59:19.670829418Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-eeaf8bd6-644a-418e-8d53-f5000295f71c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeaf8bd6-644a-418e-8d53-f5000295f71c
Content-Type: application/json

--- request body ---
{"handle":"qa-31545a89ab48","password":"****"}

--- response: 200 in 48 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-eeaf8bd6-644a-418e-8d53-f5000295f71c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a48a8c90-c762-4f78-aeed-d0ecaeddc917"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3d125200-66ca-4166-8b66-7163acb8670a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d125200-66ca-4166-8b66-7163acb8670a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a855330cc7c9","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d125200-66ca-4166-8b66-7163acb8670a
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
Location: /v1/conversations/cnv_be26a813-95a8-41e9-b269-10e04b6a3e7f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_be26a813-95a8-41e9-b269-10e04b6a3e7f","subject":"Error contract","status":"open","region":"eu","participants":["qa-31545a89ab48","qa-a855330cc7c9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:19.798452152Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-4779f1fc-5fb3-4798-9545-5e701c501c38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4779f1fc-5fb3-4798-9545-5e701c501c38
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 38 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4779f1fc-5fb3-4798-9545-5e701c501c38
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-4779f1fc-5fb3-4798-9545-5e701c501c38"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d70b7013-dd46-42cb-ab4f-4e9e5c22a896

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d70b7013-dd46-42cb-ab4f-4e9e5c22a896
Content-Type: application/json

--- request body ---
{"handle":"qa-a855330cc7c9","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d70b7013-dd46-42cb-ab4f-4e9e5c22a896
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ebc0b95a-1e95-4a4d-880a-6c4b5310d0bf"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a72ec07-44cd-4f4f-b5bb-763cafdbf0ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a72ec07-44cd-4f4f-b5bb-763cafdbf0ea
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a72ec07-44cd-4f4f-b5bb-763cafdbf0ea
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
correlation: qa-050a0512-ea4b-4eab-947a-0180ea093336

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-050a0512-ea4b-4eab-947a-0180ea093336
Content-Type: application/json

--- request body ---
{"handle":"qa-a855330cc7c9","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-050a0512-ea4b-4eab-947a-0180ea093336
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-050a0512-ea4b-4eab-947a-0180ea093336"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df75330c-be78-4529-98cd-4c295f3aead9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df75330c-be78-4529-98cd-4c295f3aead9
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df75330c-be78-4529-98cd-4c295f3aead9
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-8794d21e-d243-4300-9e5f-ee0e15acabc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8794d21e-d243-4300-9e5f-ee0e15acabc6
Content-Type: application/json

--- request body ---
{"handle":"qa-31545a89ab48","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8794d21e-d243-4300-9e5f-ee0e15acabc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8794d21e-d243-4300-9e5f-ee0e15acabc6"}
```

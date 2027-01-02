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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-44f44413-95f2-4417-9bfb-7c7284f991a2` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-09d0973f-cbe4-414e-9de4-03b9ad3a2d56` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-f99cdd27-f567-4ab5-b8fb-ee894ad91c97` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-dd853974-ff5b-48ce-b784-647553b1f24f` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 3 | `qa-217b629a-a200-4079-be62-6ebc3c013313` |
| 6 | `POST /v1/auth/token` | 200 | 7 | `qa-8b626384-8d5c-4181-8642-f4ca8fa2bf7e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7e2ccf9a-6b34-40cc-aff5-6df571adc007` |
| 8 | `POST /v1/auth/token` | 401 | 8 | `qa-1b34854a-0c45-497a-ae6b-ee38a08d073c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-6e8be09e-be41-4df3-8832-102de5abcb55` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-734e2a6e-cbbb-451d-b723-5f0355a900f4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-44f44413-95f2-4417-9bfb-7c7284f991a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44f44413-95f2-4417-9bfb-7c7284f991a2
Content-Type: application/json

--- request body ---
{"handle":"qa-2a713d7290ec","displayName":"QA 2a713d7290ec","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-44f44413-95f2-4417-9bfb-7c7284f991a2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 9
Location: /v1/accounts/qa-2a713d7290ec
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6726dcfc-8d4e-441d-8b1b-bed951ae24c0","handle":"qa-2a713d7290ec","displayName":"QA 2a713d7290ec","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.959292903Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-09d0973f-cbe4-414e-9de4-03b9ad3a2d56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09d0973f-cbe4-414e-9de4-03b9ad3a2d56
Content-Type: application/json

--- request body ---
{"handle":"qa-6b194a07725b","displayName":"QA 6b194a07725b","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-09d0973f-cbe4-414e-9de4-03b9ad3a2d56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Location: /v1/accounts/qa-6b194a07725b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f8637ff8-48bb-458c-a8d8-aacafaa324b8","handle":"qa-6b194a07725b","displayName":"QA 6b194a07725b","region":"eu","role":"user","createdAt":"2026-12-27T08:58:59.978283360Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f99cdd27-f567-4ab5-b8fb-ee894ad91c97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f99cdd27-f567-4ab5-b8fb-ee894ad91c97
Content-Type: application/json

--- request body ---
{"handle":"qa-2a713d7290ec","password":"****"}

--- response: 200 in 21 ms ---
Date: Sun, 27 Dec 2026 08:58:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-f99cdd27-f567-4ab5-b8fb-ee894ad91c97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6726dcfc-8d4e-441d-8b1b-bed951ae24c0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-dd853974-ff5b-48ce-b784-647553b1f24f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd853974-ff5b-48ce-b784-647553b1f24f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6b194a07725b","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd853974-ff5b-48ce-b784-647553b1f24f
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
Location: /v1/conversations/cnv_326881ef-dd70-42c3-89dd-46752a4764fa
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_326881ef-dd70-42c3-89dd-46752a4764fa","subject":"Error contract","status":"open","region":"eu","participants":["qa-2a713d7290ec","qa-6b194a07725b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-27T08:59:00.031195303Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_326881ef-dd70-42c3-89dd-46752a4764fa/messages
correlation: qa-217b629a-a200-4079-be62-6ebc3c013313

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 297fe3c5-13d1-4545-9e39-1fc6fb25e4ac
X-Correlation-Id: qa-217b629a-a200-4079-be62-6ebc3c013313
Content-Type: application/json

--- response: 503 in 3 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-217b629a-a200-4079-be62-6ebc3c013313
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_326881ef-dd70-42c3-89dd-46752a4764fa/messages","correlationId":"qa-217b629a-a200-4079-be62-6ebc3c013313"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8b626384-8d5c-4181-8642-f4ca8fa2bf7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b626384-8d5c-4181-8642-f4ca8fa2bf7e
Content-Type: application/json

--- request body ---
{"handle":"qa-6b194a07725b","password":"****"}

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b626384-8d5c-4181-8642-f4ca8fa2bf7e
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f8637ff8-48bb-458c-a8d8-aacafaa324b8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e2ccf9a-6b34-40cc-aff5-6df571adc007

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e2ccf9a-6b34-40cc-aff5-6df571adc007
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e2ccf9a-6b34-40cc-aff5-6df571adc007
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
correlation: qa-1b34854a-0c45-497a-ae6b-ee38a08d073c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b34854a-0c45-497a-ae6b-ee38a08d073c
Content-Type: application/json

--- request body ---
{"handle":"qa-6b194a07725b","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b34854a-0c45-497a-ae6b-ee38a08d073c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1b34854a-0c45-497a-ae6b-ee38a08d073c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e8be09e-be41-4df3-8832-102de5abcb55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e8be09e-be41-4df3-8832-102de5abcb55
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e8be09e-be41-4df3-8832-102de5abcb55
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
correlation: qa-734e2a6e-cbbb-451d-b723-5f0355a900f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-734e2a6e-cbbb-451d-b723-5f0355a900f4
Content-Type: application/json

--- request body ---
{"handle":"qa-2a713d7290ec","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-734e2a6e-cbbb-451d-b723-5f0355a900f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-734e2a6e-cbbb-451d-b723-5f0355a900f4"}
```

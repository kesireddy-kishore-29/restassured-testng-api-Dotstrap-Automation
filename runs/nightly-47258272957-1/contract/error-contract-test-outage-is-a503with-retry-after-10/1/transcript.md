# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-615079ad-8289-4135-b8c2-819354f4b52b` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-f3e3c5f7-9154-464c-982b-45e4d1fa54c3` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-3403bad3-5cc2-4908-a1d3-d59f69fe9b27` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-e13dd893-60f1-45b2-9e30-d155e7502cdb` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 10 | `qa-2828bb8d-bf84-419b-be9e-fb76de31b343` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-d66a3f55-d868-4e96-94b1-e0715fa42820` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d25fb987-2a69-4142-9bcf-d64f761f20c8` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-0e585e64-5a17-49f2-b374-d4d6c9af536a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-adc10a53-536c-4939-ab0f-6adc85d72f3b` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-af0309b3-4117-40b7-96e2-f882c667f8c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-615079ad-8289-4135-b8c2-819354f4b52b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-615079ad-8289-4135-b8c2-819354f4b52b
Content-Type: application/json

--- request body ---
{"handle":"qa-e6ef4389cb65","displayName":"QA e6ef4389cb65","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-615079ad-8289-4135-b8c2-819354f4b52b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 6
Location: /v1/accounts/qa-e6ef4389cb65
X-Served-Region: eu
Content-Length: 181

{"id":"acc_af39850e-8040-471f-afba-6814a18de926","handle":"qa-e6ef4389cb65","displayName":"QA e6ef4389cb65","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.409515473Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f3e3c5f7-9154-464c-982b-45e4d1fa54c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3e3c5f7-9154-464c-982b-45e4d1fa54c3
Content-Type: application/json

--- request body ---
{"handle":"qa-e41dd4297b82","displayName":"QA e41dd4297b82","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3e3c5f7-9154-464c-982b-45e4d1fa54c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 6
Location: /v1/accounts/qa-e41dd4297b82
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01772d48-0f93-4849-8d37-c851d4fcefce","handle":"qa-e41dd4297b82","displayName":"QA e41dd4297b82","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.492322816Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3403bad3-5cc2-4908-a1d3-d59f69fe9b27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3403bad3-5cc2-4908-a1d3-d59f69fe9b27
Content-Type: application/json

--- request body ---
{"handle":"qa-e6ef4389cb65","password":"****"}

--- response: 200 in 35 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-3403bad3-5cc2-4908-a1d3-d59f69fe9b27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_af39850e-8040-471f-afba-6814a18de926"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e13dd893-60f1-45b2-9e30-d155e7502cdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e13dd893-60f1-45b2-9e30-d155e7502cdb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e41dd4297b82","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-e13dd893-60f1-45b2-9e30-d155e7502cdb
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
Location: /v1/conversations/cnv_93d0422c-6068-47d9-9ce0-6141e1c6b08c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_93d0422c-6068-47d9-9ce0-6141e1c6b08c","subject":"Error contract","status":"open","region":"eu","participants":["qa-e6ef4389cb65","qa-e41dd4297b82"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:55.586694462Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_93d0422c-6068-47d9-9ce0-6141e1c6b08c/messages
correlation: qa-2828bb8d-bf84-419b-be9e-fb76de31b343

--- request headers ---
Accept: application/json
X-Fault-Key: 12079d07-3aa3-413d-972d-b22aaae942dd
X-Fault: unavailable-once
X-Correlation-Id: qa-2828bb8d-bf84-419b-be9e-fb76de31b343
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2828bb8d-bf84-419b-be9e-fb76de31b343
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_93d0422c-6068-47d9-9ce0-6141e1c6b08c/messages","correlationId":"qa-2828bb8d-bf84-419b-be9e-fb76de31b343"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d66a3f55-d868-4e96-94b1-e0715fa42820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d66a3f55-d868-4e96-94b1-e0715fa42820
Content-Type: application/json

--- request body ---
{"handle":"qa-e41dd4297b82","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d66a3f55-d868-4e96-94b1-e0715fa42820
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01772d48-0f93-4849-8d37-c851d4fcefce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d25fb987-2a69-4142-9bcf-d64f761f20c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d25fb987-2a69-4142-9bcf-d64f761f20c8
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d25fb987-2a69-4142-9bcf-d64f761f20c8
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
correlation: qa-0e585e64-5a17-49f2-b374-d4d6c9af536a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e585e64-5a17-49f2-b374-d4d6c9af536a
Content-Type: application/json

--- request body ---
{"handle":"qa-e41dd4297b82","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0e585e64-5a17-49f2-b374-d4d6c9af536a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0e585e64-5a17-49f2-b374-d4d6c9af536a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-adc10a53-536c-4939-ab0f-6adc85d72f3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adc10a53-536c-4939-ab0f-6adc85d72f3b
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-adc10a53-536c-4939-ab0f-6adc85d72f3b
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
correlation: qa-af0309b3-4117-40b7-96e2-f882c667f8c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af0309b3-4117-40b7-96e2-f882c667f8c4
Content-Type: application/json

--- request body ---
{"handle":"qa-e6ef4389cb65","password":"****"}

--- response: 401 in 27 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-af0309b3-4117-40b7-96e2-f882c667f8c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-af0309b3-4117-40b7-96e2-f882c667f8c4"}
```

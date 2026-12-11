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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-c8dff3c8-7bd2-4225-bbdf-481984bc086c` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-2786f163-7bc6-4307-bcae-5b9fa898e9e1` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-2415932a-7223-4edf-b2ba-9c9cdeed2d48` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-2b71fcb1-9de4-4667-9b83-5d3f3a279982` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 29 | `qa-e0f20192-bfe5-4491-a734-a75a377f9c4c` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-985f8e9a-ec3c-424f-8b31-443e3c494fa3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-32a66cc1-688b-4f75-b6b8-93d04ee563ff` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-cd721312-4f65-471d-b727-440c08b2fc02` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-bf61cd9e-20c0-410d-8178-4295c3204adc` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-dd87f149-98ee-46be-a6c6-aea8d0dac959` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c8dff3c8-7bd2-4225-bbdf-481984bc086c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8dff3c8-7bd2-4225-bbdf-481984bc086c
Content-Type: application/json

--- request body ---
{"handle":"qa-d7285ecce4c4","displayName":"QA d7285ecce4c4","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8dff3c8-7bd2-4225-bbdf-481984bc086c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 7
Location: /v1/accounts/qa-d7285ecce4c4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2f345797-3481-44fe-80d1-9bc38fe7fc29","handle":"qa-d7285ecce4c4","displayName":"QA d7285ecce4c4","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.035518609Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2786f163-7bc6-4307-bcae-5b9fa898e9e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2786f163-7bc6-4307-bcae-5b9fa898e9e1
Content-Type: application/json

--- request body ---
{"handle":"qa-e5d88307efb1","displayName":"QA e5d88307efb1","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2786f163-7bc6-4307-bcae-5b9fa898e9e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 419
RateLimit-Reset: 7
Location: /v1/accounts/qa-e5d88307efb1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73e04162-f178-4bc0-a61f-8902005de20e","handle":"qa-e5d88307efb1","displayName":"QA e5d88307efb1","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.087401985Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2415932a-7223-4edf-b2ba-9c9cdeed2d48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2415932a-7223-4edf-b2ba-9c9cdeed2d48
Content-Type: application/json

--- request body ---
{"handle":"qa-d7285ecce4c4","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2415932a-7223-4edf-b2ba-9c9cdeed2d48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2f345797-3481-44fe-80d1-9bc38fe7fc29"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2b71fcb1-9de4-4667-9b83-5d3f3a279982

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b71fcb1-9de4-4667-9b83-5d3f3a279982
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e5d88307efb1","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b71fcb1-9de4-4667-9b83-5d3f3a279982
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
Location: /v1/conversations/cnv_2acfa74a-1a24-4c53-b41b-898513058b33
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2acfa74a-1a24-4c53-b41b-898513058b33","subject":"Error contract","status":"open","region":"eu","participants":["qa-d7285ecce4c4","qa-e5d88307efb1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.181493710Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_2acfa74a-1a24-4c53-b41b-898513058b33/messages
correlation: qa-e0f20192-bfe5-4491-a734-a75a377f9c4c

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 0f2cc025-c8bb-4187-9d38-ded62bdc9108
X-Correlation-Id: qa-e0f20192-bfe5-4491-a734-a75a377f9c4c
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0f20192-bfe5-4491-a734-a75a377f9c4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_2acfa74a-1a24-4c53-b41b-898513058b33/messages","correlationId":"qa-e0f20192-bfe5-4491-a734-a75a377f9c4c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-985f8e9a-ec3c-424f-8b31-443e3c494fa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-985f8e9a-ec3c-424f-8b31-443e3c494fa3
Content-Type: application/json

--- request body ---
{"handle":"qa-e5d88307efb1","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-985f8e9a-ec3c-424f-8b31-443e3c494fa3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73e04162-f178-4bc0-a61f-8902005de20e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-32a66cc1-688b-4f75-b6b8-93d04ee563ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32a66cc1-688b-4f75-b6b8-93d04ee563ff
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-32a66cc1-688b-4f75-b6b8-93d04ee563ff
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
correlation: qa-cd721312-4f65-471d-b727-440c08b2fc02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd721312-4f65-471d-b727-440c08b2fc02
Content-Type: application/json

--- request body ---
{"handle":"qa-e5d88307efb1","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd721312-4f65-471d-b727-440c08b2fc02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cd721312-4f65-471d-b727-440c08b2fc02"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bf61cd9e-20c0-410d-8178-4295c3204adc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf61cd9e-20c0-410d-8178-4295c3204adc
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bf61cd9e-20c0-410d-8178-4295c3204adc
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
correlation: qa-dd87f149-98ee-46be-a6c6-aea8d0dac959

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd87f149-98ee-46be-a6c6-aea8d0dac959
Content-Type: application/json

--- request body ---
{"handle":"qa-d7285ecce4c4","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd87f149-98ee-46be-a6c6-aea8d0dac959
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 375
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd87f149-98ee-46be-a6c6-aea8d0dac959"}
```

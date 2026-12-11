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
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-cba494c1-455c-4e27-80cd-6f213b61a6eb` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-6f148471-cce6-4cbb-8d72-51f2b987d53d` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-b619d4fd-322f-4d91-9117-ba4e508147e6` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-deaa696c-30de-4f07-9423-c0ad00e76505` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 21 | `qa-c1f03b34-9554-4f12-b6bd-2d324aadf359` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-770030f8-ba82-4435-bbf3-cff27135ba84` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-d65cb439-8b9c-42b4-9786-09bbe8022f46` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-5a50cec9-6e9f-408f-91e0-3f42bbb3b56c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-49ab4b3a-7e40-48d3-b4e4-7fa664583232` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-60504ae2-eed2-49fd-adc0-352c28f70461` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cba494c1-455c-4e27-80cd-6f213b61a6eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cba494c1-455c-4e27-80cd-6f213b61a6eb
Content-Type: application/json

--- request body ---
{"handle":"qa-20509889353e","displayName":"QA 20509889353e","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-cba494c1-455c-4e27-80cd-6f213b61a6eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 7
Location: /v1/accounts/qa-20509889353e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1d2eb7ad-c2b7-440d-b927-ae28b7f669cb","handle":"qa-20509889353e","displayName":"QA 20509889353e","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.096749069Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6f148471-cce6-4cbb-8d72-51f2b987d53d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f148471-cce6-4cbb-8d72-51f2b987d53d
Content-Type: application/json

--- request body ---
{"handle":"qa-6a0dcd542cf1","displayName":"QA 6a0dcd542cf1","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f148471-cce6-4cbb-8d72-51f2b987d53d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 407
RateLimit-Reset: 7
Location: /v1/accounts/qa-6a0dcd542cf1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7aaa17b3-c7f8-4b39-aa29-a8dfa7697419","handle":"qa-6a0dcd542cf1","displayName":"QA 6a0dcd542cf1","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.157856996Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b619d4fd-322f-4d91-9117-ba4e508147e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b619d4fd-322f-4d91-9117-ba4e508147e6
Content-Type: application/json

--- request body ---
{"handle":"qa-20509889353e","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b619d4fd-322f-4d91-9117-ba4e508147e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1d2eb7ad-c2b7-440d-b927-ae28b7f669cb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-deaa696c-30de-4f07-9423-c0ad00e76505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deaa696c-30de-4f07-9423-c0ad00e76505
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6a0dcd542cf1","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-deaa696c-30de-4f07-9423-c0ad00e76505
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
Location: /v1/conversations/cnv_0cd7401b-10af-4356-b7a4-a53e8fc0155e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0cd7401b-10af-4356-b7a4-a53e8fc0155e","subject":"Error contract","status":"open","region":"eu","participants":["qa-20509889353e","qa-6a0dcd542cf1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.245807503Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0cd7401b-10af-4356-b7a4-a53e8fc0155e/messages
correlation: qa-c1f03b34-9554-4f12-b6bd-2d324aadf359

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: d4086b67-3820-4a1e-abb4-09a64edc492e
X-Correlation-Id: qa-c1f03b34-9554-4f12-b6bd-2d324aadf359
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1f03b34-9554-4f12-b6bd-2d324aadf359
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_0cd7401b-10af-4356-b7a4-a53e8fc0155e/messages","correlationId":"qa-c1f03b34-9554-4f12-b6bd-2d324aadf359"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-770030f8-ba82-4435-bbf3-cff27135ba84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-770030f8-ba82-4435-bbf3-cff27135ba84
Content-Type: application/json

--- request body ---
{"handle":"qa-6a0dcd542cf1","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-770030f8-ba82-4435-bbf3-cff27135ba84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 384
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7aaa17b3-c7f8-4b39-aa29-a8dfa7697419"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d65cb439-8b9c-42b4-9786-09bbe8022f46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d65cb439-8b9c-42b4-9786-09bbe8022f46
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d65cb439-8b9c-42b4-9786-09bbe8022f46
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
correlation: qa-5a50cec9-6e9f-408f-91e0-3f42bbb3b56c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a50cec9-6e9f-408f-91e0-3f42bbb3b56c
Content-Type: application/json

--- request body ---
{"handle":"qa-6a0dcd542cf1","password":"****"}

--- response: 401 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a50cec9-6e9f-408f-91e0-3f42bbb3b56c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5a50cec9-6e9f-408f-91e0-3f42bbb3b56c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-49ab4b3a-7e40-48d3-b4e4-7fa664583232

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49ab4b3a-7e40-48d3-b4e4-7fa664583232
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-49ab4b3a-7e40-48d3-b4e4-7fa664583232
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
correlation: qa-60504ae2-eed2-49fd-adc0-352c28f70461

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60504ae2-eed2-49fd-adc0-352c28f70461
Content-Type: application/json

--- request body ---
{"handle":"qa-20509889353e","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60504ae2-eed2-49fd-adc0-352c28f70461
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60504ae2-eed2-49fd-adc0-352c28f70461"}
```

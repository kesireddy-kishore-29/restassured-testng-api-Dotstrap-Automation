# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-28847734-e403-4888-a54f-a1ea22237544` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-b7b6ae35-e8d0-45f1-afff-f7e6867e5f92` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-340dc849-127f-4f4e-acf7-91c419d9799e` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-cc20f3db-333a-46fd-929e-7d1c95060e55` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 22 | `qa-72a2daee-c3c8-4d27-9c03-1262afa02dc8` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-09cde572-037c-4beb-bd30-b9bcf0ec8e6c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-0a9e8a04-7c54-4032-9342-1d0a00303637` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-bbc536c4-754f-4e09-aa8b-e399f457527b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-13eef24a-28bb-4673-8131-e1c4c5bb68c3` |
| 10 | `POST /v1/auth/token` | 401 | 54 | `qa-084a0ec5-e954-464a-b4bf-4168e44969e9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-28847734-e403-4888-a54f-a1ea22237544

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28847734-e403-4888-a54f-a1ea22237544
Content-Type: application/json

--- request body ---
{"handle":"qa-90b1832829c1","displayName":"QA 90b1832829c1","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-28847734-e403-4888-a54f-a1ea22237544
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 7
Location: /v1/accounts/qa-90b1832829c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4159960c-4316-485e-b057-c08d5d618419","handle":"qa-90b1832829c1","displayName":"QA 90b1832829c1","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.912862305Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b7b6ae35-e8d0-45f1-afff-f7e6867e5f92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7b6ae35-e8d0-45f1-afff-f7e6867e5f92
Content-Type: application/json

--- request body ---
{"handle":"qa-04405a5cbe18","displayName":"QA 04405a5cbe18","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7b6ae35-e8d0-45f1-afff-f7e6867e5f92
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Location: /v1/accounts/qa-04405a5cbe18
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6ae1370-8c54-4846-8d02-264009d61eaf","handle":"qa-04405a5cbe18","displayName":"QA 04405a5cbe18","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.978948520Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-340dc849-127f-4f4e-acf7-91c419d9799e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-340dc849-127f-4f4e-acf7-91c419d9799e
Content-Type: application/json

--- request body ---
{"handle":"qa-90b1832829c1","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-340dc849-127f-4f4e-acf7-91c419d9799e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 387
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4159960c-4316-485e-b057-c08d5d618419"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cc20f3db-333a-46fd-929e-7d1c95060e55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc20f3db-333a-46fd-929e-7d1c95060e55
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-04405a5cbe18","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc20f3db-333a-46fd-929e-7d1c95060e55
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
Location: /v1/conversations/cnv_1b022397-ca3a-4a0a-b443-737670a6f586
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1b022397-ca3a-4a0a-b443-737670a6f586","subject":"Error contract","status":"open","region":"eu","participants":["qa-90b1832829c1","qa-04405a5cbe18"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:41.068760821Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1b022397-ca3a-4a0a-b443-737670a6f586/read
correlation: qa-72a2daee-c3c8-4d27-9c03-1262afa02dc8

--- request headers ---
Accept: application/json
X-Fault-Key: 14d86442-ac1b-4143-ace3-76e86ee9dfb7
X-Fault: unavailable-once
X-Correlation-Id: qa-72a2daee-c3c8-4d27-9c03-1262afa02dc8
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72a2daee-c3c8-4d27-9c03-1262afa02dc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_1b022397-ca3a-4a0a-b443-737670a6f586/read","correlationId":"qa-72a2daee-c3c8-4d27-9c03-1262afa02dc8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-09cde572-037c-4beb-bd30-b9bcf0ec8e6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-09cde572-037c-4beb-bd30-b9bcf0ec8e6c
Content-Type: application/json

--- request body ---
{"handle":"qa-04405a5cbe18","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-09cde572-037c-4beb-bd30-b9bcf0ec8e6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6ae1370-8c54-4846-8d02-264009d61eaf"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a9e8a04-7c54-4032-9342-1d0a00303637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a9e8a04-7c54-4032-9342-1d0a00303637
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a9e8a04-7c54-4032-9342-1d0a00303637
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
correlation: qa-bbc536c4-754f-4e09-aa8b-e399f457527b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbc536c4-754f-4e09-aa8b-e399f457527b
Content-Type: application/json

--- request body ---
{"handle":"qa-04405a5cbe18","password":"****"}

--- response: 401 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bbc536c4-754f-4e09-aa8b-e399f457527b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bbc536c4-754f-4e09-aa8b-e399f457527b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-13eef24a-28bb-4673-8131-e1c4c5bb68c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13eef24a-28bb-4673-8131-e1c4c5bb68c3
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-13eef24a-28bb-4673-8131-e1c4c5bb68c3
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
correlation: qa-084a0ec5-e954-464a-b4bf-4168e44969e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-084a0ec5-e954-464a-b4bf-4168e44969e9
Content-Type: application/json

--- request body ---
{"handle":"qa-90b1832829c1","password":"****"}

--- response: 401 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-084a0ec5-e954-464a-b4bf-4168e44969e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-084a0ec5-e954-464a-b4bf-4168e44969e9"}
```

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
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-bdb111a3-650b-49d7-922f-c374c51bdcf7` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-6052e106-013e-4632-8011-2f77f524ba12` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-4673bc55-aee9-4178-9035-ae6485d3667c` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-2fd25098-0824-4896-b2be-9badd1dc894c` |
| 5 | `POST /v1/accounts` | 503 | 19 | `qa-2b409bbb-6934-4694-8d6a-07111facdbc4` |
| 6 | `POST /v1/auth/token` | 200 | 50 | `qa-fecc2cae-81f2-43b3-9cfa-0961a198eca9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-c30923da-5be9-4068-ac35-95510e1da9c4` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-6282b3c9-d9e9-4f23-9b0b-e8052ae16adc` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-809a0ea0-7301-4fd4-a802-52c0fb0a93fe` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-d132131a-efd2-46a6-9615-1b8905291a0d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bdb111a3-650b-49d7-922f-c374c51bdcf7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdb111a3-650b-49d7-922f-c374c51bdcf7
Content-Type: application/json

--- request body ---
{"handle":"qa-d5aa80ce345f","displayName":"QA d5aa80ce345f","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdb111a3-650b-49d7-922f-c374c51bdcf7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-d5aa80ce345f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54276847-50e4-488f-86dd-a4af1a1f382d","handle":"qa-d5aa80ce345f","displayName":"QA d5aa80ce345f","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.690194331Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6052e106-013e-4632-8011-2f77f524ba12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6052e106-013e-4632-8011-2f77f524ba12
Content-Type: application/json

--- request body ---
{"handle":"qa-80472a1c3d6e","displayName":"QA 80472a1c3d6e","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-6052e106-013e-4632-8011-2f77f524ba12
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-80472a1c3d6e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19e2ec47-24e1-43a6-bc7c-d869b41b0f3c","handle":"qa-80472a1c3d6e","displayName":"QA 80472a1c3d6e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.781740588Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4673bc55-aee9-4178-9035-ae6485d3667c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4673bc55-aee9-4178-9035-ae6485d3667c
Content-Type: application/json

--- request body ---
{"handle":"qa-d5aa80ce345f","password":"****"}

--- response: 200 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4673bc55-aee9-4178-9035-ae6485d3667c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54276847-50e4-488f-86dd-a4af1a1f382d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2fd25098-0824-4896-b2be-9badd1dc894c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fd25098-0824-4896-b2be-9badd1dc894c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-80472a1c3d6e","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fd25098-0824-4896-b2be-9badd1dc894c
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
Location: /v1/conversations/cnv_31e97a43-844e-4ef3-a7c1-5adfec3898e1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_31e97a43-844e-4ef3-a7c1-5adfec3898e1","subject":"Error contract","status":"open","region":"eu","participants":["qa-d5aa80ce345f","qa-80472a1c3d6e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.904832737Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-2b409bbb-6934-4694-8d6a-07111facdbc4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4bd50dd8-6a37-4a59-bb62-00d401471b82
X-Correlation-Id: qa-2b409bbb-6934-4694-8d6a-07111facdbc4
Content-Type: application/json

--- request body ---
{"handle":"qa-f889e0d735b9","displayName":"QA f889e0d735b9","password":"****","region":"eu"}

--- response: 503 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b409bbb-6934-4694-8d6a-07111facdbc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-2b409bbb-6934-4694-8d6a-07111facdbc4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fecc2cae-81f2-43b3-9cfa-0961a198eca9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fecc2cae-81f2-43b3-9cfa-0961a198eca9
Content-Type: application/json

--- request body ---
{"handle":"qa-80472a1c3d6e","password":"****"}

--- response: 200 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fecc2cae-81f2-43b3-9cfa-0961a198eca9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19e2ec47-24e1-43a6-bc7c-d869b41b0f3c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c30923da-5be9-4068-ac35-95510e1da9c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c30923da-5be9-4068-ac35-95510e1da9c4
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c30923da-5be9-4068-ac35-95510e1da9c4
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
correlation: qa-6282b3c9-d9e9-4f23-9b0b-e8052ae16adc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6282b3c9-d9e9-4f23-9b0b-e8052ae16adc
Content-Type: application/json

--- request body ---
{"handle":"qa-80472a1c3d6e","password":"****"}

--- response: 401 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6282b3c9-d9e9-4f23-9b0b-e8052ae16adc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6282b3c9-d9e9-4f23-9b0b-e8052ae16adc"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-809a0ea0-7301-4fd4-a802-52c0fb0a93fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-809a0ea0-7301-4fd4-a802-52c0fb0a93fe
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-809a0ea0-7301-4fd4-a802-52c0fb0a93fe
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
correlation: qa-d132131a-efd2-46a6-9615-1b8905291a0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d132131a-efd2-46a6-9615-1b8905291a0d
Content-Type: application/json

--- request body ---
{"handle":"qa-d5aa80ce345f","password":"****"}

--- response: 401 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d132131a-efd2-46a6-9615-1b8905291a0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 492
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d132131a-efd2-46a6-9615-1b8905291a0d"}
```

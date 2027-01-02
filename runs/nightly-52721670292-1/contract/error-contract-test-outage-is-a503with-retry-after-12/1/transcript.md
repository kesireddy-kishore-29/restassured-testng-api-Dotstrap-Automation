# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-94aef133-a3aa-440f-97e5-f4a5d6cf8a8c` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-d0e9ba8f-bf86-48ea-b457-83a1373c11df` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-865e703b-f6c6-46ac-bb42-cd974ee65cef` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-8c370d94-2eb4-42fa-b68d-d40fb3b91dbe` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 11 | `qa-c4d80508-81f8-4026-8a85-5a38a6301424` |
| 6 | `POST /v1/auth/token` | 200 | 41 | `qa-e3dc6b75-40d7-4595-8009-8b87a862e279` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-0593f1ef-0cf9-4d0b-a574-59fc72788f06` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-7c9f0a63-4465-48eb-ac18-cb25568f1ab4` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-e3c0fc44-0e87-4911-86ca-3b020f3ca665` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-7d4e42ef-5eb5-4e74-8121-c68b8067a8c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-94aef133-a3aa-440f-97e5-f4a5d6cf8a8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94aef133-a3aa-440f-97e5-f4a5d6cf8a8c
Content-Type: application/json

--- request body ---
{"handle":"qa-6356ad2dc841","displayName":"QA 6356ad2dc841","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-94aef133-a3aa-440f-97e5-f4a5d6cf8a8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Location: /v1/accounts/qa-6356ad2dc841
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2544c0d9-36b3-4479-ab61-6ebd85e5eccc","handle":"qa-6356ad2dc841","displayName":"QA 6356ad2dc841","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.925868151Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d0e9ba8f-bf86-48ea-b457-83a1373c11df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0e9ba8f-bf86-48ea-b457-83a1373c11df
Content-Type: application/json

--- request body ---
{"handle":"qa-e1a4c0c23900","displayName":"QA e1a4c0c23900","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0e9ba8f-bf86-48ea-b457-83a1373c11df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 8
Location: /v1/accounts/qa-e1a4c0c23900
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4919a961-cadc-4b01-b1ba-6767cb335720","handle":"qa-e1a4c0c23900","displayName":"QA e1a4c0c23900","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.962386631Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-865e703b-f6c6-46ac-bb42-cd974ee65cef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-865e703b-f6c6-46ac-bb42-cd974ee65cef
Content-Type: application/json

--- request body ---
{"handle":"qa-6356ad2dc841","password":"****"}

--- response: 200 in 35 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-865e703b-f6c6-46ac-bb42-cd974ee65cef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2544c0d9-36b3-4479-ab61-6ebd85e5eccc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8c370d94-2eb4-42fa-b68d-d40fb3b91dbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c370d94-2eb4-42fa-b68d-d40fb3b91dbe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e1a4c0c23900","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8c370d94-2eb4-42fa-b68d-d40fb3b91dbe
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
Location: /v1/conversations/cnv_fb3dec2c-02f1-44c2-a10b-21b3c5314dac
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fb3dec2c-02f1-44c2-a10b-21b3c5314dac","subject":"Error contract","status":"open","region":"eu","participants":["qa-6356ad2dc841","qa-e1a4c0c23900"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:19.036139884Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_fb3dec2c-02f1-44c2-a10b-21b3c5314dac/close
correlation: qa-c4d80508-81f8-4026-8a85-5a38a6301424

--- request headers ---
Accept: application/json
X-Fault-Key: 232a7214-d6ad-45b2-933e-687315f6bac4
X-Fault: unavailable-once
X-Correlation-Id: qa-c4d80508-81f8-4026-8a85-5a38a6301424
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c4d80508-81f8-4026-8a85-5a38a6301424
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_fb3dec2c-02f1-44c2-a10b-21b3c5314dac/close","correlationId":"qa-c4d80508-81f8-4026-8a85-5a38a6301424"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e3dc6b75-40d7-4595-8009-8b87a862e279

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3dc6b75-40d7-4595-8009-8b87a862e279
Content-Type: application/json

--- request body ---
{"handle":"qa-e1a4c0c23900","password":"****"}

--- response: 200 in 41 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3dc6b75-40d7-4595-8009-8b87a862e279
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4919a961-cadc-4b01-b1ba-6767cb335720"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0593f1ef-0cf9-4d0b-a574-59fc72788f06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0593f1ef-0cf9-4d0b-a574-59fc72788f06
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0593f1ef-0cf9-4d0b-a574-59fc72788f06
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
correlation: qa-7c9f0a63-4465-48eb-ac18-cb25568f1ab4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c9f0a63-4465-48eb-ac18-cb25568f1ab4
Content-Type: application/json

--- request body ---
{"handle":"qa-e1a4c0c23900","password":"****"}

--- response: 401 in 26 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c9f0a63-4465-48eb-ac18-cb25568f1ab4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c9f0a63-4465-48eb-ac18-cb25568f1ab4"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e3c0fc44-0e87-4911-86ca-3b020f3ca665

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3c0fc44-0e87-4911-86ca-3b020f3ca665
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e3c0fc44-0e87-4911-86ca-3b020f3ca665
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
correlation: qa-7d4e42ef-5eb5-4e74-8121-c68b8067a8c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d4e42ef-5eb5-4e74-8121-c68b8067a8c4
Content-Type: application/json

--- request body ---
{"handle":"qa-6356ad2dc841","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d4e42ef-5eb5-4e74-8121-c68b8067a8c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d4e42ef-5eb5-4e74-8121-c68b8067a8c4"}
```

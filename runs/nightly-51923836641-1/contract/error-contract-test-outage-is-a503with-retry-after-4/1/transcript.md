# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-78abf7bc-62d4-4929-be1f-913c87e88191` |
| 2 | `POST /v1/accounts` | 201 | 68 | `qa-54c57824-c5f4-43df-8d77-f6a6e827d2a3` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-280eb331-e6c3-4c50-9c5c-f0663e5ce8c7` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-35511d18-bd32-41fd-a881-238dd2484718` |
| 5 | `DELETE /v1/accounts/me` | 503 | 36 | `qa-830187d9-5d07-425a-be8f-abcede289d52` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-8934ceaf-aa28-4b49-a289-fdab1f66e759` |
| 7 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-c72e0ce3-6678-4a49-a394-cc616c484ce1` |
| 8 | `POST /v1/auth/token` | 401 | 32 | `qa-91c887d9-70e6-40f7-a15a-e3db9a170139` |
| 9 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-2b156b4f-cd7f-44ed-b8ae-c19a297f87ba` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-f2685834-d3fc-4eca-9706-72b4bead2ea7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-78abf7bc-62d4-4929-be1f-913c87e88191

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78abf7bc-62d4-4929-be1f-913c87e88191
Content-Type: application/json

--- request body ---
{"handle":"qa-1cfd3018748e","displayName":"QA 1cfd3018748e","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-78abf7bc-62d4-4929-be1f-913c87e88191
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Location: /v1/accounts/qa-1cfd3018748e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5b242d08-d99f-45ee-9d2a-2aceb31b5034","handle":"qa-1cfd3018748e","displayName":"QA 1cfd3018748e","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.798232606Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-54c57824-c5f4-43df-8d77-f6a6e827d2a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54c57824-c5f4-43df-8d77-f6a6e827d2a3
Content-Type: application/json

--- request body ---
{"handle":"qa-6ec26d6d9da5","displayName":"QA 6ec26d6d9da5","password":"****","region":"eu"}

--- response: 201 in 68 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-54c57824-c5f4-43df-8d77-f6a6e827d2a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 8
Location: /v1/accounts/qa-6ec26d6d9da5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3714568a-bf62-46ba-b00f-74303cedb9a8","handle":"qa-6ec26d6d9da5","displayName":"QA 6ec26d6d9da5","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.884278459Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-280eb331-e6c3-4c50-9c5c-f0663e5ce8c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-280eb331-e6c3-4c50-9c5c-f0663e5ce8c7
Content-Type: application/json

--- request body ---
{"handle":"qa-1cfd3018748e","password":"****"}

--- response: 200 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-280eb331-e6c3-4c50-9c5c-f0663e5ce8c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5b242d08-d99f-45ee-9d2a-2aceb31b5034"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-35511d18-bd32-41fd-a881-238dd2484718

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35511d18-bd32-41fd-a881-238dd2484718
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6ec26d6d9da5","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-35511d18-bd32-41fd-a881-238dd2484718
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
Location: /v1/conversations/cnv_d550602b-0d2d-4162-8ca9-d53d2a0ff012
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d550602b-0d2d-4162-8ca9-d53d2a0ff012","subject":"Error contract","status":"open","region":"eu","participants":["qa-1cfd3018748e","qa-6ec26d6d9da5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:54.996603737Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-830187d9-5d07-425a-be8f-abcede289d52

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: aaa3cc16-2bfd-4cbd-bc06-48edcb26f6ba
X-Correlation-Id: qa-830187d9-5d07-425a-be8f-abcede289d52
Content-Type: application/json

--- response: 503 in 36 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-830187d9-5d07-425a-be8f-abcede289d52
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-830187d9-5d07-425a-be8f-abcede289d52"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8934ceaf-aa28-4b49-a289-fdab1f66e759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8934ceaf-aa28-4b49-a289-fdab1f66e759
Content-Type: application/json

--- request body ---
{"handle":"qa-6ec26d6d9da5","password":"****"}

--- response: 200 in 24 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-8934ceaf-aa28-4b49-a289-fdab1f66e759
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 462
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3714568a-bf62-46ba-b00f-74303cedb9a8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c72e0ce3-6678-4a49-a394-cc616c484ce1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c72e0ce3-6678-4a49-a394-cc616c484ce1
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c72e0ce3-6678-4a49-a394-cc616c484ce1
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
correlation: qa-91c887d9-70e6-40f7-a15a-e3db9a170139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91c887d9-70e6-40f7-a15a-e3db9a170139
Content-Type: application/json

--- request body ---
{"handle":"qa-6ec26d6d9da5","password":"****"}

--- response: 401 in 32 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91c887d9-70e6-40f7-a15a-e3db9a170139
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 452
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91c887d9-70e6-40f7-a15a-e3db9a170139"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2b156b4f-cd7f-44ed-b8ae-c19a297f87ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b156b4f-cd7f-44ed-b8ae-c19a297f87ba
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2b156b4f-cd7f-44ed-b8ae-c19a297f87ba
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
correlation: qa-f2685834-d3fc-4eca-9706-72b4bead2ea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2685834-d3fc-4eca-9706-72b4bead2ea7
Content-Type: application/json

--- request body ---
{"handle":"qa-1cfd3018748e","password":"****"}

--- response: 401 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2685834-d3fc-4eca-9706-72b4bead2ea7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2685834-d3fc-4eca-9706-72b4bead2ea7"}
```

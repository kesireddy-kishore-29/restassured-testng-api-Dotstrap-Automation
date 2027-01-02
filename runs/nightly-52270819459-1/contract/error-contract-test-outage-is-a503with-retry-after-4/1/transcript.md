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
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-9c39c473-58e7-45f2-9fdb-f12a73beae97` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-b9821696-872c-4a43-a7b0-8f21f5f1cca3` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-450dedbe-1bb3-440e-a5ce-7ab38ec398bd` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-857a57b3-28ae-496d-8616-2681e1c4fa27` |
| 5 | `DELETE /v1/accounts/me` | 503 | 25 | `qa-026eb243-d4b1-4a5d-8429-8e0289667077` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-d967eb70-71f3-4c88-9a26-acce65a2c406` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a67f6208-9b69-4cd6-9f4d-f6fb6b424348` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-7f1501f0-ffc7-49f4-8fe1-05053c0371b6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-db9bdccf-8179-4a6f-9d25-4cfcf3103c44` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-5d088655-1ca9-4fff-b5cc-e85cf66bdeba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9c39c473-58e7-45f2-9fdb-f12a73beae97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c39c473-58e7-45f2-9fdb-f12a73beae97
Content-Type: application/json

--- request body ---
{"handle":"qa-d148642b6225","displayName":"QA d148642b6225","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c39c473-58e7-45f2-9fdb-f12a73beae97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 9
Location: /v1/accounts/qa-d148642b6225
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cbae3a7e-a01f-461c-b445-c521e538494d","handle":"qa-d148642b6225","displayName":"QA d148642b6225","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.717752458Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b9821696-872c-4a43-a7b0-8f21f5f1cca3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9821696-872c-4a43-a7b0-8f21f5f1cca3
Content-Type: application/json

--- request body ---
{"handle":"qa-b0c44db3182e","displayName":"QA b0c44db3182e","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9821696-872c-4a43-a7b0-8f21f5f1cca3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 9
Location: /v1/accounts/qa-b0c44db3182e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_48c30ede-0f93-4e0e-ba22-6000853ecb33","handle":"qa-b0c44db3182e","displayName":"QA b0c44db3182e","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.782828307Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-450dedbe-1bb3-440e-a5ce-7ab38ec398bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-450dedbe-1bb3-440e-a5ce-7ab38ec398bd
Content-Type: application/json

--- request body ---
{"handle":"qa-d148642b6225","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-450dedbe-1bb3-440e-a5ce-7ab38ec398bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cbae3a7e-a01f-461c-b445-c521e538494d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-857a57b3-28ae-496d-8616-2681e1c4fa27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-857a57b3-28ae-496d-8616-2681e1c4fa27
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b0c44db3182e","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-857a57b3-28ae-496d-8616-2681e1c4fa27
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
Location: /v1/conversations/cnv_2bc72496-5b90-4789-a47e-61a394fe0868
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_2bc72496-5b90-4789-a47e-61a394fe0868","subject":"Error contract","status":"open","region":"eu","participants":["qa-d148642b6225","qa-b0c44db3182e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:24.892283750Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-026eb243-d4b1-4a5d-8429-8e0289667077

--- request headers ---
Accept: application/json
X-Fault-Key: 43614284-c428-4981-9365-72d5a6616ec1
X-Fault: unavailable-once
X-Correlation-Id: qa-026eb243-d4b1-4a5d-8429-8e0289667077
Content-Type: application/json

--- response: 503 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-026eb243-d4b1-4a5d-8429-8e0289667077
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-026eb243-d4b1-4a5d-8429-8e0289667077"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d967eb70-71f3-4c88-9a26-acce65a2c406

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d967eb70-71f3-4c88-9a26-acce65a2c406
Content-Type: application/json

--- request body ---
{"handle":"qa-b0c44db3182e","password":"****"}

--- response: 200 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d967eb70-71f3-4c88-9a26-acce65a2c406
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_48c30ede-0f93-4e0e-ba22-6000853ecb33"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a67f6208-9b69-4cd6-9f4d-f6fb6b424348

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a67f6208-9b69-4cd6-9f4d-f6fb6b424348
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a67f6208-9b69-4cd6-9f4d-f6fb6b424348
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
correlation: qa-7f1501f0-ffc7-49f4-8fe1-05053c0371b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f1501f0-ffc7-49f4-8fe1-05053c0371b6
Content-Type: application/json

--- request body ---
{"handle":"qa-b0c44db3182e","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f1501f0-ffc7-49f4-8fe1-05053c0371b6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7f1501f0-ffc7-49f4-8fe1-05053c0371b6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db9bdccf-8179-4a6f-9d25-4cfcf3103c44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db9bdccf-8179-4a6f-9d25-4cfcf3103c44
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db9bdccf-8179-4a6f-9d25-4cfcf3103c44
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
correlation: qa-5d088655-1ca9-4fff-b5cc-e85cf66bdeba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d088655-1ca9-4fff-b5cc-e85cf66bdeba
Content-Type: application/json

--- request body ---
{"handle":"qa-d148642b6225","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d088655-1ca9-4fff-b5cc-e85cf66bdeba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 444
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5d088655-1ca9-4fff-b5cc-e85cf66bdeba"}
```

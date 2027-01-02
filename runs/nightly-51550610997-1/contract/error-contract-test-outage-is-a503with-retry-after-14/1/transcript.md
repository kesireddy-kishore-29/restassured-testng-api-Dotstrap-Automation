# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-a6bfbee4-3ba2-4c8d-b364-53b56ccd912b` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-1aa61b44-fb4a-4e22-a282-549e8ad3bb18` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-85225a2b-df05-469a-b374-c44f249cf674` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-24e4a3f1-ebe2-4ada-914d-4a9c91a3a892` |
| 5 | `GET /v1/credits/ledger` | 503 | 14 | `qa-a8e739f2-bbf9-4763-8231-e7152f43b2f7` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-534a36b4-ce60-4559-bbbd-d38901580fdd` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-9d541dea-a7b4-4b7c-ac66-c35759793f79` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-2db56517-0c96-4989-8737-33b0f9a79f4c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-5b13fd59-02de-4227-8aff-2878815c98f6` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-ebb10894-6bc5-4f45-b1b1-c515aacd7e1e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a6bfbee4-3ba2-4c8d-b364-53b56ccd912b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6bfbee4-3ba2-4c8d-b364-53b56ccd912b
Content-Type: application/json

--- request body ---
{"handle":"qa-1b2594570c15","displayName":"QA 1b2594570c15","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6bfbee4-3ba2-4c8d-b364-53b56ccd912b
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
Location: /v1/accounts/qa-1b2594570c15
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6ace128-dea6-4352-a098-8cef7f5b6ef3","handle":"qa-1b2594570c15","displayName":"QA 1b2594570c15","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.733807823Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1aa61b44-fb4a-4e22-a282-549e8ad3bb18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1aa61b44-fb4a-4e22-a282-549e8ad3bb18
Content-Type: application/json

--- request body ---
{"handle":"qa-bfdcba376071","displayName":"QA bfdcba376071","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1aa61b44-fb4a-4e22-a282-549e8ad3bb18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 7
Location: /v1/accounts/qa-bfdcba376071
X-Served-Region: eu
Content-Length: 181

{"id":"acc_013235eb-3f9a-4abc-8d85-06e215ecd159","handle":"qa-bfdcba376071","displayName":"QA bfdcba376071","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.767854962Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-85225a2b-df05-469a-b374-c44f249cf674

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85225a2b-df05-469a-b374-c44f249cf674
Content-Type: application/json

--- request body ---
{"handle":"qa-1b2594570c15","password":"****"}

--- response: 200 in 20 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-85225a2b-df05-469a-b374-c44f249cf674
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6ace128-dea6-4352-a098-8cef7f5b6ef3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-24e4a3f1-ebe2-4ada-914d-4a9c91a3a892

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24e4a3f1-ebe2-4ada-914d-4a9c91a3a892
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bfdcba376071","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-24e4a3f1-ebe2-4ada-914d-4a9c91a3a892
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
Location: /v1/conversations/cnv_935916cd-e83c-48a5-8c91-56649086a789
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_935916cd-e83c-48a5-8c91-56649086a789","subject":"Error contract","status":"open","region":"eu","participants":["qa-1b2594570c15","qa-bfdcba376071"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.832254783Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a8e739f2-bbf9-4763-8231-e7152f43b2f7

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: a3e31ee6-6e7a-47aa-b0a8-537862aae15e
X-Correlation-Id: qa-a8e739f2-bbf9-4763-8231-e7152f43b2f7
Content-Type: application/json

--- response: 503 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8e739f2-bbf9-4763-8231-e7152f43b2f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-a8e739f2-bbf9-4763-8231-e7152f43b2f7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-534a36b4-ce60-4559-bbbd-d38901580fdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-534a36b4-ce60-4559-bbbd-d38901580fdd
Content-Type: application/json

--- request body ---
{"handle":"qa-bfdcba376071","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-534a36b4-ce60-4559-bbbd-d38901580fdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_013235eb-3f9a-4abc-8d85-06e215ecd159"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9d541dea-a7b4-4b7c-ac66-c35759793f79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d541dea-a7b4-4b7c-ac66-c35759793f79
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9d541dea-a7b4-4b7c-ac66-c35759793f79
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
correlation: qa-2db56517-0c96-4989-8737-33b0f9a79f4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2db56517-0c96-4989-8737-33b0f9a79f4c
Content-Type: application/json

--- request body ---
{"handle":"qa-bfdcba376071","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2db56517-0c96-4989-8737-33b0f9a79f4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2db56517-0c96-4989-8737-33b0f9a79f4c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b13fd59-02de-4227-8aff-2878815c98f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b13fd59-02de-4227-8aff-2878815c98f6
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b13fd59-02de-4227-8aff-2878815c98f6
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
correlation: qa-ebb10894-6bc5-4f45-b1b1-c515aacd7e1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebb10894-6bc5-4f45-b1b1-c515aacd7e1e
Content-Type: application/json

--- request body ---
{"handle":"qa-1b2594570c15","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ebb10894-6bc5-4f45-b1b1-c515aacd7e1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ebb10894-6bc5-4f45-b1b1-c515aacd7e1e"}
```

# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-f749f1e4-6dbf-4132-8c9d-35f5f8e10648` |
| 2 | `POST /v1/accounts` | 201 | 62 | `qa-c5197019-27f4-4368-b841-bfd727da2d36` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-52021081-e289-48ac-aef8-bf9f392d7d77` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-c078dc75-1b50-4618-96f1-7475f856b57e` |
| 5 | `POST /v1/credits/purchases` | 415 | 14 | `qa-cc8cd150-9026-4193-83eb-0c6d173b0bd0` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-6cbd28ee-b607-4a84-be8b-dbba18ebbb54` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-c1c4c861-4d2a-4b14-8702-45c821ff37b4` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-00169b0d-af07-44cb-8db7-066a39c635c6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-e4bd68f5-cde9-46a4-a9b1-8424ae8e911b` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-d912d4bc-324c-4c2e-b2f4-b26cd702a990` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f749f1e4-6dbf-4132-8c9d-35f5f8e10648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f749f1e4-6dbf-4132-8c9d-35f5f8e10648
Content-Type: application/json

--- request body ---
{"handle":"qa-abd8179215af","displayName":"QA abd8179215af","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f749f1e4-6dbf-4132-8c9d-35f5f8e10648
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Location: /v1/accounts/qa-abd8179215af
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7011aecc-abc9-40a7-8885-e0c7e01fe76b","handle":"qa-abd8179215af","displayName":"QA abd8179215af","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.091672194Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c5197019-27f4-4368-b841-bfd727da2d36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5197019-27f4-4368-b841-bfd727da2d36
Content-Type: application/json

--- request body ---
{"handle":"qa-cc72995585e9","displayName":"QA cc72995585e9","password":"****","region":"eu"}

--- response: 201 in 62 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5197019-27f4-4368-b841-bfd727da2d36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 7
Location: /v1/accounts/qa-cc72995585e9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_543306e7-3077-4d9b-a487-553495475076","handle":"qa-cc72995585e9","displayName":"QA cc72995585e9","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.161167938Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-52021081-e289-48ac-aef8-bf9f392d7d77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52021081-e289-48ac-aef8-bf9f392d7d77
Content-Type: application/json

--- request body ---
{"handle":"qa-abd8179215af","password":"****"}

--- response: 200 in 26 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-52021081-e289-48ac-aef8-bf9f392d7d77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7011aecc-abc9-40a7-8885-e0c7e01fe76b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c078dc75-1b50-4618-96f1-7475f856b57e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c078dc75-1b50-4618-96f1-7475f856b57e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cc72995585e9","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c078dc75-1b50-4618-96f1-7475f856b57e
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
Location: /v1/conversations/cnv_059bc9b2-111c-44bc-888f-a300b68bace1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_059bc9b2-111c-44bc-888f-a300b68bace1","subject":"Error contract","status":"open","region":"eu","participants":["qa-abd8179215af","qa-cc72995585e9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:21.228415880Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cc8cd150-9026-4193-83eb-0c6d173b0bd0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b80c6c6f4a6a4a4e926ac69eb65a84e7
X-Correlation-Id: qa-cc8cd150-9026-4193-83eb-0c6d173b0bd0
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc8cd150-9026-4193-83eb-0c6d173b0bd0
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-cc8cd150-9026-4193-83eb-0c6d173b0bd0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6cbd28ee-b607-4a84-be8b-dbba18ebbb54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cbd28ee-b607-4a84-be8b-dbba18ebbb54
Content-Type: application/json

--- request body ---
{"handle":"qa-cc72995585e9","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cbd28ee-b607-4a84-be8b-dbba18ebbb54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_543306e7-3077-4d9b-a487-553495475076"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1c4c861-4d2a-4b14-8702-45c821ff37b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1c4c861-4d2a-4b14-8702-45c821ff37b4
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1c4c861-4d2a-4b14-8702-45c821ff37b4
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
correlation: qa-00169b0d-af07-44cb-8db7-066a39c635c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00169b0d-af07-44cb-8db7-066a39c635c6
Content-Type: application/json

--- request body ---
{"handle":"qa-cc72995585e9","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00169b0d-af07-44cb-8db7-066a39c635c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-00169b0d-af07-44cb-8db7-066a39c635c6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4bd68f5-cde9-46a4-a9b1-8424ae8e911b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4bd68f5-cde9-46a4-a9b1-8424ae8e911b
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4bd68f5-cde9-46a4-a9b1-8424ae8e911b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-d912d4bc-324c-4c2e-b2f4-b26cd702a990

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d912d4bc-324c-4c2e-b2f4-b26cd702a990
Content-Type: application/json

--- request body ---
{"handle":"qa-abd8179215af","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d912d4bc-324c-4c2e-b2f4-b26cd702a990
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d912d4bc-324c-4c2e-b2f4-b26cd702a990"}
```

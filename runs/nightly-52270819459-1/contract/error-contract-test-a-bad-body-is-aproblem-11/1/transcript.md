# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-bdbb9541-42c3-474a-bf6f-48129da995fb` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-d2db2b3a-9aba-4dfe-aa09-776d78a550a9` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-36a19e79-b2ba-4154-8e79-c84299731342` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-9a126f37-0c36-46bc-b398-f5b7f7d1cd93` |
| 5 | `POST /v1/conversations` | 422 | 11 | `qa-36f9ad54-f2cd-4e8c-a21e-b130592f4014` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-2264abd8-04a4-41eb-8972-5d75dade887b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c57d2486-0f95-45bf-a09a-9e2ff69cb678` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-25569301-12b6-45a8-a7ab-a33cea5a555e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-18a4a180-2cd8-4ad7-b613-d5a0c291d95e` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-8e25bd88-5a03-4c82-a15e-3cc8460a23ea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bdbb9541-42c3-474a-bf6f-48129da995fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdbb9541-42c3-474a-bf6f-48129da995fb
Content-Type: application/json

--- request body ---
{"handle":"qa-0213d5300b19","displayName":"QA 0213d5300b19","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdbb9541-42c3-474a-bf6f-48129da995fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-0213d5300b19
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0c1a44d6-7b37-4b7f-8707-58ae6d73ecf3","handle":"qa-0213d5300b19","displayName":"QA 0213d5300b19","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.416008112Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d2db2b3a-9aba-4dfe-aa09-776d78a550a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2db2b3a-9aba-4dfe-aa09-776d78a550a9
Content-Type: application/json

--- request body ---
{"handle":"qa-38514f2a0841","displayName":"QA 38514f2a0841","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2db2b3a-9aba-4dfe-aa09-776d78a550a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 412
RateLimit-Reset: 8
Location: /v1/accounts/qa-38514f2a0841
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6d05b6bb-2677-4e8f-89c7-1cf3e2aa03da","handle":"qa-38514f2a0841","displayName":"QA 38514f2a0841","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.469688226Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-36a19e79-b2ba-4154-8e79-c84299731342

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36a19e79-b2ba-4154-8e79-c84299731342
Content-Type: application/json

--- request body ---
{"handle":"qa-0213d5300b19","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-36a19e79-b2ba-4154-8e79-c84299731342
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 408
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0c1a44d6-7b37-4b7f-8707-58ae6d73ecf3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9a126f37-0c36-46bc-b398-f5b7f7d1cd93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a126f37-0c36-46bc-b398-f5b7f7d1cd93
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-38514f2a0841","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a126f37-0c36-46bc-b398-f5b7f7d1cd93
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
Location: /v1/conversations/cnv_3bff4653-a1cd-489e-86b2-db306e67488f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3bff4653-a1cd-489e-86b2-db306e67488f","subject":"Error contract","status":"open","region":"eu","participants":["qa-0213d5300b19","qa-38514f2a0841"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.552865878Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-36f9ad54-f2cd-4e8c-a21e-b130592f4014

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36f9ad54-f2cd-4e8c-a21e-b130592f4014
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-38514f2a0841","subject":" ","message":"Hi"}

--- response: 422 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36f9ad54-f2cd-4e8c-a21e-b130592f4014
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-36f9ad54-f2cd-4e8c-a21e-b130592f4014","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2264abd8-04a4-41eb-8972-5d75dade887b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2264abd8-04a4-41eb-8972-5d75dade887b
Content-Type: application/json

--- request body ---
{"handle":"qa-38514f2a0841","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2264abd8-04a4-41eb-8972-5d75dade887b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6d05b6bb-2677-4e8f-89c7-1cf3e2aa03da"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c57d2486-0f95-45bf-a09a-9e2ff69cb678

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c57d2486-0f95-45bf-a09a-9e2ff69cb678
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c57d2486-0f95-45bf-a09a-9e2ff69cb678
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
correlation: qa-25569301-12b6-45a8-a7ab-a33cea5a555e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25569301-12b6-45a8-a7ab-a33cea5a555e
Content-Type: application/json

--- request body ---
{"handle":"qa-38514f2a0841","password":"****"}

--- response: 401 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-25569301-12b6-45a8-a7ab-a33cea5a555e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-25569301-12b6-45a8-a7ab-a33cea5a555e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-18a4a180-2cd8-4ad7-b613-d5a0c291d95e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18a4a180-2cd8-4ad7-b613-d5a0c291d95e
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-18a4a180-2cd8-4ad7-b613-d5a0c291d95e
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
correlation: qa-8e25bd88-5a03-4c82-a15e-3cc8460a23ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e25bd88-5a03-4c82-a15e-3cc8460a23ea
Content-Type: application/json

--- request body ---
{"handle":"qa-0213d5300b19","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e25bd88-5a03-4c82-a15e-3cc8460a23ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 365
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e25bd88-5a03-4c82-a15e-3cc8460a23ea"}
```

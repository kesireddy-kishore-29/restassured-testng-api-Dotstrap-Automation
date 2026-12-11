# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[12]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-075f9c52-b100-4044-8eed-d7e0192a6c5e` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-b5332038-54a2-41e1-844e-bf5286a848a0` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-8b9621c1-612e-4b53-8c18-69c800d17ef8` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-8f5f1cd6-c17d-4338-9461-3687ebd3f5fa` |
| 5 | `POST /v1/conversations/{id}/messages` | 400 | 22 | `qa-733a7faa-f930-46fc-a897-a83e014f6045` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-5b9b09e2-0457-426d-a399-26b7a5200bea` |
| 7 | `DELETE /v1/accounts/me` | 204 | 32 | `qa-c68ca2df-db6c-4679-b140-7c36b1085591` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-fff5f6db-4dc0-43af-a29a-ab68d05e3c39` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-a319d8b4-a076-4ce1-b37f-b5bc332281db` |
| 10 | `POST /v1/auth/token` | 401 | 15 | `qa-53c05d2a-ca0d-4bb8-86de-208458677c93` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-075f9c52-b100-4044-8eed-d7e0192a6c5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-075f9c52-b100-4044-8eed-d7e0192a6c5e
Content-Type: application/json

--- request body ---
{"handle":"qa-343ae1a59c7b","displayName":"QA 343ae1a59c7b","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-075f9c52-b100-4044-8eed-d7e0192a6c5e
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
Location: /v1/accounts/qa-343ae1a59c7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ed3292d2-757f-429a-b08d-a1eca4420365","handle":"qa-343ae1a59c7b","displayName":"QA 343ae1a59c7b","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.252970446Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b5332038-54a2-41e1-844e-bf5286a848a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5332038-54a2-41e1-844e-bf5286a848a0
Content-Type: application/json

--- request body ---
{"handle":"qa-6149cae36657","displayName":"QA 6149cae36657","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5332038-54a2-41e1-844e-bf5286a848a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Location: /v1/accounts/qa-6149cae36657
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f78c8eb-3c1a-4dcb-a7c2-69680635688e","handle":"qa-6149cae36657","displayName":"QA 6149cae36657","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.299978415Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8b9621c1-612e-4b53-8c18-69c800d17ef8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b9621c1-612e-4b53-8c18-69c800d17ef8
Content-Type: application/json

--- request body ---
{"handle":"qa-343ae1a59c7b","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b9621c1-612e-4b53-8c18-69c800d17ef8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ed3292d2-757f-429a-b08d-a1eca4420365"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8f5f1cd6-c17d-4338-9461-3687ebd3f5fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f5f1cd6-c17d-4338-9461-3687ebd3f5fa
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6149cae36657","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f5f1cd6-c17d-4338-9461-3687ebd3f5fa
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
Location: /v1/conversations/cnv_0d790fb3-5666-4833-bc88-4eea9e11041e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0d790fb3-5666-4833-bc88-4eea9e11041e","subject":"Error contract","status":"open","region":"eu","participants":["qa-343ae1a59c7b","qa-6149cae36657"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.383608286Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0d790fb3-5666-4833-bc88-4eea9e11041e/messages
correlation: qa-733a7faa-f930-46fc-a897-a83e014f6045

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-733a7faa-f930-46fc-a897-a83e014f6045
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-733a7faa-f930-46fc-a897-a83e014f6045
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
Content-Length: 308

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations/cnv_0d790fb3-5666-4833-bc88-4eea9e11041e/messages","correlationId":"qa-733a7faa-f930-46fc-a897-a83e014f6045"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5b9b09e2-0457-426d-a399-26b7a5200bea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b9b09e2-0457-426d-a399-26b7a5200bea
Content-Type: application/json

--- request body ---
{"handle":"qa-6149cae36657","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b9b09e2-0457-426d-a399-26b7a5200bea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 337
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f78c8eb-3c1a-4dcb-a7c2-69680635688e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c68ca2df-db6c-4679-b140-7c36b1085591

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c68ca2df-db6c-4679-b140-7c36b1085591
Content-Type: application/json

--- response: 204 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c68ca2df-db6c-4679-b140-7c36b1085591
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
correlation: qa-fff5f6db-4dc0-43af-a29a-ab68d05e3c39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fff5f6db-4dc0-43af-a29a-ab68d05e3c39
Content-Type: application/json

--- request body ---
{"handle":"qa-6149cae36657","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fff5f6db-4dc0-43af-a29a-ab68d05e3c39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fff5f6db-4dc0-43af-a29a-ab68d05e3c39"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a319d8b4-a076-4ce1-b37f-b5bc332281db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a319d8b4-a076-4ce1-b37f-b5bc332281db
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a319d8b4-a076-4ce1-b37f-b5bc332281db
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
correlation: qa-53c05d2a-ca0d-4bb8-86de-208458677c93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53c05d2a-ca0d-4bb8-86de-208458677c93
Content-Type: application/json

--- request body ---
{"handle":"qa-343ae1a59c7b","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53c05d2a-ca0d-4bb8-86de-208458677c93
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53c05d2a-ca0d-4bb8-86de-208458677c93"}
```

# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 39 | `qa-42bfa04d-a177-4e16-a54c-2fa84f3ae88c` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-887447a4-681e-46f1-9a7e-b32cab5680a9` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-8ebc0c30-464e-4e78-ae8d-b89b53b62b5a` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-e015f50c-4820-4918-bc79-c27cd805148a` |
| 5 | `POST /v1/conversations` | 503 | 11 | `qa-c2335c74-0da9-434e-a752-91e18292477a` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-5a1ea43b-3de8-4457-81c9-9dfe3dc6cc57` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8b3904c4-33dd-4489-814a-e148a28a1e6e` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-c8fc8029-4db5-4d2e-b47b-8b950c3a5861` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-21b40f11-6f46-4d0d-bb27-06f58facd54b` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-f4526c1d-2ff5-4149-90ef-621cb61bc37f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-42bfa04d-a177-4e16-a54c-2fa84f3ae88c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42bfa04d-a177-4e16-a54c-2fa84f3ae88c
Content-Type: application/json

--- request body ---
{"handle":"qa-e66678d3b20d","displayName":"QA e66678d3b20d","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-42bfa04d-a177-4e16-a54c-2fa84f3ae88c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 9
Location: /v1/accounts/qa-e66678d3b20d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_72c18037-5825-4c19-9095-cba5a466939c","handle":"qa-e66678d3b20d","displayName":"QA e66678d3b20d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.757517965Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-887447a4-681e-46f1-9a7e-b32cab5680a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-887447a4-681e-46f1-9a7e-b32cab5680a9
Content-Type: application/json

--- request body ---
{"handle":"qa-1792b89d9d96","displayName":"QA 1792b89d9d96","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-887447a4-681e-46f1-9a7e-b32cab5680a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 9
Location: /v1/accounts/qa-1792b89d9d96
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a1ddc30b-49ae-4b48-9516-f5177343bfed","handle":"qa-1792b89d9d96","displayName":"QA 1792b89d9d96","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.800715084Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8ebc0c30-464e-4e78-ae8d-b89b53b62b5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ebc0c30-464e-4e78-ae8d-b89b53b62b5a
Content-Type: application/json

--- request body ---
{"handle":"qa-e66678d3b20d","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ebc0c30-464e-4e78-ae8d-b89b53b62b5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_72c18037-5825-4c19-9095-cba5a466939c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e015f50c-4820-4918-bc79-c27cd805148a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e015f50c-4820-4918-bc79-c27cd805148a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1792b89d9d96","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e015f50c-4820-4918-bc79-c27cd805148a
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
Location: /v1/conversations/cnv_af08d059-ea4f-4f1c-9f8b-fdfc1cd84e8c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_af08d059-ea4f-4f1c-9f8b-fdfc1cd84e8c","subject":"Error contract","status":"open","region":"eu","participants":["qa-e66678d3b20d","qa-1792b89d9d96"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:24.854328928Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c2335c74-0da9-434e-a752-91e18292477a

--- request headers ---
Accept: application/json
X-Fault-Key: 7c7f29c1-4c30-4ba7-9879-c3d1175e7354
X-Fault: unavailable-once
X-Correlation-Id: qa-c2335c74-0da9-434e-a752-91e18292477a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e66678d3b20d","subject":"Probe","message":"Hi"}

--- response: 503 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2335c74-0da9-434e-a752-91e18292477a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-c2335c74-0da9-434e-a752-91e18292477a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5a1ea43b-3de8-4457-81c9-9dfe3dc6cc57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a1ea43b-3de8-4457-81c9-9dfe3dc6cc57
Content-Type: application/json

--- request body ---
{"handle":"qa-1792b89d9d96","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a1ea43b-3de8-4457-81c9-9dfe3dc6cc57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a1ddc30b-49ae-4b48-9516-f5177343bfed"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b3904c4-33dd-4489-814a-e148a28a1e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b3904c4-33dd-4489-814a-e148a28a1e6e
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b3904c4-33dd-4489-814a-e148a28a1e6e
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
correlation: qa-c8fc8029-4db5-4d2e-b47b-8b950c3a5861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8fc8029-4db5-4d2e-b47b-8b950c3a5861
Content-Type: application/json

--- request body ---
{"handle":"qa-1792b89d9d96","password":"****"}

--- response: 401 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8fc8029-4db5-4d2e-b47b-8b950c3a5861
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c8fc8029-4db5-4d2e-b47b-8b950c3a5861"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-21b40f11-6f46-4d0d-bb27-06f58facd54b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21b40f11-6f46-4d0d-bb27-06f58facd54b
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-21b40f11-6f46-4d0d-bb27-06f58facd54b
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
correlation: qa-f4526c1d-2ff5-4149-90ef-621cb61bc37f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4526c1d-2ff5-4149-90ef-621cb61bc37f
Content-Type: application/json

--- request body ---
{"handle":"qa-e66678d3b20d","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f4526c1d-2ff5-4149-90ef-621cb61bc37f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f4526c1d-2ff5-4149-90ef-621cb61bc37f"}
```

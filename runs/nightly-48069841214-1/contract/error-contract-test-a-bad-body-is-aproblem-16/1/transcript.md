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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-4430b507-1c6b-484b-8cee-6f9e4f90eac7` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-032513fd-817a-4d2e-bd98-21a0567e5b13` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-4fec6578-4e41-482c-b62d-8224d5e6a1e3` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-52dd18e2-e0ed-4edd-bd43-f4c9dd07a648` |
| 5 | `POST /v1/credits/purchases` | 415 | 13 | `qa-9cf335e5-3b09-447a-98b2-b79d24899c93` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-91f5f53c-f11c-4af5-808d-6160b9c48f8f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8452690f-b50f-4d05-8aa1-25063d5599b7` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-bf5bea34-dcb7-4eab-9d47-c90b9e893a29` |
| 9 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-3d3f233f-a082-4f69-9b60-2c14df203d1b` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-2dcfe706-cc89-40e5-8192-be10f8ebce9b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4430b507-1c6b-484b-8cee-6f9e4f90eac7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4430b507-1c6b-484b-8cee-6f9e4f90eac7
Content-Type: application/json

--- request body ---
{"handle":"qa-c9a50b0da11c","displayName":"QA c9a50b0da11c","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4430b507-1c6b-484b-8cee-6f9e4f90eac7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Location: /v1/accounts/qa-c9a50b0da11c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f682fd1c-025f-4765-8eee-ec9aae9a011b","handle":"qa-c9a50b0da11c","displayName":"QA c9a50b0da11c","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.785919033Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-032513fd-817a-4d2e-bd98-21a0567e5b13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-032513fd-817a-4d2e-bd98-21a0567e5b13
Content-Type: application/json

--- request body ---
{"handle":"qa-fcaace9b9a46","displayName":"QA fcaace9b9a46","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-032513fd-817a-4d2e-bd98-21a0567e5b13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Location: /v1/accounts/qa-fcaace9b9a46
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c8a5838d-cf19-4a5f-8020-c84d0c39e253","handle":"qa-fcaace9b9a46","displayName":"QA fcaace9b9a46","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.850079456Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4fec6578-4e41-482c-b62d-8224d5e6a1e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fec6578-4e41-482c-b62d-8224d5e6a1e3
Content-Type: application/json

--- request body ---
{"handle":"qa-c9a50b0da11c","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fec6578-4e41-482c-b62d-8224d5e6a1e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f682fd1c-025f-4765-8eee-ec9aae9a011b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-52dd18e2-e0ed-4edd-bd43-f4c9dd07a648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52dd18e2-e0ed-4edd-bd43-f4c9dd07a648
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fcaace9b9a46","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-52dd18e2-e0ed-4edd-bd43-f4c9dd07a648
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
Location: /v1/conversations/cnv_789bd199-8a2e-4911-9189-de26819c1a8f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_789bd199-8a2e-4911-9189-de26819c1a8f","subject":"Error contract","status":"open","region":"eu","participants":["qa-c9a50b0da11c","qa-fcaace9b9a46"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.930860342Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9cf335e5-3b09-447a-98b2-b79d24899c93

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f51b955ad9c641fb961d16aab82932b2
X-Correlation-Id: qa-9cf335e5-3b09-447a-98b2-b79d24899c93
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cf335e5-3b09-447a-98b2-b79d24899c93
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-9cf335e5-3b09-447a-98b2-b79d24899c93"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-91f5f53c-f11c-4af5-808d-6160b9c48f8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91f5f53c-f11c-4af5-808d-6160b9c48f8f
Content-Type: application/json

--- request body ---
{"handle":"qa-fcaace9b9a46","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-91f5f53c-f11c-4af5-808d-6160b9c48f8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c8a5838d-cf19-4a5f-8020-c84d0c39e253"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8452690f-b50f-4d05-8aa1-25063d5599b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8452690f-b50f-4d05-8aa1-25063d5599b7
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8452690f-b50f-4d05-8aa1-25063d5599b7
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
correlation: qa-bf5bea34-dcb7-4eab-9d47-c90b9e893a29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf5bea34-dcb7-4eab-9d47-c90b9e893a29
Content-Type: application/json

--- request body ---
{"handle":"qa-fcaace9b9a46","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf5bea34-dcb7-4eab-9d47-c90b9e893a29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bf5bea34-dcb7-4eab-9d47-c90b9e893a29"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d3f233f-a082-4f69-9b60-2c14df203d1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d3f233f-a082-4f69-9b60-2c14df203d1b
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d3f233f-a082-4f69-9b60-2c14df203d1b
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
correlation: qa-2dcfe706-cc89-40e5-8192-be10f8ebce9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dcfe706-cc89-40e5-8192-be10f8ebce9b
Content-Type: application/json

--- request body ---
{"handle":"qa-c9a50b0da11c","password":"****"}

--- response: 401 in 3 ms ---
Date: Tue, 08 Dec 2026 13:25:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2dcfe706-cc89-40e5-8192-be10f8ebce9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2dcfe706-cc89-40e5-8192-be10f8ebce9b"}
```

# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[13]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-fd3d4a37-2db5-42b0-bc3e-0e3f3a1e0039` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-21407da2-3fdc-49be-b700-7b8d50a76263` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-935bdb4d-708e-445c-843d-d0e0226b198e` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-eab171cb-b14d-4cfc-ad70-9abcbfa141af` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 45 | `qa-d108bee8-f381-48ff-a721-a40496c3f8fd` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-a9aebf32-8a56-4712-9dd9-4a915df30eea` |
| 7 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-ce69142c-a059-40d1-ba12-6efff63768ed` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-7c9d19a6-dac7-414f-b07e-29e8dd7e3cbe` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-616d5387-74e5-4357-a594-de678f9a13b8` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-555b3b66-eaff-4c75-9b9d-662b67cc36df` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fd3d4a37-2db5-42b0-bc3e-0e3f3a1e0039

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd3d4a37-2db5-42b0-bc3e-0e3f3a1e0039
Content-Type: application/json

--- request body ---
{"handle":"qa-2e5c1ef09a5e","displayName":"QA 2e5c1ef09a5e","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd3d4a37-2db5-42b0-bc3e-0e3f3a1e0039
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Location: /v1/accounts/qa-2e5c1ef09a5e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e63ce18b-fe9f-4473-b1a2-9d1249a5f4e8","handle":"qa-2e5c1ef09a5e","displayName":"QA 2e5c1ef09a5e","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.283280200Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-21407da2-3fdc-49be-b700-7b8d50a76263

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21407da2-3fdc-49be-b700-7b8d50a76263
Content-Type: application/json

--- request body ---
{"handle":"qa-7560715f8f30","displayName":"QA 7560715f8f30","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-21407da2-3fdc-49be-b700-7b8d50a76263
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 7
Location: /v1/accounts/qa-7560715f8f30
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5bd99279-b94a-4436-8b93-28fd0197c99e","handle":"qa-7560715f8f30","displayName":"QA 7560715f8f30","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.313198273Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-935bdb4d-708e-445c-843d-d0e0226b198e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-935bdb4d-708e-445c-843d-d0e0226b198e
Content-Type: application/json

--- request body ---
{"handle":"qa-2e5c1ef09a5e","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-935bdb4d-708e-445c-843d-d0e0226b198e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e63ce18b-fe9f-4473-b1a2-9d1249a5f4e8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-eab171cb-b14d-4cfc-ad70-9abcbfa141af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eab171cb-b14d-4cfc-ad70-9abcbfa141af
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7560715f8f30","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-eab171cb-b14d-4cfc-ad70-9abcbfa141af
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
Location: /v1/conversations/cnv_c40f940a-0cd1-4cf5-8190-250b1863d539
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c40f940a-0cd1-4cf5-8190-250b1863d539","subject":"Error contract","status":"open","region":"eu","participants":["qa-2e5c1ef09a5e","qa-7560715f8f30"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.394323195Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c40f940a-0cd1-4cf5-8190-250b1863d539/messages
correlation: qa-d108bee8-f381-48ff-a721-a40496c3f8fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d108bee8-f381-48ff-a721-a40496c3f8fd
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 45 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d108bee8-f381-48ff-a721-a40496c3f8fd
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
Content-Length: 307

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_c40f940a-0cd1-4cf5-8190-250b1863d539/messages","correlationId":"qa-d108bee8-f381-48ff-a721-a40496c3f8fd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a9aebf32-8a56-4712-9dd9-4a915df30eea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9aebf32-8a56-4712-9dd9-4a915df30eea
Content-Type: application/json

--- request body ---
{"handle":"qa-7560715f8f30","password":"****"}

--- response: 200 in 38 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9aebf32-8a56-4712-9dd9-4a915df30eea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5bd99279-b94a-4436-8b93-28fd0197c99e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce69142c-a059-40d1-ba12-6efff63768ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce69142c-a059-40d1-ba12-6efff63768ed
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce69142c-a059-40d1-ba12-6efff63768ed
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
correlation: qa-7c9d19a6-dac7-414f-b07e-29e8dd7e3cbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c9d19a6-dac7-414f-b07e-29e8dd7e3cbe
Content-Type: application/json

--- request body ---
{"handle":"qa-7560715f8f30","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c9d19a6-dac7-414f-b07e-29e8dd7e3cbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c9d19a6-dac7-414f-b07e-29e8dd7e3cbe"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-616d5387-74e5-4357-a594-de678f9a13b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-616d5387-74e5-4357-a594-de678f9a13b8
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-616d5387-74e5-4357-a594-de678f9a13b8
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
correlation: qa-555b3b66-eaff-4c75-9b9d-662b67cc36df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-555b3b66-eaff-4c75-9b9d-662b67cc36df
Content-Type: application/json

--- request body ---
{"handle":"qa-2e5c1ef09a5e","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-555b3b66-eaff-4c75-9b9d-662b67cc36df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-555b3b66-eaff-4c75-9b9d-662b67cc36df"}
```

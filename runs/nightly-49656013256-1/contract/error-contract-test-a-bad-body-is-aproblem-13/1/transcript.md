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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-60566881-fe90-424f-b7f6-c5eb4010fef0` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-d65457f3-758b-4b4a-abdc-89520b03a3cd` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-1b2a01de-52f0-43c6-b97a-619c65fddc8c` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-48d990b0-37d1-4c3b-a208-0538e5f1bfcb` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 12 | `qa-c19f6d5c-273a-4a30-9b64-5bdca08d0d06` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-158e4c10-4c26-4f9a-b569-fbbb3edb17b7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-71136921-0a1f-4889-aa16-9f63982bb4a6` |
| 8 | `POST /v1/auth/token` | 401 | 35 | `qa-4abb1060-183a-49b3-8494-f50374a65b58` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-f751788f-dde0-4f88-a021-7fc92e3e43ae` |
| 10 | `POST /v1/auth/token` | 401 | 31 | `qa-1668a9a4-6afd-46a8-96d3-e6815e5007d3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-60566881-fe90-424f-b7f6-c5eb4010fef0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60566881-fe90-424f-b7f6-c5eb4010fef0
Content-Type: application/json

--- request body ---
{"handle":"qa-6e0f5063e63e","displayName":"QA 6e0f5063e63e","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-60566881-fe90-424f-b7f6-c5eb4010fef0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 362
RateLimit-Reset: 6
Location: /v1/accounts/qa-6e0f5063e63e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e3f3877a-afea-43b1-859c-50dee2dee80f","handle":"qa-6e0f5063e63e","displayName":"QA 6e0f5063e63e","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.665505192Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d65457f3-758b-4b4a-abdc-89520b03a3cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d65457f3-758b-4b4a-abdc-89520b03a3cd
Content-Type: application/json

--- request body ---
{"handle":"qa-1a33717ab0e1","displayName":"QA 1a33717ab0e1","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d65457f3-758b-4b4a-abdc-89520b03a3cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 6
Location: /v1/accounts/qa-1a33717ab0e1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e66d2d5-4d62-4622-8466-304f86c1d010","handle":"qa-1a33717ab0e1","displayName":"QA 1a33717ab0e1","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.746487967Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1b2a01de-52f0-43c6-b97a-619c65fddc8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b2a01de-52f0-43c6-b97a-619c65fddc8c
Content-Type: application/json

--- request body ---
{"handle":"qa-6e0f5063e63e","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b2a01de-52f0-43c6-b97a-619c65fddc8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e3f3877a-afea-43b1-859c-50dee2dee80f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-48d990b0-37d1-4c3b-a208-0538e5f1bfcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48d990b0-37d1-4c3b-a208-0538e5f1bfcb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1a33717ab0e1","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-48d990b0-37d1-4c3b-a208-0538e5f1bfcb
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
Location: /v1/conversations/cnv_59402da4-c81a-49b5-9487-72f2768a546f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_59402da4-c81a-49b5-9487-72f2768a546f","subject":"Error contract","status":"open","region":"eu","participants":["qa-6e0f5063e63e","qa-1a33717ab0e1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.827959173Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_59402da4-c81a-49b5-9487-72f2768a546f/messages
correlation: qa-c19f6d5c-273a-4a30-9b64-5bdca08d0d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c19f6d5c-273a-4a30-9b64-5bdca08d0d06
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c19f6d5c-273a-4a30-9b64-5bdca08d0d06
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_59402da4-c81a-49b5-9487-72f2768a546f/messages","correlationId":"qa-c19f6d5c-273a-4a30-9b64-5bdca08d0d06"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-158e4c10-4c26-4f9a-b569-fbbb3edb17b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-158e4c10-4c26-4f9a-b569-fbbb3edb17b7
Content-Type: application/json

--- request body ---
{"handle":"qa-1a33717ab0e1","password":"****"}

--- response: 200 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-158e4c10-4c26-4f9a-b569-fbbb3edb17b7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e66d2d5-4d62-4622-8466-304f86c1d010"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-71136921-0a1f-4889-aa16-9f63982bb4a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71136921-0a1f-4889-aa16-9f63982bb4a6
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-71136921-0a1f-4889-aa16-9f63982bb4a6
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
correlation: qa-4abb1060-183a-49b3-8494-f50374a65b58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4abb1060-183a-49b3-8494-f50374a65b58
Content-Type: application/json

--- request body ---
{"handle":"qa-1a33717ab0e1","password":"****"}

--- response: 401 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4abb1060-183a-49b3-8494-f50374a65b58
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4abb1060-183a-49b3-8494-f50374a65b58"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f751788f-dde0-4f88-a021-7fc92e3e43ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f751788f-dde0-4f88-a021-7fc92e3e43ae
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f751788f-dde0-4f88-a021-7fc92e3e43ae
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
correlation: qa-1668a9a4-6afd-46a8-96d3-e6815e5007d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1668a9a4-6afd-46a8-96d3-e6815e5007d3
Content-Type: application/json

--- request body ---
{"handle":"qa-6e0f5063e63e","password":"****"}

--- response: 401 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1668a9a4-6afd-46a8-96d3-e6815e5007d3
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1668a9a4-6afd-46a8-96d3-e6815e5007d3"}
```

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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-6d977220-535f-4937-9858-6874220d6c04` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-309c48c5-ce62-43b5-8af0-2b83a845075c` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-8aac43be-5195-430d-bcc2-e0254e6ab066` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-b119c577-3ac1-4d72-9a67-dddb9ed31b3f` |
| 5 | `POST /v1/conversations/{id}/messages` | 415 | 8 | `qa-8fd6ef7e-e0c2-41ad-a126-e65463788929` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-2f5220ff-28ca-492a-a61d-66cfb6cf52e3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-e8e0c189-fbcb-425e-9b78-23e3e9b73032` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-0f833bea-861e-49af-b467-d5f8980afd83` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e1eb2a38-4f75-4bcc-8a37-d9949b262928` |
| 10 | `POST /v1/auth/token` | 401 | 38 | `qa-14d0bf0d-2617-4140-ab71-0120a5a8ac17` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6d977220-535f-4937-9858-6874220d6c04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d977220-535f-4937-9858-6874220d6c04
Content-Type: application/json

--- request body ---
{"handle":"qa-7aaf186fb830","displayName":"QA 7aaf186fb830","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6d977220-535f-4937-9858-6874220d6c04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 8
Location: /v1/accounts/qa-7aaf186fb830
X-Served-Region: eu
Content-Length: 181

{"id":"acc_97ef6e0f-7243-4728-8523-2ec954ac40e6","handle":"qa-7aaf186fb830","displayName":"QA 7aaf186fb830","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.833604722Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-309c48c5-ce62-43b5-8af0-2b83a845075c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-309c48c5-ce62-43b5-8af0-2b83a845075c
Content-Type: application/json

--- request body ---
{"handle":"qa-9f5e8ec11d33","displayName":"QA 9f5e8ec11d33","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-309c48c5-ce62-43b5-8af0-2b83a845075c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 8
Location: /v1/accounts/qa-9f5e8ec11d33
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9aa6adc-de6e-4f60-9033-0ffe92170805","handle":"qa-9f5e8ec11d33","displayName":"QA 9f5e8ec11d33","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.860043587Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8aac43be-5195-430d-bcc2-e0254e6ab066

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aac43be-5195-430d-bcc2-e0254e6ab066
Content-Type: application/json

--- request body ---
{"handle":"qa-7aaf186fb830","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-8aac43be-5195-430d-bcc2-e0254e6ab066
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97ef6e0f-7243-4728-8523-2ec954ac40e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b119c577-3ac1-4d72-9a67-dddb9ed31b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b119c577-3ac1-4d72-9a67-dddb9ed31b3f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9f5e8ec11d33","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b119c577-3ac1-4d72-9a67-dddb9ed31b3f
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
Location: /v1/conversations/cnv_7c384fe9-a45f-4c42-8fd5-0d53ae3066fb
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7c384fe9-a45f-4c42-8fd5-0d53ae3066fb","subject":"Error contract","status":"open","region":"eu","participants":["qa-7aaf186fb830","qa-9f5e8ec11d33"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.907577855Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7c384fe9-a45f-4c42-8fd5-0d53ae3066fb/messages
correlation: qa-8fd6ef7e-e0c2-41ad-a126-e65463788929

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fd6ef7e-e0c2-41ad-a126-e65463788929
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fd6ef7e-e0c2-41ad-a126-e65463788929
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

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations/cnv_7c384fe9-a45f-4c42-8fd5-0d53ae3066fb/messages","correlationId":"qa-8fd6ef7e-e0c2-41ad-a126-e65463788929"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2f5220ff-28ca-492a-a61d-66cfb6cf52e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f5220ff-28ca-492a-a61d-66cfb6cf52e3
Content-Type: application/json

--- request body ---
{"handle":"qa-9f5e8ec11d33","password":"****"}

--- response: 200 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f5220ff-28ca-492a-a61d-66cfb6cf52e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9aa6adc-de6e-4f60-9033-0ffe92170805"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e8e0c189-fbcb-425e-9b78-23e3e9b73032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e0c189-fbcb-425e-9b78-23e3e9b73032
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e8e0c189-fbcb-425e-9b78-23e3e9b73032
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
correlation: qa-0f833bea-861e-49af-b467-d5f8980afd83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f833bea-861e-49af-b467-d5f8980afd83
Content-Type: application/json

--- request body ---
{"handle":"qa-9f5e8ec11d33","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f833bea-861e-49af-b467-d5f8980afd83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f833bea-861e-49af-b467-d5f8980afd83"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e1eb2a38-4f75-4bcc-8a37-d9949b262928

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1eb2a38-4f75-4bcc-8a37-d9949b262928
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e1eb2a38-4f75-4bcc-8a37-d9949b262928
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
correlation: qa-14d0bf0d-2617-4140-ab71-0120a5a8ac17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14d0bf0d-2617-4140-ab71-0120a5a8ac17
Content-Type: application/json

--- request body ---
{"handle":"qa-7aaf186fb830","password":"****"}

--- response: 401 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14d0bf0d-2617-4140-ab71-0120a5a8ac17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14d0bf0d-2617-4140-ab71-0120a5a8ac17"}
```

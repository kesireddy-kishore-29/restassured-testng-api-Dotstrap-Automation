# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 555 | `qa-21f0418d-0c39-4307-89d4-719462a03c99` |
| 2 | `POST /v1/accounts` | 201 | 71 | `qa-e8ef16e0-60dc-46d5-a4a8-c38d700188ec` |
| 3 | `POST /v1/auth/token` | 200 | 84 | `qa-b67b5cee-9069-4a5c-a737-f40e9319d9a9` |
| 4 | `POST /v1/conversations` | 201 | 79 | `qa-263cf2da-9fc3-4049-9026-abb6e1fe2b56` |
| 5 | `POST /v1/auth/token` | 415 | 63 | `qa-4a73c713-54f9-4d21-b9ae-50dff12bfc8e` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-c6aab474-1629-46c6-b390-fdb9b614016b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-2bc8bd39-9e82-48d7-8191-a74524c31309` |
| 8 | `POST /v1/auth/token` | 401 | 41 | `qa-7c56d0ed-50f8-45d0-8826-f7f18ae2736a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-ce19eb9e-2bfc-46a0-89e4-30ce046a3a01` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-f1828667-e7b9-42f5-9dbd-a9351a84e119` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-21f0418d-0c39-4307-89d4-719462a03c99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21f0418d-0c39-4307-89d4-719462a03c99
Content-Type: application/json

--- request body ---
{"handle":"qa-02eacbdb2d5f","displayName":"QA 02eacbdb2d5f","password":"****","region":"eu"}

--- response: 201 in 555 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-21f0418d-0c39-4307-89d4-719462a03c99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-02eacbdb2d5f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e571528c-237c-4995-ba34-f45fe87354bf","handle":"qa-02eacbdb2d5f","displayName":"QA 02eacbdb2d5f","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.622069269Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e8ef16e0-60dc-46d5-a4a8-c38d700188ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8ef16e0-60dc-46d5-a4a8-c38d700188ec
Content-Type: application/json

--- request body ---
{"handle":"qa-327cd79661a2","displayName":"QA 327cd79661a2","password":"****","region":"eu"}

--- response: 201 in 71 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8ef16e0-60dc-46d5-a4a8-c38d700188ec
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-327cd79661a2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_faaefc6b-15d0-44b7-8cf9-d55c100749a4","handle":"qa-327cd79661a2","displayName":"QA 327cd79661a2","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.934817156Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b67b5cee-9069-4a5c-a737-f40e9319d9a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67b5cee-9069-4a5c-a737-f40e9319d9a9
Content-Type: application/json

--- request body ---
{"handle":"qa-02eacbdb2d5f","password":"****"}

--- response: 200 in 84 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b67b5cee-9069-4a5c-a737-f40e9319d9a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e571528c-237c-4995-ba34-f45fe87354bf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-263cf2da-9fc3-4049-9026-abb6e1fe2b56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-263cf2da-9fc3-4049-9026-abb6e1fe2b56
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-327cd79661a2","subject":"Error contract","message":"Hi"}

--- response: 201 in 79 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-263cf2da-9fc3-4049-9026-abb6e1fe2b56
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
Location: /v1/conversations/cnv_ea763e4a-9850-47ff-972b-1e40f070b533
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ea763e4a-9850-47ff-972b-1e40f070b533","subject":"Error contract","status":"open","region":"eu","participants":["qa-02eacbdb2d5f","qa-327cd79661a2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.182964080Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-4a73c713-54f9-4d21-b9ae-50dff12bfc8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a73c713-54f9-4d21-b9ae-50dff12bfc8e
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 63 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a73c713-54f9-4d21-b9ae-50dff12bfc8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 548
RateLimit-Reset: 10
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-4a73c713-54f9-4d21-b9ae-50dff12bfc8e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c6aab474-1629-46c6-b390-fdb9b614016b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6aab474-1629-46c6-b390-fdb9b614016b
Content-Type: application/json

--- request body ---
{"handle":"qa-327cd79661a2","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6aab474-1629-46c6-b390-fdb9b614016b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_faaefc6b-15d0-44b7-8cf9-d55c100749a4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2bc8bd39-9e82-48d7-8191-a74524c31309

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bc8bd39-9e82-48d7-8191-a74524c31309
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2bc8bd39-9e82-48d7-8191-a74524c31309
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
correlation: qa-7c56d0ed-50f8-45d0-8826-f7f18ae2736a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c56d0ed-50f8-45d0-8826-f7f18ae2736a
Content-Type: application/json

--- request body ---
{"handle":"qa-327cd79661a2","password":"****"}

--- response: 401 in 41 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c56d0ed-50f8-45d0-8826-f7f18ae2736a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 529
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c56d0ed-50f8-45d0-8826-f7f18ae2736a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce19eb9e-2bfc-46a0-89e4-30ce046a3a01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce19eb9e-2bfc-46a0-89e4-30ce046a3a01
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce19eb9e-2bfc-46a0-89e4-30ce046a3a01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-f1828667-e7b9-42f5-9dbd-a9351a84e119

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f1828667-e7b9-42f5-9dbd-a9351a84e119
Content-Type: application/json

--- request body ---
{"handle":"qa-02eacbdb2d5f","password":"****"}

--- response: 401 in 28 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f1828667-e7b9-42f5-9dbd-a9351a84e119
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 520
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f1828667-e7b9-42f5-9dbd-a9351a84e119"}
```

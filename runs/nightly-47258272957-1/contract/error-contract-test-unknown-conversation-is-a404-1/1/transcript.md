# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 73 | `qa-ff93636e-2392-4383-9564-aa54dfb26d67` |
| 2 | `POST /v1/auth/token` | 200 | 36 | `qa-7da54897-59aa-4c95-9ffd-14102badf1d2` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 22 | `qa-b84744ff-80dd-4733-80d2-f661441a8614` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a527db41-a2cb-456d-a2ee-f774033dbde1` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-7dc1200a-1012-4eef-98e6-d9ba0614b63a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ff93636e-2392-4383-9564-aa54dfb26d67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff93636e-2392-4383-9564-aa54dfb26d67
Content-Type: application/json

--- request body ---
{"handle":"qa-4b25d86db6d7","displayName":"QA 4b25d86db6d7","password":"****","region":"eu"}

--- response: 201 in 73 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff93636e-2392-4383-9564-aa54dfb26d67
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 5
Location: /v1/accounts/qa-4b25d86db6d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1a2dea68-8d6e-440a-865d-dd7e08e8d4d9","handle":"qa-4b25d86db6d7","displayName":"QA 4b25d86db6d7","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.861207188Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7da54897-59aa-4c95-9ffd-14102badf1d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7da54897-59aa-4c95-9ffd-14102badf1d2
Content-Type: application/json

--- request body ---
{"handle":"qa-4b25d86db6d7","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7da54897-59aa-4c95-9ffd-14102badf1d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a2dea68-8d6e-440a-865d-dd7e08e8d4d9"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-b84744ff-80dd-4733-80d2-f661441a8614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b84744ff-80dd-4733-80d2-f661441a8614
Content-Type: application/json

--- response: 404 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b84744ff-80dd-4733-80d2-f661441a8614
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-b84744ff-80dd-4733-80d2-f661441a8614"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a527db41-a2cb-456d-a2ee-f774033dbde1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a527db41-a2cb-456d-a2ee-f774033dbde1
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a527db41-a2cb-456d-a2ee-f774033dbde1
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

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-7dc1200a-1012-4eef-98e6-d9ba0614b63a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dc1200a-1012-4eef-98e6-d9ba0614b63a
Content-Type: application/json

--- request body ---
{"handle":"qa-4b25d86db6d7","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7dc1200a-1012-4eef-98e6-d9ba0614b63a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7dc1200a-1012-4eef-98e6-d9ba0614b63a"}
```

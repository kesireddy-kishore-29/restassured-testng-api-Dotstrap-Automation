# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 421 | `qa-336f87c3-5fc8-45d4-8cc7-a84a6e248993` |
| 2 | `POST /v1/auth/token` | 200 | 53 | `qa-739d341d-cbf4-46f6-b068-58ea524905ce` |
| 3 | `PATCH /v1/accounts/me` | 200 | 35 | `qa-d74ac9d2-a4ad-481a-96c7-1367542a8abf` |
| 4 | `GET /v1/accounts/me` | 200 | 15 | `qa-9237b727-c424-4ea4-99b3-d8cf75a831c2` |
| 5 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-41d61e6d-cd05-45eb-a159-2cb1be14ae77` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-950af59f-e5fc-46fc-b471-edf474dbc89d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-336f87c3-5fc8-45d4-8cc7-a84a6e248993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336f87c3-5fc8-45d4-8cc7-a84a6e248993
Content-Type: application/json

--- request body ---
{"handle":"qa-8090c0ace925","displayName":"QA 8090c0ace925","password":"****","region":"eu"}

--- response: 201 in 421 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-336f87c3-5fc8-45d4-8cc7-a84a6e248993
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-8090c0ace925
X-Served-Region: eu
Content-Length: 181

{"id":"acc_427220da-2231-4ed5-be44-878d3eb2efbc","handle":"qa-8090c0ace925","displayName":"QA 8090c0ace925","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.222877385Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-739d341d-cbf4-46f6-b068-58ea524905ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-739d341d-cbf4-46f6-b068-58ea524905ce
Content-Type: application/json

--- request body ---
{"handle":"qa-8090c0ace925","password":"****"}

--- response: 200 in 53 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-739d341d-cbf4-46f6-b068-58ea524905ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_427220da-2231-4ed5-be44-878d3eb2efbc"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-d74ac9d2-a4ad-481a-96c7-1367542a8abf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d74ac9d2-a4ad-481a-96c7-1367542a8abf
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-d74ac9d2-a4ad-481a-96c7-1367542a8abf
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
Content-Length: 179

{"id":"acc_427220da-2231-4ed5-be44-878d3eb2efbc","handle":"qa-8090c0ace925","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.222877385Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-9237b727-c424-4ea4-99b3-d8cf75a831c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9237b727-c424-4ea4-99b3-d8cf75a831c2
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-9237b727-c424-4ea4-99b3-d8cf75a831c2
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
Content-Length: 179

{"id":"acc_427220da-2231-4ed5-be44-878d3eb2efbc","handle":"qa-8090c0ace925","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.222877385Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-41d61e6d-cd05-45eb-a159-2cb1be14ae77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41d61e6d-cd05-45eb-a159-2cb1be14ae77
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-41d61e6d-cd05-45eb-a159-2cb1be14ae77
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-950af59f-e5fc-46fc-b471-edf474dbc89d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-950af59f-e5fc-46fc-b471-edf474dbc89d
Content-Type: application/json

--- request body ---
{"handle":"qa-8090c0ace925","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-950af59f-e5fc-46fc-b471-edf474dbc89d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-950af59f-e5fc-46fc-b471-edf474dbc89d"}
```

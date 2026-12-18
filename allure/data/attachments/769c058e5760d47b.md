# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-b1653d53-3e3c-4d9d-b7fc-99f1de4f0cbb` |
| 2 | `POST /v1/auth/token` | 200 | 5 | `qa-29113652-45a1-478b-92c0-f72c00c16237` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 5 | `qa-950bafb5-62db-44ba-95e8-77ff194c2005` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-0b4d258a-df56-422d-8a97-9fb34e9f81b4` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-14db7b4c-2785-4525-8f6e-fa17e567b8c2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b1653d53-3e3c-4d9d-b7fc-99f1de4f0cbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1653d53-3e3c-4d9d-b7fc-99f1de4f0cbb
Content-Type: application/json

--- request body ---
{"handle":"qa-28845d4041d2","displayName":"QA 28845d4041d2","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1653d53-3e3c-4d9d-b7fc-99f1de4f0cbb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Location: /v1/accounts/qa-28845d4041d2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_72d921e8-a8a6-4661-8b75-5d29ac7509df","handle":"qa-28845d4041d2","displayName":"QA 28845d4041d2","region":"eu","role":"user","createdAt":"2026-12-18T08:28:20.192321869Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-29113652-45a1-478b-92c0-f72c00c16237

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29113652-45a1-478b-92c0-f72c00c16237
Content-Type: application/json

--- request body ---
{"handle":"qa-28845d4041d2","password":"****"}

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-29113652-45a1-478b-92c0-f72c00c16237
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_72d921e8-a8a6-4661-8b75-5d29ac7509df"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-950bafb5-62db-44ba-95e8-77ff194c2005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-950bafb5-62db-44ba-95e8-77ff194c2005
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-950bafb5-62db-44ba-95e8-77ff194c2005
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-950bafb5-62db-44ba-95e8-77ff194c2005"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0b4d258a-df56-422d-8a97-9fb34e9f81b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b4d258a-df56-422d-8a97-9fb34e9f81b4
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0b4d258a-df56-422d-8a97-9fb34e9f81b4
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
correlation: qa-14db7b4c-2785-4525-8f6e-fa17e567b8c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14db7b4c-2785-4525-8f6e-fa17e567b8c2
Content-Type: application/json

--- request body ---
{"handle":"qa-28845d4041d2","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-14db7b4c-2785-4525-8f6e-fa17e567b8c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-14db7b4c-2785-4525-8f6e-fa17e567b8c2"}
```

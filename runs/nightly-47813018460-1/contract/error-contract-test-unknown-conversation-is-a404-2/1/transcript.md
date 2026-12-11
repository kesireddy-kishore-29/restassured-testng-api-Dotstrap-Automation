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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-9e1806a5-d165-4ae8-8c4d-46c6c7b71cba` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-66aa6a7f-d523-47a4-a187-86752f33670a` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 9 | `qa-a8539db1-0112-4975-9985-9459ed353bd7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-c413aec6-558f-4e10-9345-f71e0438ea99` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-d28cb35e-49f4-4a3d-9809-431b73e6207b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e1806a5-d165-4ae8-8c4d-46c6c7b71cba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e1806a5-d165-4ae8-8c4d-46c6c7b71cba
Content-Type: application/json

--- request body ---
{"handle":"qa-c209943b703f","displayName":"QA c209943b703f","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e1806a5-d165-4ae8-8c4d-46c6c7b71cba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 5
Location: /v1/accounts/qa-c209943b703f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_688f3d69-9831-4224-893a-24f99fd0d842","handle":"qa-c209943b703f","displayName":"QA c209943b703f","region":"eu","role":"user","createdAt":"2026-12-07T11:44:53.165133891Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-66aa6a7f-d523-47a4-a187-86752f33670a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66aa6a7f-d523-47a4-a187-86752f33670a
Content-Type: application/json

--- request body ---
{"handle":"qa-c209943b703f","password":"****"}

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-66aa6a7f-d523-47a4-a187-86752f33670a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_688f3d69-9831-4224-893a-24f99fd0d842"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-a8539db1-0112-4975-9985-9459ed353bd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8539db1-0112-4975-9985-9459ed353bd7
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a8539db1-0112-4975-9985-9459ed353bd7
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-a8539db1-0112-4975-9985-9459ed353bd7"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c413aec6-558f-4e10-9345-f71e0438ea99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c413aec6-558f-4e10-9345-f71e0438ea99
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c413aec6-558f-4e10-9345-f71e0438ea99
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
correlation: qa-d28cb35e-49f4-4a3d-9809-431b73e6207b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d28cb35e-49f4-4a3d-9809-431b73e6207b
Content-Type: application/json

--- request body ---
{"handle":"qa-c209943b703f","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d28cb35e-49f4-4a3d-9809-431b73e6207b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d28cb35e-49f4-4a3d-9809-431b73e6207b"}
```

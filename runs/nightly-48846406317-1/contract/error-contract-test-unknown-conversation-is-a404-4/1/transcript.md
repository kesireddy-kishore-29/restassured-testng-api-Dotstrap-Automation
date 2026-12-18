# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-956cefea-6d7d-4587-9d00-6f4c921f5a18` |
| 2 | `POST /v1/auth/token` | 200 | 11 | `qa-060348ff-c178-46fb-b010-89550298df85` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 8 | `qa-ad31bf21-ad53-4bd2-a409-6010e457081b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3b44bb82-13c5-405a-a306-34c01abaff05` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-40e17592-bec7-48c7-a1ee-3d50c53d9f8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-956cefea-6d7d-4587-9d00-6f4c921f5a18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-956cefea-6d7d-4587-9d00-6f4c921f5a18
Content-Type: application/json

--- request body ---
{"handle":"qa-63e7285ec5d5","displayName":"QA 63e7285ec5d5","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-956cefea-6d7d-4587-9d00-6f4c921f5a18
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
Location: /v1/accounts/qa-63e7285ec5d5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_672359c0-2eea-4741-94a8-c552bb6db5b5","handle":"qa-63e7285ec5d5","displayName":"QA 63e7285ec5d5","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.769485053Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-060348ff-c178-46fb-b010-89550298df85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-060348ff-c178-46fb-b010-89550298df85
Content-Type: application/json

--- request body ---
{"handle":"qa-63e7285ec5d5","password":"****"}

--- response: 200 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-060348ff-c178-46fb-b010-89550298df85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 272
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_672359c0-2eea-4741-94a8-c552bb6db5b5"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-ad31bf21-ad53-4bd2-a409-6010e457081b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad31bf21-ad53-4bd2-a409-6010e457081b
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad31bf21-ad53-4bd2-a409-6010e457081b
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-ad31bf21-ad53-4bd2-a409-6010e457081b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3b44bb82-13c5-405a-a306-34c01abaff05

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b44bb82-13c5-405a-a306-34c01abaff05
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3b44bb82-13c5-405a-a306-34c01abaff05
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
correlation: qa-40e17592-bec7-48c7-a1ee-3d50c53d9f8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40e17592-bec7-48c7-a1ee-3d50c53d9f8f
Content-Type: application/json

--- request body ---
{"handle":"qa-63e7285ec5d5","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40e17592-bec7-48c7-a1ee-3d50c53d9f8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40e17592-bec7-48c7-a1ee-3d50c53d9f8f"}
```

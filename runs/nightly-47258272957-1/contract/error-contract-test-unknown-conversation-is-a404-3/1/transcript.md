# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-81d1920f-98c0-402e-88df-0468b20ea06f` |
| 2 | `POST /v1/auth/token` | 200 | 36 | `qa-0face7be-a613-435b-95f3-0ff03cecd61c` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 17 | `qa-998d5d4c-7713-456a-ac7b-f4371aafc05b` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3a9106a6-9b9d-4ade-87bf-c31f6ac56044` |
| 5 | `POST /v1/auth/token` | 401 | 18 | `qa-624068e6-4f66-49a6-9527-2393a183377b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-81d1920f-98c0-402e-88df-0468b20ea06f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81d1920f-98c0-402e-88df-0468b20ea06f
Content-Type: application/json

--- request body ---
{"handle":"qa-f6b94ee9dc61","displayName":"QA f6b94ee9dc61","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-81d1920f-98c0-402e-88df-0468b20ea06f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 288
RateLimit-Reset: 5
Location: /v1/accounts/qa-f6b94ee9dc61
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3518d6b8-3262-40e4-8bf1-505609036967","handle":"qa-f6b94ee9dc61","displayName":"QA f6b94ee9dc61","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.864339818Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0face7be-a613-435b-95f3-0ff03cecd61c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0face7be-a613-435b-95f3-0ff03cecd61c
Content-Type: application/json

--- request body ---
{"handle":"qa-f6b94ee9dc61","password":"****"}

--- response: 200 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0face7be-a613-435b-95f3-0ff03cecd61c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3518d6b8-3262-40e4-8bf1-505609036967"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-998d5d4c-7713-456a-ac7b-f4371aafc05b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-998d5d4c-7713-456a-ac7b-f4371aafc05b
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-998d5d4c-7713-456a-ac7b-f4371aafc05b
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-998d5d4c-7713-456a-ac7b-f4371aafc05b"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a9106a6-9b9d-4ade-87bf-c31f6ac56044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a9106a6-9b9d-4ade-87bf-c31f6ac56044
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a9106a6-9b9d-4ade-87bf-c31f6ac56044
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
correlation: qa-624068e6-4f66-49a6-9527-2393a183377b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-624068e6-4f66-49a6-9527-2393a183377b
Content-Type: application/json

--- request body ---
{"handle":"qa-f6b94ee9dc61","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-624068e6-4f66-49a6-9527-2393a183377b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-624068e6-4f66-49a6-9527-2393a183377b"}
```

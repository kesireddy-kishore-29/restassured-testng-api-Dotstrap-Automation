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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-03095063-9818-4728-97b1-390a375ef5d1` |
| 2 | `POST /v1/auth/token` | 200 | 5 | `qa-f2dc5f9f-b497-4639-b7be-5ab952cd61c5` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 7 | `qa-b40dd862-5a16-40d5-8bab-e14f51ac9128` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-e88ef983-d84b-47c4-8e82-adeed823005d` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-71808f14-f831-48f9-aee8-f8c3074715ff` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-03095063-9818-4728-97b1-390a375ef5d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03095063-9818-4728-97b1-390a375ef5d1
Content-Type: application/json

--- request body ---
{"handle":"qa-290ae4ebf8e2","displayName":"QA 290ae4ebf8e2","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-03095063-9818-4728-97b1-390a375ef5d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Location: /v1/accounts/qa-290ae4ebf8e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63e553a2-0329-4fa9-9f89-4064979fd856","handle":"qa-290ae4ebf8e2","displayName":"QA 290ae4ebf8e2","region":"eu","role":"user","createdAt":"2026-12-03T00:40:42.362512630Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f2dc5f9f-b497-4639-b7be-5ab952cd61c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2dc5f9f-b497-4639-b7be-5ab952cd61c5
Content-Type: application/json

--- request body ---
{"handle":"qa-290ae4ebf8e2","password":"****"}

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2dc5f9f-b497-4639-b7be-5ab952cd61c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63e553a2-0329-4fa9-9f89-4064979fd856"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-b40dd862-5a16-40d5-8bab-e14f51ac9128

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b40dd862-5a16-40d5-8bab-e14f51ac9128
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b40dd862-5a16-40d5-8bab-e14f51ac9128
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-b40dd862-5a16-40d5-8bab-e14f51ac9128"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e88ef983-d84b-47c4-8e82-adeed823005d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e88ef983-d84b-47c4-8e82-adeed823005d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e88ef983-d84b-47c4-8e82-adeed823005d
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
correlation: qa-71808f14-f831-48f9-aee8-f8c3074715ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71808f14-f831-48f9-aee8-f8c3074715ff
Content-Type: application/json

--- request body ---
{"handle":"qa-290ae4ebf8e2","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-71808f14-f831-48f9-aee8-f8c3074715ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-71808f14-f831-48f9-aee8-f8c3074715ff"}
```

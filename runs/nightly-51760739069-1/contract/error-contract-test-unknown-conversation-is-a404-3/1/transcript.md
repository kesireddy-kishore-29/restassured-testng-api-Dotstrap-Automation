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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-42093375-97e1-44ef-b4cf-1e479d5f9b84` |
| 2 | `POST /v1/auth/token` | 200 | 32 | `qa-30a2a4ac-7343-487c-ae30-63f61a2b6d8f` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 23 | `qa-13fce8d1-78c3-4b59-af80-967d60612700` |
| 4 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-df1872da-5a7a-43ef-8a9e-1a714e4727fc` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-722b7fd3-7c89-4cd5-aa73-629bb721d855` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-42093375-97e1-44ef-b4cf-1e479d5f9b84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42093375-97e1-44ef-b4cf-1e479d5f9b84
Content-Type: application/json

--- request body ---
{"handle":"qa-a3195a853dc0","displayName":"QA a3195a853dc0","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-42093375-97e1-44ef-b4cf-1e479d5f9b84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Location: /v1/accounts/qa-a3195a853dc0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_25cd520e-f21a-418f-8965-f51f12698c5b","handle":"qa-a3195a853dc0","displayName":"QA a3195a853dc0","region":"eu","role":"user","createdAt":"2026-12-25T09:11:15.933955393Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-30a2a4ac-7343-487c-ae30-63f61a2b6d8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30a2a4ac-7343-487c-ae30-63f61a2b6d8f
Content-Type: application/json

--- request body ---
{"handle":"qa-a3195a853dc0","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 25 Dec 2026 09:11:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-30a2a4ac-7343-487c-ae30-63f61a2b6d8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_25cd520e-f21a-418f-8965-f51f12698c5b"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-13fce8d1-78c3-4b59-af80-967d60612700

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13fce8d1-78c3-4b59-af80-967d60612700
Content-Type: application/json

--- response: 404 in 23 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13fce8d1-78c3-4b59-af80-967d60612700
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-13fce8d1-78c3-4b59-af80-967d60612700"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-df1872da-5a7a-43ef-8a9e-1a714e4727fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df1872da-5a7a-43ef-8a9e-1a714e4727fc
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-df1872da-5a7a-43ef-8a9e-1a714e4727fc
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
correlation: qa-722b7fd3-7c89-4cd5-aa73-629bb721d855

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-722b7fd3-7c89-4cd5-aa73-629bb721d855
Content-Type: application/json

--- request body ---
{"handle":"qa-a3195a853dc0","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-722b7fd3-7c89-4cd5-aa73-629bb721d855
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-722b7fd3-7c89-4cd5-aa73-629bb721d855"}
```

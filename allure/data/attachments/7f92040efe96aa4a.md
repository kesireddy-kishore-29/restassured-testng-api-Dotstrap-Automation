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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-473dbde7-3881-4036-8e44-58445ca3e9c3` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-4454e670-6f0f-4f03-bd73-b6f5cb773eec` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 5 | `qa-548bbab7-1053-419f-a125-b9f10002faf0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-68a5fead-2877-459a-b51e-793e3ddc00c2` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-df534f74-08df-4c46-b22b-ac8777a614cf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-473dbde7-3881-4036-8e44-58445ca3e9c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-473dbde7-3881-4036-8e44-58445ca3e9c3
Content-Type: application/json

--- request body ---
{"handle":"qa-4dd7d962f0eb","displayName":"QA 4dd7d962f0eb","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-473dbde7-3881-4036-8e44-58445ca3e9c3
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
Location: /v1/accounts/qa-4dd7d962f0eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_032ae1d5-2999-49b4-9742-b73e189044ed","handle":"qa-4dd7d962f0eb","displayName":"QA 4dd7d962f0eb","region":"eu","role":"user","createdAt":"2026-12-11T18:22:19.563304366Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4454e670-6f0f-4f03-bd73-b6f5cb773eec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4454e670-6f0f-4f03-bd73-b6f5cb773eec
Content-Type: application/json

--- request body ---
{"handle":"qa-4dd7d962f0eb","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-4454e670-6f0f-4f03-bd73-b6f5cb773eec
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_032ae1d5-2999-49b4-9742-b73e189044ed"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-548bbab7-1053-419f-a125-b9f10002faf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-548bbab7-1053-419f-a125-b9f10002faf0
Content-Type: application/json

--- response: 404 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-548bbab7-1053-419f-a125-b9f10002faf0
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-548bbab7-1053-419f-a125-b9f10002faf0"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-68a5fead-2877-459a-b51e-793e3ddc00c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68a5fead-2877-459a-b51e-793e3ddc00c2
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-68a5fead-2877-459a-b51e-793e3ddc00c2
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
correlation: qa-df534f74-08df-4c46-b22b-ac8777a614cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df534f74-08df-4c46-b22b-ac8777a614cf
Content-Type: application/json

--- request body ---
{"handle":"qa-4dd7d962f0eb","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df534f74-08df-4c46-b22b-ac8777a614cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df534f74-08df-4c46-b22b-ac8777a614cf"}
```

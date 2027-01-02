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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-1e25c22d-7d9b-4184-a8fe-ac84646a1dce` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-7391eaf1-7124-4718-ba7a-6ebe40899a6e` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 16 | `qa-00dfd84f-fd2c-4cc1-897e-3319d40efe22` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5961d711-e02a-4255-9fa2-035848f8ae43` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-5fce1992-cf41-498f-916c-919487275ecb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1e25c22d-7d9b-4184-a8fe-ac84646a1dce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e25c22d-7d9b-4184-a8fe-ac84646a1dce
Content-Type: application/json

--- request body ---
{"handle":"qa-58b25b15719e","displayName":"QA 58b25b15719e","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e25c22d-7d9b-4184-a8fe-ac84646a1dce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 6
Location: /v1/accounts/qa-58b25b15719e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_19fa47df-a287-4cf4-8de1-8feb3a4a8c51","handle":"qa-58b25b15719e","displayName":"QA 58b25b15719e","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.160176599Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-7391eaf1-7124-4718-ba7a-6ebe40899a6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7391eaf1-7124-4718-ba7a-6ebe40899a6e
Content-Type: application/json

--- request body ---
{"handle":"qa-58b25b15719e","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-7391eaf1-7124-4718-ba7a-6ebe40899a6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19fa47df-a287-4cf4-8de1-8feb3a4a8c51"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-00dfd84f-fd2c-4cc1-897e-3319d40efe22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00dfd84f-fd2c-4cc1-897e-3319d40efe22
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-00dfd84f-fd2c-4cc1-897e-3319d40efe22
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-00dfd84f-fd2c-4cc1-897e-3319d40efe22"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5961d711-e02a-4255-9fa2-035848f8ae43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5961d711-e02a-4255-9fa2-035848f8ae43
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5961d711-e02a-4255-9fa2-035848f8ae43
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
correlation: qa-5fce1992-cf41-498f-916c-919487275ecb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fce1992-cf41-498f-916c-919487275ecb
Content-Type: application/json

--- request body ---
{"handle":"qa-58b25b15719e","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fce1992-cf41-498f-916c-919487275ecb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5fce1992-cf41-498f-916c-919487275ecb"}
```

# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-2ef73962-30dc-4c61-ba43-fcfd0a0d133a` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-57c82e8e-e999-4273-bf6b-2d291a2feb5c` |
| 3 | `GET /v1/conversations/{id}` | 404 | 15 | `qa-629badc5-3e76-42d3-807a-b85a3a56a1e3` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e0a40901-e73c-4f53-86b3-acd023de42b1` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-8610b410-2b45-4f5d-84d1-5655542c9613` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2ef73962-30dc-4c61-ba43-fcfd0a0d133a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ef73962-30dc-4c61-ba43-fcfd0a0d133a
Content-Type: application/json

--- request body ---
{"handle":"qa-4c9b10c8d72f","displayName":"QA 4c9b10c8d72f","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ef73962-30dc-4c61-ba43-fcfd0a0d133a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 289
RateLimit-Reset: 7
Location: /v1/accounts/qa-4c9b10c8d72f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0c4d95f-72a9-4daa-8879-13c392328a4b","handle":"qa-4c9b10c8d72f","displayName":"QA 4c9b10c8d72f","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.823458547Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-57c82e8e-e999-4273-bf6b-2d291a2feb5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57c82e8e-e999-4273-bf6b-2d291a2feb5c
Content-Type: application/json

--- request body ---
{"handle":"qa-4c9b10c8d72f","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-57c82e8e-e999-4273-bf6b-2d291a2feb5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0c4d95f-72a9-4daa-8879-13c392328a4b"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-629badc5-3e76-42d3-807a-b85a3a56a1e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-629badc5-3e76-42d3-807a-b85a3a56a1e3
Content-Type: application/json

--- response: 404 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-629badc5-3e76-42d3-807a-b85a3a56a1e3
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-629badc5-3e76-42d3-807a-b85a3a56a1e3"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e0a40901-e73c-4f53-86b3-acd023de42b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0a40901-e73c-4f53-86b3-acd023de42b1
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e0a40901-e73c-4f53-86b3-acd023de42b1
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
correlation: qa-8610b410-2b45-4f5d-84d1-5655542c9613

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8610b410-2b45-4f5d-84d1-5655542c9613
Content-Type: application/json

--- request body ---
{"handle":"qa-4c9b10c8d72f","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8610b410-2b45-4f5d-84d1-5655542c9613
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8610b410-2b45-4f5d-84d1-5655542c9613"}
```

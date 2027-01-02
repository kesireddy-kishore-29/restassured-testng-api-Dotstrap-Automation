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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-14ad7d27-2dc8-438c-a715-38eee169e8f3` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-2fff5354-d965-435c-92a3-a2061898f152` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 12 | `qa-8c2cd0f1-ae62-456c-ae83-0ef8bb022cd4` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-927129b9-3733-4f57-a4d0-5e78797a5381` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-f15faca4-64eb-4f3e-918f-11642ac99a27` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-14ad7d27-2dc8-438c-a715-38eee169e8f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14ad7d27-2dc8-438c-a715-38eee169e8f3
Content-Type: application/json

--- request body ---
{"handle":"qa-4c12dfb65ca3","displayName":"QA 4c12dfb65ca3","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-14ad7d27-2dc8-438c-a715-38eee169e8f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 8
Location: /v1/accounts/qa-4c12dfb65ca3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4aae5ed7-0207-4cd5-b5ec-04ccdc93fd0a","handle":"qa-4c12dfb65ca3","displayName":"QA 4c12dfb65ca3","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.959709979Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2fff5354-d965-435c-92a3-a2061898f152

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fff5354-d965-435c-92a3-a2061898f152
Content-Type: application/json

--- request body ---
{"handle":"qa-4c12dfb65ca3","password":"****"}

--- response: 200 in 23 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fff5354-d965-435c-92a3-a2061898f152
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4aae5ed7-0207-4cd5-b5ec-04ccdc93fd0a"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-8c2cd0f1-ae62-456c-ae83-0ef8bb022cd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c2cd0f1-ae62-456c-ae83-0ef8bb022cd4
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c2cd0f1-ae62-456c-ae83-0ef8bb022cd4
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-8c2cd0f1-ae62-456c-ae83-0ef8bb022cd4"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-927129b9-3733-4f57-a4d0-5e78797a5381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-927129b9-3733-4f57-a4d0-5e78797a5381
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-927129b9-3733-4f57-a4d0-5e78797a5381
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
correlation: qa-f15faca4-64eb-4f3e-918f-11642ac99a27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f15faca4-64eb-4f3e-918f-11642ac99a27
Content-Type: application/json

--- request body ---
{"handle":"qa-4c12dfb65ca3","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f15faca4-64eb-4f3e-918f-11642ac99a27
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f15faca4-64eb-4f3e-918f-11642ac99a27"}
```

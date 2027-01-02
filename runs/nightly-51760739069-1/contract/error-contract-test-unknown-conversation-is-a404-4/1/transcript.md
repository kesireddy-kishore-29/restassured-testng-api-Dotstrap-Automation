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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-8655037a-b45e-4390-8f13-c08dfa2c0c62` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-9d499975-95fa-4e65-80d0-2fee37e1105c` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 9 | `qa-2c4d9e8d-1f0a-4629-9159-7df4be9eeaa2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-7aa31578-4a95-4f3a-8e2a-05b9f3256cf6` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-207167e5-a497-4251-bf42-17c9f9a73d1a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8655037a-b45e-4390-8f13-c08dfa2c0c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8655037a-b45e-4390-8f13-c08dfa2c0c62
Content-Type: application/json

--- request body ---
{"handle":"qa-c3606c935846","displayName":"QA c3606c935846","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8655037a-b45e-4390-8f13-c08dfa2c0c62
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 6
Location: /v1/accounts/qa-c3606c935846
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8561e57c-c407-41f6-833a-6475d179cf00","handle":"qa-c3606c935846","displayName":"QA c3606c935846","region":"eu","role":"user","createdAt":"2026-12-25T09:11:16.147996597Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9d499975-95fa-4e65-80d0-2fee37e1105c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d499975-95fa-4e65-80d0-2fee37e1105c
Content-Type: application/json

--- request body ---
{"handle":"qa-c3606c935846","password":"****"}

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d499975-95fa-4e65-80d0-2fee37e1105c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8561e57c-c407-41f6-833a-6475d179cf00"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-2c4d9e8d-1f0a-4629-9159-7df4be9eeaa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c4d9e8d-1f0a-4629-9159-7df4be9eeaa2
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c4d9e8d-1f0a-4629-9159-7df4be9eeaa2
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-2c4d9e8d-1f0a-4629-9159-7df4be9eeaa2"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7aa31578-4a95-4f3a-8e2a-05b9f3256cf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aa31578-4a95-4f3a-8e2a-05b9f3256cf6
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7aa31578-4a95-4f3a-8e2a-05b9f3256cf6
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
correlation: qa-207167e5-a497-4251-bf42-17c9f9a73d1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-207167e5-a497-4251-bf42-17c9f9a73d1a
Content-Type: application/json

--- request body ---
{"handle":"qa-c3606c935846","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-207167e5-a497-4251-bf42-17c9f9a73d1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-207167e5-a497-4251-bf42-17c9f9a73d1a"}
```

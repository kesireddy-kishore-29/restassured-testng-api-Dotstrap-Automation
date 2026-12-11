# Transcript: The owner reads back exactly what was created

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#ownerReadsBackTheAccountAsCreated` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-7a5e826c-d362-4e9b-9931-0c371181596a` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-3fa7bcfb-b614-4286-9e30-1435479ffa7f` |
| 3 | `GET /v1/accounts/me` | 200 | 4 | `qa-f70858e2-b2fd-4cec-bad4-3a5249e17416` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-381203fa-2619-4392-a0b5-c0a741c4639b` |
| 5 | `POST /v1/auth/token` | 401 | 4 | `qa-2469c338-31a9-4c22-80e2-cbdb3e08653a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7a5e826c-d362-4e9b-9931-0c371181596a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a5e826c-d362-4e9b-9931-0c371181596a
Content-Type: application/json

--- request body ---
{"handle":"qa-0e2a754350d0","displayName":"QA 0e2a754350d0","password":"****","region":"in"}

--- response: 201 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a5e826c-d362-4e9b-9931-0c371181596a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-0e2a754350d0
X-Served-Region: in
Content-Length: 181

{"id":"acc_d290acb0-7c83-4666-97e3-7e0693acd2af","handle":"qa-0e2a754350d0","displayName":"QA 0e2a754350d0","region":"in","role":"user","createdAt":"2026-12-01T19:31:44.003232950Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3fa7bcfb-b614-4286-9e30-1435479ffa7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fa7bcfb-b614-4286-9e30-1435479ffa7f
Content-Type: application/json

--- request body ---
{"handle":"qa-0e2a754350d0","password":"****"}

--- response: 200 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fa7bcfb-b614-4286-9e30-1435479ffa7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d290acb0-7c83-4666-97e3-7e0693acd2af"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-f70858e2-b2fd-4cec-bad4-3a5249e17416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f70858e2-b2fd-4cec-bad4-3a5249e17416
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-f70858e2-b2fd-4cec-bad4-3a5249e17416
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
X-Served-Region: in
Content-Length: 181

{"id":"acc_d290acb0-7c83-4666-97e3-7e0693acd2af","handle":"qa-0e2a754350d0","displayName":"QA 0e2a754350d0","region":"in","role":"user","createdAt":"2026-12-01T19:31:44.003232950Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-381203fa-2619-4392-a0b5-c0a741c4639b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-381203fa-2619-4392-a0b5-c0a741c4639b
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-381203fa-2619-4392-a0b5-c0a741c4639b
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
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-2469c338-31a9-4c22-80e2-cbdb3e08653a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2469c338-31a9-4c22-80e2-cbdb3e08653a
Content-Type: application/json

--- request body ---
{"handle":"qa-0e2a754350d0","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2469c338-31a9-4c22-80e2-cbdb3e08653a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2469c338-31a9-4c22-80e2-cbdb3e08653a"}
```

# Transcript: A new account can sign in and read itself back

| | |
|---|---|
| Test | `com.qaautomation.tests.smoke.HealthSmokeTest#newAccountCanSignInAndReadItself` |
| Features | FEAT-ACCT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 397 | `qa-0b5841ba-3420-4af9-bcb7-f85134cd40f8` |
| 2 | `POST /v1/auth/token` | 200 | 66 | `qa-0204aa81-34b0-4740-ac76-1817c8455681` |
| 3 | `GET /v1/accounts/me` | 200 | 39 | `qa-38060ab7-1cab-4386-a1fa-264101d9c18f` |
| 4 | `GET /v1/accounts/me` | 200 | 19 | `qa-2d805385-cb1f-4639-9e81-4e23541ab3bc` |
| 5 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-c059767c-faa0-43fa-90a2-75097bb12faf` |
| 6 | `POST /v1/auth/token` | 401 | 15 | `qa-db686d27-c444-476c-a190-83fad0625ccd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0b5841ba-3420-4af9-bcb7-f85134cd40f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b5841ba-3420-4af9-bcb7-f85134cd40f8
Content-Type: application/json

--- request body ---
{"handle":"qa-e01c6edda6ea","displayName":"QA e01c6edda6ea","password":"****","region":"eu"}

--- response: 201 in 397 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b5841ba-3420-4af9-bcb7-f85134cd40f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-e01c6edda6ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c2e2fc74-1460-4acb-8b84-1707a315799a","handle":"qa-e01c6edda6ea","displayName":"QA e01c6edda6ea","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.453136270Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0204aa81-34b0-4740-ac76-1817c8455681

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0204aa81-34b0-4740-ac76-1817c8455681
Content-Type: application/json

--- request body ---
{"handle":"qa-e01c6edda6ea","password":"****"}

--- response: 200 in 66 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0204aa81-34b0-4740-ac76-1817c8455681
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c2e2fc74-1460-4acb-8b84-1707a315799a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-38060ab7-1cab-4386-a1fa-264101d9c18f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38060ab7-1cab-4386-a1fa-264101d9c18f
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-38060ab7-1cab-4386-a1fa-264101d9c18f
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
Content-Length: 181

{"id":"acc_c2e2fc74-1460-4acb-8b84-1707a315799a","handle":"qa-e01c6edda6ea","displayName":"QA e01c6edda6ea","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.453136270Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-2d805385-cb1f-4639-9e81-4e23541ab3bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d805385-cb1f-4639-9e81-4e23541ab3bc
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 27 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d805385-cb1f-4639-9e81-4e23541ab3bc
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
Content-Length: 181

{"id":"acc_c2e2fc74-1460-4acb-8b84-1707a315799a","handle":"qa-e01c6edda6ea","displayName":"QA e01c6edda6ea","region":"eu","role":"user","createdAt":"2026-12-27T08:59:09.453136270Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c059767c-faa0-43fa-90a2-75097bb12faf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c059767c-faa0-43fa-90a2-75097bb12faf
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c059767c-faa0-43fa-90a2-75097bb12faf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-db686d27-c444-476c-a190-83fad0625ccd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db686d27-c444-476c-a190-83fad0625ccd
Content-Type: application/json

--- request body ---
{"handle":"qa-e01c6edda6ea","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db686d27-c444-476c-a190-83fad0625ccd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db686d27-c444-476c-a190-83fad0625ccd"}
```

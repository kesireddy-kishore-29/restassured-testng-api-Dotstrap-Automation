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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-6815fdcb-b609-4444-94f3-9e6490025e85` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-508b1629-7935-497e-9d7a-d8e8043c6724` |
| 3 | `GET /v1/accounts/me` | 200 | 15 | `qa-70778f74-26f5-41f4-8c3b-272c72fc43d3` |
| 4 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-0c0442ea-055b-4d3c-91a1-161f1b589cad` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-b31c957e-af2a-4812-91cc-a8425d7c4ae4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6815fdcb-b609-4444-94f3-9e6490025e85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6815fdcb-b609-4444-94f3-9e6490025e85
Content-Type: application/json

--- request body ---
{"handle":"qa-648f1815a91c","displayName":"QA 648f1815a91c","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6815fdcb-b609-4444-94f3-9e6490025e85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-648f1815a91c
X-Served-Region: in
Content-Length: 181

{"id":"acc_2b2c76af-5775-44f2-96a8-17c6240b1978","handle":"qa-648f1815a91c","displayName":"QA 648f1815a91c","region":"in","role":"user","createdAt":"2026-12-04T03:19:50.359783006Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-508b1629-7935-497e-9d7a-d8e8043c6724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-508b1629-7935-497e-9d7a-d8e8043c6724
Content-Type: application/json

--- request body ---
{"handle":"qa-648f1815a91c","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-508b1629-7935-497e-9d7a-d8e8043c6724
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2b2c76af-5775-44f2-96a8-17c6240b1978"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-70778f74-26f5-41f4-8c3b-272c72fc43d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70778f74-26f5-41f4-8c3b-272c72fc43d3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-70778f74-26f5-41f4-8c3b-272c72fc43d3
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

{"id":"acc_2b2c76af-5775-44f2-96a8-17c6240b1978","handle":"qa-648f1815a91c","displayName":"QA 648f1815a91c","region":"in","role":"user","createdAt":"2026-12-04T03:19:50.359783006Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c0442ea-055b-4d3c-91a1-161f1b589cad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c0442ea-055b-4d3c-91a1-161f1b589cad
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c0442ea-055b-4d3c-91a1-161f1b589cad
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
correlation: qa-b31c957e-af2a-4812-91cc-a8425d7c4ae4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b31c957e-af2a-4812-91cc-a8425d7c4ae4
Content-Type: application/json

--- request body ---
{"handle":"qa-648f1815a91c","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b31c957e-af2a-4812-91cc-a8425d7c4ae4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b31c957e-af2a-4812-91cc-a8425d7c4ae4"}
```

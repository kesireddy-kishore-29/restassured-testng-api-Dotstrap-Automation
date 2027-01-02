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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-9f11d913-ca56-4f92-af15-de4fc92a59f6` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-bbb90763-5292-4371-8f50-5909f484a62b` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 13 | `qa-f581ff9a-6869-4519-b4b3-1494490399c1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-4d7fc384-7a2a-4428-b974-1c70e43382fe` |
| 5 | `POST /v1/auth/token` | 401 | 11 | `qa-013695dc-245a-48c8-9f7e-3fc59944adaf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9f11d913-ca56-4f92-af15-de4fc92a59f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f11d913-ca56-4f92-af15-de4fc92a59f6
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd5e538d597","displayName":"QA ccd5e538d597","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f11d913-ca56-4f92-af15-de4fc92a59f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 7
Location: /v1/accounts/qa-ccd5e538d597
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4eef9b53-3d5c-44ac-b136-dd6379feb2e6","handle":"qa-ccd5e538d597","displayName":"QA ccd5e538d597","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.569459721Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bbb90763-5292-4371-8f50-5909f484a62b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbb90763-5292-4371-8f50-5909f484a62b
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd5e538d597","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbb90763-5292-4371-8f50-5909f484a62b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4eef9b53-3d5c-44ac-b136-dd6379feb2e6"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-f581ff9a-6869-4519-b4b3-1494490399c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f581ff9a-6869-4519-b4b3-1494490399c1
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f581ff9a-6869-4519-b4b3-1494490399c1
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-f581ff9a-6869-4519-b4b3-1494490399c1"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d7fc384-7a2a-4428-b974-1c70e43382fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d7fc384-7a2a-4428-b974-1c70e43382fe
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d7fc384-7a2a-4428-b974-1c70e43382fe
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
correlation: qa-013695dc-245a-48c8-9f7e-3fc59944adaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-013695dc-245a-48c8-9f7e-3fc59944adaf
Content-Type: application/json

--- request body ---
{"handle":"qa-ccd5e538d597","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-013695dc-245a-48c8-9f7e-3fc59944adaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-013695dc-245a-48c8-9f7e-3fc59944adaf"}
```

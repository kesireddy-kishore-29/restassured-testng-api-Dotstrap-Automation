# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-f8af6c2e-b96d-4beb-b9cd-ed653e6e0416` |
| 2 | `POST /v1/auth/token` | 200 | 26 | `qa-c2b78ab3-c047-4064-afcb-89df1f9b79a1` |
| 3 | `GET /v1/conversations/{id}` | 404 | 11 | `qa-f8831598-6ec9-498c-9413-a41f19415d25` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 14 | `qa-be864a94-a2ce-4f6e-b904-c1584471e0f1` |
| 5 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-e7eeee88-6dd1-4db6-b1f7-1ffcabb28cda` |
| 6 | `POST /v1/auth/token` | 401 | 16 | `qa-4d68d0bb-db45-47e4-938b-351f9fed48fb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f8af6c2e-b96d-4beb-b9cd-ed653e6e0416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8af6c2e-b96d-4beb-b9cd-ed653e6e0416
Content-Type: application/json

--- request body ---
{"handle":"qa-8a739f264df9","displayName":"QA 8a739f264df9","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8af6c2e-b96d-4beb-b9cd-ed653e6e0416
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Location: /v1/accounts/qa-8a739f264df9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2a7d0a5-5b45-47ad-8fb0-eb6ba3d9b88d","handle":"qa-8a739f264df9","displayName":"QA 8a739f264df9","region":"eu","role":"user","createdAt":"2026-12-15T21:50:26.755126580Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c2b78ab3-c047-4064-afcb-89df1f9b79a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2b78ab3-c047-4064-afcb-89df1f9b79a1
Content-Type: application/json

--- request body ---
{"handle":"qa-8a739f264df9","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2b78ab3-c047-4064-afcb-89df1f9b79a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2a7d0a5-5b45-47ad-8fb0-eb6ba3d9b88d"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-f8831598-6ec9-498c-9413-a41f19415d25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8831598-6ec9-498c-9413-a41f19415d25
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f8831598-6ec9-498c-9413-a41f19415d25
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-f8831598-6ec9-498c-9413-a41f19415d25"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-be864a94-a2ce-4f6e-b904-c1584471e0f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be864a94-a2ce-4f6e-b904-c1584471e0f1
Content-Type: application/json

--- response: 404 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be864a94-a2ce-4f6e-b904-c1584471e0f1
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-be864a94-a2ce-4f6e-b904-c1584471e0f1"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7eeee88-6dd1-4db6-b1f7-1ffcabb28cda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7eeee88-6dd1-4db6-b1f7-1ffcabb28cda
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7eeee88-6dd1-4db6-b1f7-1ffcabb28cda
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
correlation: qa-4d68d0bb-db45-47e4-938b-351f9fed48fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d68d0bb-db45-47e4-938b-351f9fed48fb
Content-Type: application/json

--- request body ---
{"handle":"qa-8a739f264df9","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d68d0bb-db45-47e4-938b-351f9fed48fb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d68d0bb-db45-47e4-938b-351f9fed48fb"}
```

# Transcript: An unknown credit pack is a 422 on packId

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#unknownPackIsA422` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-76badb2a-d727-4fba-8608-e410110070cf` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-ff68ed3b-3ce6-4283-a84b-67adf74cd28e` |
| 3 | `POST /v1/credits/purchases` | 422 | 26 | `qa-100d3709-4921-44f1-a7fb-a3ab031f0479` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-da463663-c87c-4a0f-b578-9be69c3adce9` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-3092d64a-0f7a-4adf-9fb9-0141279de935` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-76badb2a-d727-4fba-8608-e410110070cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76badb2a-d727-4fba-8608-e410110070cf
Content-Type: application/json

--- request body ---
{"handle":"qa-4d3e460953d8","displayName":"QA 4d3e460953d8","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-76badb2a-d727-4fba-8608-e410110070cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-4d3e460953d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_34fed2e9-ba2d-46b4-8a3c-7ad49bba8b1c","handle":"qa-4d3e460953d8","displayName":"QA 4d3e460953d8","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.299124167Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ff68ed3b-3ce6-4283-a84b-67adf74cd28e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff68ed3b-3ce6-4283-a84b-67adf74cd28e
Content-Type: application/json

--- request body ---
{"handle":"qa-4d3e460953d8","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff68ed3b-3ce6-4283-a84b-67adf74cd28e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_34fed2e9-ba2d-46b4-8a3c-7ad49bba8b1c"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-100d3709-4921-44f1-a7fb-a3ab031f0479

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8b739fdde09e444fac4db5cea1ec8609
X-Correlation-Id: qa-100d3709-4921-44f1-a7fb-a3ab031f0479
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-100d3709-4921-44f1-a7fb-a3ab031f0479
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-100d3709-4921-44f1-a7fb-a3ab031f0479","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-da463663-c87c-4a0f-b578-9be69c3adce9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da463663-c87c-4a0f-b578-9be69c3adce9
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-da463663-c87c-4a0f-b578-9be69c3adce9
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
correlation: qa-3092d64a-0f7a-4adf-9fb9-0141279de935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3092d64a-0f7a-4adf-9fb9-0141279de935
Content-Type: application/json

--- request body ---
{"handle":"qa-4d3e460953d8","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3092d64a-0f7a-4adf-9fb9-0141279de935
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3092d64a-0f7a-4adf-9fb9-0141279de935"}
```

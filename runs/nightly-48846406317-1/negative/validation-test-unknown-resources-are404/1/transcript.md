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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-2c1e6ae6-c74f-4583-bd62-f0ee68c58910` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-b5fd14c9-6e34-48f6-9bd4-acbd640a2295` |
| 3 | `GET /v1/conversations/{id}` | 404 | 9 | `qa-d3f8f526-5b6c-4d2a-a49c-da803b67448c` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 17 | `qa-a11096f9-a906-48c2-b718-4b5d17bcd6ac` |
| 5 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-32b5d4a3-53e8-45e1-be92-21bb7d7caf90` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-aba70334-9ea9-4d09-84b7-da8b4e53c1f9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2c1e6ae6-c74f-4583-bd62-f0ee68c58910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c1e6ae6-c74f-4583-bd62-f0ee68c58910
Content-Type: application/json

--- request body ---
{"handle":"qa-90284c73e4ab","displayName":"QA 90284c73e4ab","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c1e6ae6-c74f-4583-bd62-f0ee68c58910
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
Location: /v1/accounts/qa-90284c73e4ab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ffa670f8-60dc-4c4a-b676-8b62489acaec","handle":"qa-90284c73e4ab","displayName":"QA 90284c73e4ab","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.166017478Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b5fd14c9-6e34-48f6-9bd4-acbd640a2295

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5fd14c9-6e34-48f6-9bd4-acbd640a2295
Content-Type: application/json

--- request body ---
{"handle":"qa-90284c73e4ab","password":"****"}

--- response: 200 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5fd14c9-6e34-48f6-9bd4-acbd640a2295
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ffa670f8-60dc-4c4a-b676-8b62489acaec"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-d3f8f526-5b6c-4d2a-a49c-da803b67448c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3f8f526-5b6c-4d2a-a49c-da803b67448c
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3f8f526-5b6c-4d2a-a49c-da803b67448c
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-d3f8f526-5b6c-4d2a-a49c-da803b67448c"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-a11096f9-a906-48c2-b718-4b5d17bcd6ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a11096f9-a906-48c2-b718-4b5d17bcd6ac
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a11096f9-a906-48c2-b718-4b5d17bcd6ac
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-a11096f9-a906-48c2-b718-4b5d17bcd6ac"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-32b5d4a3-53e8-45e1-be92-21bb7d7caf90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32b5d4a3-53e8-45e1-be92-21bb7d7caf90
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-32b5d4a3-53e8-45e1-be92-21bb7d7caf90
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
correlation: qa-aba70334-9ea9-4d09-84b7-da8b4e53c1f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aba70334-9ea9-4d09-84b7-da8b4e53c1f9
Content-Type: application/json

--- request body ---
{"handle":"qa-90284c73e4ab","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aba70334-9ea9-4d09-84b7-da8b4e53c1f9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aba70334-9ea9-4d09-84b7-da8b4e53c1f9"}
```

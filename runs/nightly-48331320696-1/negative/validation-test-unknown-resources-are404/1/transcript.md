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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-739b6463-aaf8-4235-9d11-550be6137857` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-3a023af3-6725-4515-a568-42cf17250458` |
| 3 | `GET /v1/conversations/{id}` | 404 | 19 | `qa-4f9ed979-2282-4a2c-a00c-9c64be3a486f` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 13 | `qa-b40a3145-b887-4f5b-b6fe-9a1f5c2de1c8` |
| 5 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-3cc52db3-5ddd-44a1-9833-6f4db781c748` |
| 6 | `POST /v1/auth/token` | 401 | 20 | `qa-f9781f82-dc05-4e42-90d7-9b7b6250c49a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-739b6463-aaf8-4235-9d11-550be6137857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-739b6463-aaf8-4235-9d11-550be6137857
Content-Type: application/json

--- request body ---
{"handle":"qa-03bc98bd80f6","displayName":"QA 03bc98bd80f6","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-739b6463-aaf8-4235-9d11-550be6137857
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
Location: /v1/accounts/qa-03bc98bd80f6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be7ac07c-8310-4ebf-8ba5-9571842c4b66","handle":"qa-03bc98bd80f6","displayName":"QA 03bc98bd80f6","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.614506314Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3a023af3-6725-4515-a568-42cf17250458

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a023af3-6725-4515-a568-42cf17250458
Content-Type: application/json

--- request body ---
{"handle":"qa-03bc98bd80f6","password":"****"}

--- response: 200 in 33 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a023af3-6725-4515-a568-42cf17250458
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be7ac07c-8310-4ebf-8ba5-9571842c4b66"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-4f9ed979-2282-4a2c-a00c-9c64be3a486f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f9ed979-2282-4a2c-a00c-9c64be3a486f
Content-Type: application/json

--- response: 404 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f9ed979-2282-4a2c-a00c-9c64be3a486f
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-4f9ed979-2282-4a2c-a00c-9c64be3a486f"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-b40a3145-b887-4f5b-b6fe-9a1f5c2de1c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b40a3145-b887-4f5b-b6fe-9a1f5c2de1c8
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b40a3145-b887-4f5b-b6fe-9a1f5c2de1c8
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-b40a3145-b887-4f5b-b6fe-9a1f5c2de1c8"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3cc52db3-5ddd-44a1-9833-6f4db781c748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cc52db3-5ddd-44a1-9833-6f4db781c748
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3cc52db3-5ddd-44a1-9833-6f4db781c748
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
correlation: qa-f9781f82-dc05-4e42-90d7-9b7b6250c49a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9781f82-dc05-4e42-90d7-9b7b6250c49a
Content-Type: application/json

--- request body ---
{"handle":"qa-03bc98bd80f6","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9781f82-dc05-4e42-90d7-9b7b6250c49a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f9781f82-dc05-4e42-90d7-9b7b6250c49a"}
```

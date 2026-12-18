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
| 1 | `POST /v1/accounts` | 201 | 349 | `qa-3fe47584-6f26-431c-add6-5cb65b434337` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-60577649-b164-46e2-8382-57528b84d31d` |
| 3 | `GET /v1/conversations/{id}` | 404 | 81 | `qa-014e0358-3cc3-430e-9d46-573f76000bfd` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 20 | `qa-9b6adf17-5aa7-468a-8753-9454b495d61f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-ccb7919e-8116-42d8-abe6-084ef814366a` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-e5cdf089-a5fc-47fb-8782-e8a928118836` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3fe47584-6f26-431c-add6-5cb65b434337

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fe47584-6f26-431c-add6-5cb65b434337
Content-Type: application/json

--- request body ---
{"handle":"qa-3377bbaad897","displayName":"QA 3377bbaad897","password":"****","region":"eu"}

--- response: 201 in 349 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fe47584-6f26-431c-add6-5cb65b434337
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-3377bbaad897
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d1686210-c346-4a9d-ba82-7363b64bfc83","handle":"qa-3377bbaad897","displayName":"QA 3377bbaad897","region":"eu","role":"user","createdAt":"2026-12-13T16:11:32.906439659Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-60577649-b164-46e2-8382-57528b84d31d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60577649-b164-46e2-8382-57528b84d31d
Content-Type: application/json

--- request body ---
{"handle":"qa-3377bbaad897","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-60577649-b164-46e2-8382-57528b84d31d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1686210-c346-4a9d-ba82-7363b64bfc83"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-014e0358-3cc3-430e-9d46-573f76000bfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-014e0358-3cc3-430e-9d46-573f76000bfd
Content-Type: application/json

--- response: 404 in 81 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-014e0358-3cc3-430e-9d46-573f76000bfd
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-014e0358-3cc3-430e-9d46-573f76000bfd"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-9b6adf17-5aa7-468a-8753-9454b495d61f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b6adf17-5aa7-468a-8753-9454b495d61f
Content-Type: application/json

--- response: 404 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b6adf17-5aa7-468a-8753-9454b495d61f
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-9b6adf17-5aa7-468a-8753-9454b495d61f"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ccb7919e-8116-42d8-abe6-084ef814366a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccb7919e-8116-42d8-abe6-084ef814366a
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ccb7919e-8116-42d8-abe6-084ef814366a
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
correlation: qa-e5cdf089-a5fc-47fb-8782-e8a928118836

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5cdf089-a5fc-47fb-8782-e8a928118836
Content-Type: application/json

--- request body ---
{"handle":"qa-3377bbaad897","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5cdf089-a5fc-47fb-8782-e8a928118836
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5cdf089-a5fc-47fb-8782-e8a928118836"}
```

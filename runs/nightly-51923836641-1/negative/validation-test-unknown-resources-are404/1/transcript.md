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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-cc168b84-c190-43cf-b2e9-4631029c9793` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-59c8b67f-beec-4a33-b009-0feda4b437c2` |
| 3 | `GET /v1/conversations/{id}` | 404 | 8 | `qa-11b16fe8-1ff3-407b-a445-b58035a18acc` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 17 | `qa-a91247a7-c296-424d-8cb6-849a9329df67` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5f89c0cd-997c-4bdd-a6e9-239bda736316` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-17ec6a03-4fb7-4201-b567-18eba810730a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc168b84-c190-43cf-b2e9-4631029c9793

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc168b84-c190-43cf-b2e9-4631029c9793
Content-Type: application/json

--- request body ---
{"handle":"qa-9cc00dd135c1","displayName":"QA 9cc00dd135c1","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc168b84-c190-43cf-b2e9-4631029c9793
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Location: /v1/accounts/qa-9cc00dd135c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_587f36d9-f849-4c37-883f-a607f91c3218","handle":"qa-9cc00dd135c1","displayName":"QA 9cc00dd135c1","region":"eu","role":"user","createdAt":"2026-12-26T08:47:59.926802845Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-59c8b67f-beec-4a33-b009-0feda4b437c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59c8b67f-beec-4a33-b009-0feda4b437c2
Content-Type: application/json

--- request body ---
{"handle":"qa-9cc00dd135c1","password":"****"}

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-59c8b67f-beec-4a33-b009-0feda4b437c2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_587f36d9-f849-4c37-883f-a607f91c3218"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-11b16fe8-1ff3-407b-a445-b58035a18acc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11b16fe8-1ff3-407b-a445-b58035a18acc
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-11b16fe8-1ff3-407b-a445-b58035a18acc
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-11b16fe8-1ff3-407b-a445-b58035a18acc"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-a91247a7-c296-424d-8cb6-849a9329df67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a91247a7-c296-424d-8cb6-849a9329df67
Content-Type: application/json

--- response: 404 in 17 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a91247a7-c296-424d-8cb6-849a9329df67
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-a91247a7-c296-424d-8cb6-849a9329df67"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f89c0cd-997c-4bdd-a6e9-239bda736316

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f89c0cd-997c-4bdd-a6e9-239bda736316
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f89c0cd-997c-4bdd-a6e9-239bda736316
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
correlation: qa-17ec6a03-4fb7-4201-b567-18eba810730a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17ec6a03-4fb7-4201-b567-18eba810730a
Content-Type: application/json

--- request body ---
{"handle":"qa-9cc00dd135c1","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:48:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17ec6a03-4fb7-4201-b567-18eba810730a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-17ec6a03-4fb7-4201-b567-18eba810730a"}
```

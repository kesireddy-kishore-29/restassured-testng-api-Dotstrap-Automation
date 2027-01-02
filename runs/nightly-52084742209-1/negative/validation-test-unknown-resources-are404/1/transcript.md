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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-77edac75-54f7-437f-ad4b-4059998c9421` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-fab17077-3e20-4ab5-b69b-776046ae32f6` |
| 3 | `GET /v1/conversations/{id}` | 404 | 10 | `qa-741a4bb4-4c8c-4793-82a3-31f589422caa` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 11 | `qa-1b48160c-b059-4b25-b706-29f17d1cd18d` |
| 5 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-ffbe2226-c450-4d04-91a3-28de675fac93` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-5e45d2dd-4e60-4c55-9777-fd4061c93da2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-77edac75-54f7-437f-ad4b-4059998c9421

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77edac75-54f7-437f-ad4b-4059998c9421
Content-Type: application/json

--- request body ---
{"handle":"qa-5e157ba61e86","displayName":"QA 5e157ba61e86","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-77edac75-54f7-437f-ad4b-4059998c9421
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 8
Location: /v1/accounts/qa-5e157ba61e86
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8186971e-2824-4efd-9631-363904da0766","handle":"qa-5e157ba61e86","displayName":"QA 5e157ba61e86","region":"eu","role":"user","createdAt":"2026-12-27T08:59:11.189578981Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fab17077-3e20-4ab5-b69b-776046ae32f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fab17077-3e20-4ab5-b69b-776046ae32f6
Content-Type: application/json

--- request body ---
{"handle":"qa-5e157ba61e86","password":"****"}

--- response: 200 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-fab17077-3e20-4ab5-b69b-776046ae32f6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8186971e-2824-4efd-9631-363904da0766"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-741a4bb4-4c8c-4793-82a3-31f589422caa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-741a4bb4-4c8c-4793-82a3-31f589422caa
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-741a4bb4-4c8c-4793-82a3-31f589422caa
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-741a4bb4-4c8c-4793-82a3-31f589422caa"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-1b48160c-b059-4b25-b706-29f17d1cd18d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b48160c-b059-4b25-b706-29f17d1cd18d
Content-Type: application/json

--- response: 404 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b48160c-b059-4b25-b706-29f17d1cd18d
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-1b48160c-b059-4b25-b706-29f17d1cd18d"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffbe2226-c450-4d04-91a3-28de675fac93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffbe2226-c450-4d04-91a3-28de675fac93
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffbe2226-c450-4d04-91a3-28de675fac93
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
correlation: qa-5e45d2dd-4e60-4c55-9777-fd4061c93da2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e45d2dd-4e60-4c55-9777-fd4061c93da2
Content-Type: application/json

--- request body ---
{"handle":"qa-5e157ba61e86","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e45d2dd-4e60-4c55-9777-fd4061c93da2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e45d2dd-4e60-4c55-9777-fd4061c93da2"}
```

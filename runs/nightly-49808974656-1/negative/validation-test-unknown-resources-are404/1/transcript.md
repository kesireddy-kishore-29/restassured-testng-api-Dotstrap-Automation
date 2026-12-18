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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-e31cb2f6-eb2d-43fc-9cc3-d6cfd4344af3` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-1588ff15-26c8-4084-a736-06468f4d364a` |
| 3 | `GET /v1/conversations/{id}` | 404 | 19 | `qa-59c3ab0e-bf07-4f98-9567-642bcfa3799c` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 20 | `qa-07ddd322-b36d-448b-b668-664e0d9709c6` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-541a2779-7cec-4516-9e7b-4b6ba23d181e` |
| 6 | `POST /v1/auth/token` | 401 | 15 | `qa-33c97c12-f8b8-499a-ab36-9238a1ed9e5b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e31cb2f6-eb2d-43fc-9cc3-d6cfd4344af3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e31cb2f6-eb2d-43fc-9cc3-d6cfd4344af3
Content-Type: application/json

--- request body ---
{"handle":"qa-93af01966d35","displayName":"QA 93af01966d35","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-e31cb2f6-eb2d-43fc-9cc3-d6cfd4344af3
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
Location: /v1/accounts/qa-93af01966d35
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30653bf4-2929-414a-81f8-f65203dfa1c3","handle":"qa-93af01966d35","displayName":"QA 93af01966d35","region":"eu","role":"user","createdAt":"2026-12-16T13:34:37.868656700Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1588ff15-26c8-4084-a736-06468f4d364a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1588ff15-26c8-4084-a736-06468f4d364a
Content-Type: application/json

--- request body ---
{"handle":"qa-93af01966d35","password":"****"}

--- response: 200 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-1588ff15-26c8-4084-a736-06468f4d364a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30653bf4-2929-414a-81f8-f65203dfa1c3"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-59c3ab0e-bf07-4f98-9567-642bcfa3799c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59c3ab0e-bf07-4f98-9567-642bcfa3799c
Content-Type: application/json

--- response: 404 in 19 ms ---
Date: Wed, 16 Dec 2026 13:34:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-59c3ab0e-bf07-4f98-9567-642bcfa3799c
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-59c3ab0e-bf07-4f98-9567-642bcfa3799c"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-07ddd322-b36d-448b-b668-664e0d9709c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ddd322-b36d-448b-b668-664e0d9709c6
Content-Type: application/json

--- response: 404 in 20 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07ddd322-b36d-448b-b668-664e0d9709c6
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-07ddd322-b36d-448b-b668-664e0d9709c6"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-541a2779-7cec-4516-9e7b-4b6ba23d181e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-541a2779-7cec-4516-9e7b-4b6ba23d181e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: text/plain
X-Correlation-Id: qa-541a2779-7cec-4516-9e7b-4b6ba23d181e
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
correlation: qa-33c97c12-f8b8-499a-ab36-9238a1ed9e5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33c97c12-f8b8-499a-ab36-9238a1ed9e5b
Content-Type: application/json

--- request body ---
{"handle":"qa-93af01966d35","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 16 Dec 2026 13:34:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-33c97c12-f8b8-499a-ab36-9238a1ed9e5b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-33c97c12-f8b8-499a-ab36-9238a1ed9e5b"}
```

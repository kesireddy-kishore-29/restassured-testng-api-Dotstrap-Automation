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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-cc3316ce-fd26-4064-a5e4-52c113d2a88f` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-1fc8e33f-033d-4198-81d8-afd73a346721` |
| 3 | `GET /v1/conversations/{id}` | 404 | 9 | `qa-5ad85f16-9e5f-422f-b46b-d04608b74f18` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 13 | `qa-886970bb-9603-4c1d-a00d-e41c49004ca9` |
| 5 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-4bf2844a-f926-478a-954b-9a7e17929e04` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-23170d70-c959-4b07-bea8-f98a80daf67e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc3316ce-fd26-4064-a5e4-52c113d2a88f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc3316ce-fd26-4064-a5e4-52c113d2a88f
Content-Type: application/json

--- request body ---
{"handle":"qa-8c7c2e9aadab","displayName":"QA 8c7c2e9aadab","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc3316ce-fd26-4064-a5e4-52c113d2a88f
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
Location: /v1/accounts/qa-8c7c2e9aadab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_46c84d80-1b66-472b-93f4-8f73a77aa125","handle":"qa-8c7c2e9aadab","displayName":"QA 8c7c2e9aadab","region":"eu","role":"user","createdAt":"2026-12-31T09:35:35.978322189Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1fc8e33f-033d-4198-81d8-afd73a346721

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fc8e33f-033d-4198-81d8-afd73a346721
Content-Type: application/json

--- request body ---
{"handle":"qa-8c7c2e9aadab","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fc8e33f-033d-4198-81d8-afd73a346721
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_46c84d80-1b66-472b-93f4-8f73a77aa125"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-5ad85f16-9e5f-422f-b46b-d04608b74f18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ad85f16-9e5f-422f-b46b-d04608b74f18
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5ad85f16-9e5f-422f-b46b-d04608b74f18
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-5ad85f16-9e5f-422f-b46b-d04608b74f18"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-886970bb-9603-4c1d-a00d-e41c49004ca9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-886970bb-9603-4c1d-a00d-e41c49004ca9
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-886970bb-9603-4c1d-a00d-e41c49004ca9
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-886970bb-9603-4c1d-a00d-e41c49004ca9"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4bf2844a-f926-478a-954b-9a7e17929e04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bf2844a-f926-478a-954b-9a7e17929e04
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4bf2844a-f926-478a-954b-9a7e17929e04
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
correlation: qa-23170d70-c959-4b07-bea8-f98a80daf67e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23170d70-c959-4b07-bea8-f98a80daf67e
Content-Type: application/json

--- request body ---
{"handle":"qa-8c7c2e9aadab","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23170d70-c959-4b07-bea8-f98a80daf67e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23170d70-c959-4b07-bea8-f98a80daf67e"}
```

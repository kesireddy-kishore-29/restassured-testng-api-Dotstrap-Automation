# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-90b08e53-9c18-4d9e-a97f-b6af0f0dccca` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-ef7ea896-519f-40d9-8479-ffab54097a97` |
| 3 | `GET /v1/conversations/{id}` | 404 | 8 | `qa-d7daf74c-0dce-48eb-9d17-49e2dbcc8dcc` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-109e9d60-0ffc-48d6-b84d-9d620691ea52` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-607e5a4f-4100-44f1-a94c-7a9d9f9026b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-90b08e53-9c18-4d9e-a97f-b6af0f0dccca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90b08e53-9c18-4d9e-a97f-b6af0f0dccca
Content-Type: application/json

--- request body ---
{"handle":"qa-b6461c68805f","displayName":"QA b6461c68805f","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-90b08e53-9c18-4d9e-a97f-b6af0f0dccca
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 5
Location: /v1/accounts/qa-b6461c68805f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d22b48e1-7c51-44e7-b238-4472c73282d4","handle":"qa-b6461c68805f","displayName":"QA b6461c68805f","region":"eu","role":"user","createdAt":"2026-12-04T03:19:56.856500754Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ef7ea896-519f-40d9-8479-ffab54097a97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef7ea896-519f-40d9-8479-ffab54097a97
Content-Type: application/json

--- request body ---
{"handle":"qa-b6461c68805f","password":"****"}

--- response: 200 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef7ea896-519f-40d9-8479-ffab54097a97
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d22b48e1-7c51-44e7-b238-4472c73282d4"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-d7daf74c-0dce-48eb-9d17-49e2dbcc8dcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7daf74c-0dce-48eb-9d17-49e2dbcc8dcc
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7daf74c-0dce-48eb-9d17-49e2dbcc8dcc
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-d7daf74c-0dce-48eb-9d17-49e2dbcc8dcc"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-109e9d60-0ffc-48d6-b84d-9d620691ea52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-109e9d60-0ffc-48d6-b84d-9d620691ea52
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-109e9d60-0ffc-48d6-b84d-9d620691ea52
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
correlation: qa-607e5a4f-4100-44f1-a94c-7a9d9f9026b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-607e5a4f-4100-44f1-a94c-7a9d9f9026b1
Content-Type: application/json

--- request body ---
{"handle":"qa-b6461c68805f","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 04 Dec 2026 03:19:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-607e5a4f-4100-44f1-a94c-7a9d9f9026b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-607e5a4f-4100-44f1-a94c-7a9d9f9026b1"}
```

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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-2b768893-f109-4ce0-a2e0-9259e766cf91` |
| 2 | `POST /v1/auth/token` | 200 | 29 | `qa-5cf2f1f5-b53a-469a-8db6-2d56df4e781e` |
| 3 | `GET /v1/conversations/{id}` | 404 | 12 | `qa-0671b2d6-1c22-4df6-af35-976a366c4065` |
| 4 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-70a24d65-5a7e-42b1-914e-865b07f19150` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-1d099daa-6a3a-4963-b86c-0eadb0580a1c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2b768893-f109-4ce0-a2e0-9259e766cf91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b768893-f109-4ce0-a2e0-9259e766cf91
Content-Type: application/json

--- request body ---
{"handle":"qa-3e4f0c1d0e4d","displayName":"QA 3e4f0c1d0e4d","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b768893-f109-4ce0-a2e0-9259e766cf91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 6
Location: /v1/accounts/qa-3e4f0c1d0e4d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4fc5e345-5907-4755-809d-0f432cf6e33b","handle":"qa-3e4f0c1d0e4d","displayName":"QA 3e4f0c1d0e4d","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.027200458Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5cf2f1f5-b53a-469a-8db6-2d56df4e781e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cf2f1f5-b53a-469a-8db6-2d56df4e781e
Content-Type: application/json

--- request body ---
{"handle":"qa-3e4f0c1d0e4d","password":"****"}

--- response: 200 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cf2f1f5-b53a-469a-8db6-2d56df4e781e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4fc5e345-5907-4755-809d-0f432cf6e33b"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-0671b2d6-1c22-4df6-af35-976a366c4065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0671b2d6-1c22-4df6-af35-976a366c4065
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0671b2d6-1c22-4df6-af35-976a366c4065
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-0671b2d6-1c22-4df6-af35-976a366c4065"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-70a24d65-5a7e-42b1-914e-865b07f19150

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70a24d65-5a7e-42b1-914e-865b07f19150
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-70a24d65-5a7e-42b1-914e-865b07f19150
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
correlation: qa-1d099daa-6a3a-4963-b86c-0eadb0580a1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d099daa-6a3a-4963-b86c-0eadb0580a1c
Content-Type: application/json

--- request body ---
{"handle":"qa-3e4f0c1d0e4d","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d099daa-6a3a-4963-b86c-0eadb0580a1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1d099daa-6a3a-4963-b86c-0eadb0580a1c"}
```

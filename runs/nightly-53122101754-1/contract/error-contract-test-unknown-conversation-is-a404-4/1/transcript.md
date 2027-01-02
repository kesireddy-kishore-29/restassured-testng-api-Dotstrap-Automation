# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-88b3ef99-61d9-4e98-a43e-61212aa60977` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-36d42767-bd6b-4b1d-91b0-20ba9f0991d1` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 4 | `qa-927dc254-18c9-4fd6-9d0b-6c61bc8b8184` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ffb6ca9f-17ad-44ee-bdd7-7c1b6b5abc51` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-e2d5c7f2-795f-47b0-9dea-faa2845be35c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-88b3ef99-61d9-4e98-a43e-61212aa60977

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88b3ef99-61d9-4e98-a43e-61212aa60977
Content-Type: application/json

--- request body ---
{"handle":"qa-bd7485014f7a","displayName":"QA bd7485014f7a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-88b3ef99-61d9-4e98-a43e-61212aa60977
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Location: /v1/accounts/qa-bd7485014f7a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_25337e94-3788-4c34-a03d-5b1fa02891da","handle":"qa-bd7485014f7a","displayName":"QA bd7485014f7a","region":"eu","role":"user","createdAt":"2027-01-01T09:55:13.238816827Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-36d42767-bd6b-4b1d-91b0-20ba9f0991d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36d42767-bd6b-4b1d-91b0-20ba9f0991d1
Content-Type: application/json

--- request body ---
{"handle":"qa-bd7485014f7a","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-36d42767-bd6b-4b1d-91b0-20ba9f0991d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_25337e94-3788-4c34-a03d-5b1fa02891da"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-927dc254-18c9-4fd6-9d0b-6c61bc8b8184

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-927dc254-18c9-4fd6-9d0b-6c61bc8b8184
Content-Type: application/json

--- response: 404 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-927dc254-18c9-4fd6-9d0b-6c61bc8b8184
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-927dc254-18c9-4fd6-9d0b-6c61bc8b8184"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffb6ca9f-17ad-44ee-bdd7-7c1b6b5abc51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffb6ca9f-17ad-44ee-bdd7-7c1b6b5abc51
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffb6ca9f-17ad-44ee-bdd7-7c1b6b5abc51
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
correlation: qa-e2d5c7f2-795f-47b0-9dea-faa2845be35c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2d5c7f2-795f-47b0-9dea-faa2845be35c
Content-Type: application/json

--- request body ---
{"handle":"qa-bd7485014f7a","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e2d5c7f2-795f-47b0-9dea-faa2845be35c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 271
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e2d5c7f2-795f-47b0-9dea-faa2845be35c"}
```

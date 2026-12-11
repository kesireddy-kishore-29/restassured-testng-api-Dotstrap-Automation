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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-854917af-0fff-4882-a695-1e9fb0ecd870` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-98cd1582-01d7-425b-8670-0b12e5e50574` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-ef6da552-a6f1-4ec4-b712-8dbe07a0a246` |
| 4 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-6fd4f5f2-294f-449d-a4d5-81458f846812` |
| 5 | `POST /v1/auth/token` | 401 | 33 | `qa-039f2b97-852b-453e-8064-30b6c655aefe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-854917af-0fff-4882-a695-1e9fb0ecd870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-854917af-0fff-4882-a695-1e9fb0ecd870
Content-Type: application/json

--- request body ---
{"handle":"qa-6c2cbb623b55","displayName":"QA 6c2cbb623b55","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-854917af-0fff-4882-a695-1e9fb0ecd870
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 5
Location: /v1/accounts/qa-6c2cbb623b55
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9b7d641-4f96-43e9-bce2-004e296c3f65","handle":"qa-6c2cbb623b55","displayName":"QA 6c2cbb623b55","region":"eu","role":"user","createdAt":"2026-12-07T11:44:53.165796953Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-98cd1582-01d7-425b-8670-0b12e5e50574

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98cd1582-01d7-425b-8670-0b12e5e50574
Content-Type: application/json

--- request body ---
{"handle":"qa-6c2cbb623b55","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-98cd1582-01d7-425b-8670-0b12e5e50574
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9b7d641-4f96-43e9-bce2-004e296c3f65"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-ef6da552-a6f1-4ec4-b712-8dbe07a0a246

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef6da552-a6f1-4ec4-b712-8dbe07a0a246
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef6da552-a6f1-4ec4-b712-8dbe07a0a246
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-ef6da552-a6f1-4ec4-b712-8dbe07a0a246"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fd4f5f2-294f-449d-a4d5-81458f846812

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fd4f5f2-294f-449d-a4d5-81458f846812
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fd4f5f2-294f-449d-a4d5-81458f846812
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
correlation: qa-039f2b97-852b-453e-8064-30b6c655aefe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-039f2b97-852b-453e-8064-30b6c655aefe
Content-Type: application/json

--- request body ---
{"handle":"qa-6c2cbb623b55","password":"****"}

--- response: 401 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-039f2b97-852b-453e-8064-30b6c655aefe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-039f2b97-852b-453e-8064-30b6c655aefe"}
```

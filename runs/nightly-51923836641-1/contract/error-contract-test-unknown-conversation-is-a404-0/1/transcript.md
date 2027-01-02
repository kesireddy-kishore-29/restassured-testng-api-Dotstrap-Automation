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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-737d6a15-16ae-4157-a50d-5c4d9f5e6416` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-9c2a2910-58ec-41ff-b033-54c503c3583c` |
| 3 | `GET /v1/conversations/{id}` | 404 | 10 | `qa-edb2441a-44ea-4b76-9523-f6eee2c62afc` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-77946130-d682-4f09-96e8-fe28d50297b9` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-7b3da8c0-f20e-406a-962e-66ca4711c627` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-737d6a15-16ae-4157-a50d-5c4d9f5e6416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-737d6a15-16ae-4157-a50d-5c4d9f5e6416
Content-Type: application/json

--- request body ---
{"handle":"qa-380af7493c26","displayName":"QA 380af7493c26","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-737d6a15-16ae-4157-a50d-5c4d9f5e6416
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Location: /v1/accounts/qa-380af7493c26
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fdc38e02-3b93-419c-83f4-8771099008ba","handle":"qa-380af7493c26","displayName":"QA 380af7493c26","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.897668709Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9c2a2910-58ec-41ff-b033-54c503c3583c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c2a2910-58ec-41ff-b033-54c503c3583c
Content-Type: application/json

--- request body ---
{"handle":"qa-380af7493c26","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c2a2910-58ec-41ff-b033-54c503c3583c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fdc38e02-3b93-419c-83f4-8771099008ba"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-edb2441a-44ea-4b76-9523-f6eee2c62afc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edb2441a-44ea-4b76-9523-f6eee2c62afc
Content-Type: application/json

--- response: 404 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edb2441a-44ea-4b76-9523-f6eee2c62afc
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-edb2441a-44ea-4b76-9523-f6eee2c62afc"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-77946130-d682-4f09-96e8-fe28d50297b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77946130-d682-4f09-96e8-fe28d50297b9
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-77946130-d682-4f09-96e8-fe28d50297b9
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
correlation: qa-7b3da8c0-f20e-406a-962e-66ca4711c627

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b3da8c0-f20e-406a-962e-66ca4711c627
Content-Type: application/json

--- request body ---
{"handle":"qa-380af7493c26","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7b3da8c0-f20e-406a-962e-66ca4711c627
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7b3da8c0-f20e-406a-962e-66ca4711c627"}
```

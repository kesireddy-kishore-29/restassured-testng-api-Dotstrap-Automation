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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-2083d3fa-ab11-4579-aaaa-ba5b407280db` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-70021a0a-6e82-498f-86e2-6f692c7123ac` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-0f9b98de-fdf3-44e7-9a9c-c3bdfd88fb3d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-c1201c38-3c88-492b-852c-7344482d600a` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-845457dc-5cb8-47ad-a996-0bd83a69f393` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2083d3fa-ab11-4579-aaaa-ba5b407280db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2083d3fa-ab11-4579-aaaa-ba5b407280db
Content-Type: application/json

--- request body ---
{"handle":"qa-d37dbef51009","displayName":"QA d37dbef51009","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2083d3fa-ab11-4579-aaaa-ba5b407280db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 306
RateLimit-Reset: 8
Location: /v1/accounts/qa-d37dbef51009
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9726816-971a-42b7-a1ba-7c8985f1a853","handle":"qa-d37dbef51009","displayName":"QA d37dbef51009","region":"eu","role":"user","createdAt":"2026-12-27T08:59:00.948216272Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-70021a0a-6e82-498f-86e2-6f692c7123ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70021a0a-6e82-498f-86e2-6f692c7123ac
Content-Type: application/json

--- request body ---
{"handle":"qa-d37dbef51009","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-70021a0a-6e82-498f-86e2-6f692c7123ac
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9726816-971a-42b7-a1ba-7c8985f1a853"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-0f9b98de-fdf3-44e7-9a9c-c3bdfd88fb3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f9b98de-fdf3-44e7-9a9c-c3bdfd88fb3d
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f9b98de-fdf3-44e7-9a9c-c3bdfd88fb3d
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-0f9b98de-fdf3-44e7-9a9c-c3bdfd88fb3d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1201c38-3c88-492b-852c-7344482d600a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1201c38-3c88-492b-852c-7344482d600a
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1201c38-3c88-492b-852c-7344482d600a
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
correlation: qa-845457dc-5cb8-47ad-a996-0bd83a69f393

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-845457dc-5cb8-47ad-a996-0bd83a69f393
Content-Type: application/json

--- request body ---
{"handle":"qa-d37dbef51009","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-845457dc-5cb8-47ad-a996-0bd83a69f393
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-845457dc-5cb8-47ad-a996-0bd83a69f393"}
```

# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-aa48d1d0-0622-4559-8426-799dd3a4b1ef` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-97509aea-37f9-432e-a8a3-a1f349a7c34b` |
| 3 | `GET /v1/accounts/me` | error | 818 | `qa-454e7ab9-3d8a-4cfb-8442-f7009ab0528f` |
| 4 | `GET /v1/accounts/me` | error | 805 | `qa-32bbb363-a825-456a-8a24-a8e56d815e18` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-fd27cb74-4f05-4375-9134-807bd6ccd447` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-0168d5f5-e085-4f1d-925f-d7f4d753449c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aa48d1d0-0622-4559-8426-799dd3a4b1ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa48d1d0-0622-4559-8426-799dd3a4b1ef
Content-Type: application/json

--- request body ---
{"handle":"qa-6b410ed9ac3b","displayName":"QA 6b410ed9ac3b","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa48d1d0-0622-4559-8426-799dd3a4b1ef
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
Location: /v1/accounts/qa-6b410ed9ac3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d23dce1b-ef5c-4fad-8122-7596b33168a6","handle":"qa-6b410ed9ac3b","displayName":"QA 6b410ed9ac3b","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.912310177Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-97509aea-37f9-432e-a8a3-a1f349a7c34b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97509aea-37f9-432e-a8a3-a1f349a7c34b
Content-Type: application/json

--- request body ---
{"handle":"qa-6b410ed9ac3b","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-97509aea-37f9-432e-a8a3-a1f349a7c34b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d23dce1b-ef5c-4fad-8122-7596b33168a6"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-454e7ab9-3d8a-4cfb-8442-f7009ab0528f

--- request headers ---
Accept: application/json
X-Fault-Key: 3ed8f9fe-5eb8-4264-a0d6-e97bdee886d3
X-Fault: latency=4000
X-Correlation-Id: qa-454e7ab9-3d8a-4cfb-8442-f7009ab0528f
Content-Type: application/json

--- response: none in 818 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-32bbb363-a825-456a-8a24-a8e56d815e18

--- request headers ---
Accept: application/json
X-Fault-Key: 3ed8f9fe-5eb8-4264-a0d6-e97bdee886d3
X-Fault: latency=4000
X-Correlation-Id: qa-32bbb363-a825-456a-8a24-a8e56d815e18
Content-Type: application/json

--- response: none in 805 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd27cb74-4f05-4375-9134-807bd6ccd447

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd27cb74-4f05-4375-9134-807bd6ccd447
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd27cb74-4f05-4375-9134-807bd6ccd447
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0168d5f5-e085-4f1d-925f-d7f4d753449c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0168d5f5-e085-4f1d-925f-d7f4d753449c
Content-Type: application/json

--- request body ---
{"handle":"qa-6b410ed9ac3b","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0168d5f5-e085-4f1d-925f-d7f4d753449c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0168d5f5-e085-4f1d-925f-d7f4d753449c"}
```
